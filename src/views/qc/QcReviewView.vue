<template>
  <div>
    <!-- Session header -->
    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
      <div class="min-w-0">
        <h1 class="text-h1 font-satoshi text-ink">QC Review</h1>
        <p class="text-[13px] text-subtext mt-0.5">
          Priority feed ·
          <span v-if="shiftState === 'ended'">shift ended</span>
          <span v-else-if="shiftState === 'paused'">shift paused</span>
          <span v-else-if="!done" class="tabular-nums">release {{ position }} of {{ total }} · {{ remaining }} remaining<template v-if="skippedCount"> · {{ skippedCount }} skipped, still in queue</template></span>
          <span v-else>queue clear</span>
        </p>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <!-- Shift stats strip -->
        <div class="flex items-stretch bg-white border border-hairline rounded-card shadow-card divide-x divide-hairline">
          <div v-for="s in sessionStats" :key="s.label" class="px-4 py-2 min-w-[88px]">
            <p class="text-2xs uppercase text-prompt">{{ s.label }}</p>
            <p class="text-[15px] font-bold text-ink tabular-nums leading-5 mt-0.5">
              {{ s.value }}<span v-if="s.unit" class="text-xs font-medium text-subtext ml-0.5">{{ s.unit }}</span>
            </p>
          </div>
        </div>

        <!-- Shift controls -->
        <Btn v-if="shiftState === 'active'" icon="pause" @click="pauseShift">Pause</Btn>
        <Btn v-if="shiftState === 'paused'" variant="primary" icon="play" @click="resumeShift">Resume</Btn>
        <Btn v-if="shiftState !== 'ended'" variant="danger" icon="logout" @click="endShift">End shift</Btn>
        <Btn v-else variant="primary" icon="play" @click="startShift">Start shift</Btn>
      </div>
    </div>

    <!-- Queue progress -->
    <div v-if="shiftState !== 'ended'" class="h-1 rounded-full bg-lavender overflow-hidden mb-5">
      <div class="h-full bg-accent transition-[width] duration-300" :style="{ width: `${progress * 100}%` }"></div>
    </div>

    <!-- Shift ended -->
    <div v-if="shiftState === 'ended'" class="bg-white border border-hairline rounded-card shadow-card max-w-2xl mx-auto">
      <div class="px-6 py-8 text-center border-b border-hairline">
        <span class="w-12 h-12 rounded-full bg-accent-soft text-accent inline-flex items-center justify-center mb-3">
          <Icon name="clock" :size="22" />
        </span>
        <h2 class="text-h2 text-ink">Shift ended</h2>
        <p class="text-[13px] text-subtext mt-1">Your shift at a glance. Output has been logged to the team leaderboard.</p>
      </div>
      <div class="grid grid-cols-3 sm:grid-cols-6 divide-x divide-hairline border-b border-hairline">
        <div v-for="s in endedStats" :key="s.label" class="px-3 py-3 text-center">
          <p class="text-2xs uppercase text-prompt">{{ s.label }}</p>
          <p class="text-lg font-bold text-ink tabular-nums mt-0.5">{{ s.value }}</p>
        </div>
      </div>
      <div v-if="reasonBreakdown.length" class="px-6 py-4 border-b border-hairline">
        <p class="text-2xs uppercase text-prompt mb-2">Flag reasons this session</p>
        <div class="space-y-1.5">
          <div v-for="r in reasonBreakdown" :key="r.label" class="flex items-center justify-between text-[13px]">
            <span class="text-ink">{{ r.label }}</span>
            <span class="text-subtext tabular-nums">{{ r.count }}</span>
          </div>
        </div>
      </div>
      <p v-if="fixes.length" class="px-6 py-3 border-b border-hairline text-[13px] text-subtext text-center">
        <span class="font-semibold text-ink tabular-nums">{{ fixes.length }}</span>
        {{ fixes.length === 1 ? 'fix' : 'fixes' }} made inline this session, on
        <span class="font-semibold text-ink tabular-nums">{{ fixedReleases }}</span>
        {{ fixedReleases === 1 ? 'release' : 'releases' }}.
      </p>
      <div class="px-6 py-4 flex items-center justify-center gap-2">
        <Btn variant="primary" icon="play" @click="startShift">Start new shift</Btn>
        <Btn icon="inbox" @click="$router.push('/qc/ingestion-queue')">Back to Ingestion Queue</Btn>
      </div>
    </div>

    <!-- Shift paused -->
    <div v-else-if="shiftState === 'paused'" class="bg-white border border-hairline rounded-card shadow-card max-w-2xl mx-auto px-6 py-10 text-center">
      <span class="w-12 h-12 rounded-full bg-warning/10 text-warning-ink inline-flex items-center justify-center mb-3">
        <Icon name="pause" :size="22" />
      </span>
      <h2 class="text-h2 text-ink">Shift paused</h2>
      <p class="text-[13px] text-subtext mt-1 max-w-sm mx-auto">
        The shift timer is stopped — paused time never counts against your rate. Resume to keep working the priority feed.
      </p>
      <div class="flex items-center justify-center gap-2 mt-5">
        <Btn variant="primary" icon="play" @click="resumeShift">Resume shift</Btn>
        <Btn variant="danger" icon="logout" @click="endShift">End shift</Btn>
      </div>
    </div>

    <!-- Queue clear -->
    <div v-else-if="done" class="bg-white border border-hairline rounded-card shadow-card max-w-2xl mx-auto">
      <div class="px-6 py-8 text-center border-b border-hairline">
        <span class="w-12 h-12 rounded-full bg-success/10 text-success-ink inline-flex items-center justify-center mb-3">
          <Icon name="check" :size="22" />
        </span>
        <h2 class="text-h2 text-ink">Queue clear</h2>
        <p class="text-[13px] text-subtext mt-1">Every release in the feed has been processed. In production the feed keeps filling as new releases enter QC.</p>
      </div>
      <div class="grid grid-cols-2 sm:grid-cols-4 divide-x divide-hairline border-b border-hairline">
        <div v-for="s in summaryStats" :key="s.label" class="px-4 py-3 text-center">
          <p class="text-2xs uppercase text-prompt">{{ s.label }}</p>
          <p class="text-lg font-bold text-ink tabular-nums mt-0.5">{{ s.value }}</p>
        </div>
      </div>
      <div v-if="reasonBreakdown.length" class="px-6 py-4 border-b border-hairline">
        <p class="text-2xs uppercase text-prompt mb-2">Flag reasons this session</p>
        <div class="space-y-1.5">
          <div v-for="r in reasonBreakdown" :key="r.label" class="flex items-center justify-between text-[13px]">
            <span class="text-ink">{{ r.label }}</span>
            <span class="text-subtext tabular-nums">{{ r.count }}</span>
          </div>
        </div>
      </div>
      <p v-if="fixes.length" class="px-6 py-3 border-b border-hairline text-[13px] text-subtext text-center">
        <span class="font-semibold text-ink tabular-nums">{{ fixes.length }}</span>
        {{ fixes.length === 1 ? 'fix' : 'fixes' }} made inline this session, on
        <span class="font-semibold text-ink tabular-nums">{{ fixedReleases }}</span>
        {{ fixedReleases === 1 ? 'release' : 'releases' }}.
      </p>
      <div class="px-6 py-4 flex items-center justify-center gap-2">
        <Btn variant="primary" icon="logout" @click="endShift">End shift</Btn>
        <Btn icon="inbox" @click="$router.push('/qc/ingestion-queue')">Back to Ingestion Queue</Btn>
        <Btn icon="refresh" @click="undo" v-if="decisions.length">Undo last decision</Btn>
      </div>
    </div>

    <!-- Review workspace -->
    <Transition v-else name="qc-item" mode="out-in">
      <div :key="current.id">
        <!-- Priority: why this release is next -->
        <div class="flex flex-wrap items-center gap-2 mb-4 bg-white border border-hairline rounded-card shadow-card px-4 py-2.5">
          <span class="inline-flex items-center gap-1.5 text-xs font-bold text-accent bg-accent-soft rounded-full px-2.5 py-1">
            <Icon name="filter" :size="11" /> Priority {{ priorityScore(current) }}
          </span>
          <span v-for="f in priorityFactors(current)" :key="f" class="text-xs font-medium text-subtext bg-lavender rounded-full px-2.5 py-1">{{ f }}</span>
          <span v-if="nextUp" class="ml-auto text-xs text-prompt">
            Up next: <span class="text-subtext font-medium">{{ nextUp.title }} — {{ nextUp.artist }}</span> · {{ priorityScore(nextUp) }}
          </span>
        </div>

        <div class="grid grid-cols-1 xl:grid-cols-[280px_minmax(0,1fr)_320px] gap-4 items-start">
        <!-- Left: artwork + release facts -->
        <div class="space-y-4">
          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div :class="['aspect-square bg-gradient-to-br relative', current.art]">
              <div class="absolute inset-0 flex flex-col items-center justify-center text-center px-4">
                <p class="text-white/95 font-satoshi font-bold text-lg leading-tight drop-shadow">{{ current.title }}</p>
                <p class="text-white/75 text-xs mt-1 drop-shadow">{{ current.artist }}</p>
              </div>
              <span class="absolute bottom-2 right-2 text-[10px] font-medium text-white/80 bg-black/25 rounded px-1.5 py-0.5">Artwork preview</span>
            </div>
            <div class="px-3.5 py-2.5 flex items-center justify-between">
              <p class="text-xs text-subtext">Compare against metadata →</p>
              <Btn size="sm" variant="ghost" icon="download">Full size</Btn>
            </div>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card p-4">
            <div class="flex items-center justify-between mb-2.5">
              <h2 class="text-h3 text-ink">Release</h2>
              <StatusBadge v-if="skippedIds.has(current.id)" variant="warning" label="Skipped earlier" />
            </div>
            <dl class="space-y-1.5 text-[13px]">
              <div v-for="f in releaseFacts" :key="f.label" class="flex items-baseline justify-between gap-3">
                <dt class="text-subtext flex-shrink-0">{{ f.label }}</dt>
                <dd class="text-ink font-medium text-right truncate" :class="f.muted ? 'text-prompt font-normal' : ''">{{ f.value }}</dd>
              </div>
            </dl>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div class="px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Attributes</h2>
              <p class="text-xs text-subtext mt-0.5">Click a row to change it. Saves straight away.</p>
            </div>
            <button
              v-for="a in attributeRows"
              :key="a.key"
              type="button"
              role="switch"
              :aria-checked="a.on"
              @click="toggleAttribute(a.key)"
              class="w-full flex items-center justify-between gap-3 px-4 py-2 text-left border-b border-hairline hover:bg-lavender-soft/60 transition-colors"
            >
              <span class="text-[13px] text-ink">{{ a.label }}</span>
              <StatusBadge :variant="a.variant" :label="a.value" />
            </button>
            <div class="px-4 py-2.5">
              <p class="text-[13px] text-ink mb-1.5">AI contribution</p>
              <div class="grid grid-cols-3 gap-1 p-0.5 bg-lavender rounded-control" role="radiogroup" aria-label="AI contribution">
                <button
                  v-for="opt in aiContributionOptions"
                  :key="opt"
                  type="button"
                  role="radio"
                  :aria-checked="current.attributes.aiContribution === opt"
                  @click="setAiContribution(opt)"
                  :class="[
                    'h-7 rounded-md text-xs font-medium transition-colors',
                    current.attributes.aiContribution === opt ? 'bg-white text-ink shadow-card' : 'text-subtext hover:text-ink'
                  ]"
                >{{ opt }}</button>
              </div>
            </div>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card p-4">
            <h2 class="text-h3 text-ink mb-2.5">Owner</h2>
            <a :href="`mailto:${current.user}`" class="text-[13px] text-info-ink hover:underline break-all">{{ current.user }}</a>
            <div class="flex items-center gap-2 mt-2">
              <StatusBadge variant="info" :label="current.plan" />
              <StatusBadge
                :variant="current.priorFlags > 1 ? 'warning' : 'neutral'"
                :label="`${current.priorFlags} prior ${current.priorFlags === 1 ? 'flag' : 'flags'}`"
              />
            </div>
            <p class="text-xs text-subtext mt-2">Member since {{ current.memberSince }}</p>
            <div class="flex items-center gap-2 mt-3">
              <Btn size="sm" icon="external" :href="legacyAdmin.user(current.userId)">View account</Btn>
              <Btn size="sm" icon="eye" @click="$router.push(`/releases/${current.id}`)">Full release</Btn>
            </div>
            <p class="text-xs text-prompt mt-1.5">Account screens open in the legacy admin.</p>
          </div>
        </div>

        <!-- Centre: notes + checks + tracks + stores -->
        <div class="space-y-4 min-w-0">
          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Release notes <span class="text-subtext font-normal">· {{ current.notes.length }}</span></h2>
              <p class="text-xs text-prompt hidden sm:block">N to add a note</p>
            </div>
            <div v-if="current.notes.length" class="divide-y divide-hairline">
              <div v-for="(n, i) in current.notes" :key="i" class="flex items-start gap-3 px-4 py-2.5">
                <span :class="['w-6 h-6 rounded-full flex items-center justify-center flex-shrink-0 mt-px', n.system ? 'bg-lavender text-subtext' : 'bg-accent-soft text-accent']">
                  <Icon :name="n.system ? 'gear' : 'user'" :size="12" />
                </span>
                <div class="min-w-0 flex-1">
                  <p class="text-[13px] text-ink leading-snug">{{ n.text }}</p>
                  <p class="text-xs text-subtext mt-0.5">{{ n.author }} · {{ n.time }}</p>
                </div>
              </div>
            </div>
            <p v-else class="px-4 py-2.5 text-[13px] text-subtext">No notes on this release.</p>
            <form @submit.prevent="addNote" class="flex items-center gap-2 px-4 py-2.5 border-t border-hairline bg-lavender-soft/60">
              <input
                ref="noteInput"
                v-model="noteDraft"
                type="text"
                aria-label="Add an internal note"
                placeholder="Add an internal note for the QC team…"
                class="flex-1 min-w-0 h-8 rounded-control border border-hairline-strong bg-white text-[13px] text-ink px-3 placeholder:text-prompt focus:border-accent focus:ring-2 focus:ring-accent/20 transition-shadow"
                @keydown.esc="($event.target as HTMLInputElement).blur()"
              />
              <Btn size="sm" variant="primary" type="submit" icon="plus">Add note</Btn>
            </form>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Automated checks</h2>
              <StatusBadge :variant="checkSummary.variant" :label="checkSummary.label" />
            </div>
            <div class="divide-y divide-hairline">
              <div v-for="c in displayChecks" :key="c.label" class="flex items-center gap-3 px-4 py-2.5">
                <span :class="['w-6 h-6 rounded-full flex items-center justify-center flex-shrink-0', checkTint[c.status]]">
                  <Icon :name="checkIcon[c.status]" :size="12" />
                </span>
                <p class="text-[13px] font-medium text-ink w-44 flex-shrink-0">{{ c.label }}</p>
                <p class="text-[13px] min-w-0 truncate" :class="c.status === 'pass' ? 'text-subtext' : c.status === 'warn' ? 'text-warning-ink' : 'text-danger-ink'">{{ c.detail }}</p>
              </div>
            </div>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Tracks <span class="text-subtext font-normal">· {{ current.tracks.length }}</span></h2>
              <p class="text-xs text-prompt hidden sm:block">↑↓ select · space to play</p>
            </div>
            <div class="divide-y divide-hairline">
              <div
                v-for="(t, i) in current.tracks"
                :key="t.isrc"
                @click="trackIdx = i"
                :class="[
                  'flex items-center gap-3 px-4 py-2.5 cursor-pointer transition-colors',
                  trackIdx === i ? 'bg-accent-soft/60' : 'hover:bg-lavender-soft/60'
                ]"
              >
                <button
                  @click.stop="toggleTrack(i)"
                  :aria-label="playingTrack === i && isPlaying ? `Pause ${t.title}` : `Play ${t.title}`"
                  :class="[
                    'w-7 h-7 rounded-full flex items-center justify-center flex-shrink-0 transition-colors',
                    playingTrack === i ? 'bg-accent text-white' : 'bg-white text-ink border border-hairline-strong hover:border-prompt'
                  ]"
                >
                  <Icon :name="playingTrack === i && isPlaying ? 'pause' : 'play'" :size="11" />
                </button>
                <div class="min-w-0 flex-1">
                  <p class="text-[13px] font-medium text-ink truncate">{{ t.number }}. {{ t.title }}</p>
                  <p class="text-xs text-subtext">{{ t.isrc }}</p>
                </div>
                <div class="flex items-center gap-2 flex-shrink-0" @click.stop>
                  <button
                    v-if="!t.aiLanguageMatch && t.detectedLanguage"
                    type="button"
                    @click="setTrackLanguage(i, t.detectedLanguage)"
                    class="text-xs font-medium text-warning-ink bg-warning/10 hover:bg-warning/20 rounded-full px-2.5 py-1 transition-colors whitespace-nowrap"
                  >
                    Audio sounds {{ t.detectedLanguage }} · Apply
                  </button>
                  <select
                    :value="t.language"
                    :aria-label="`Language for ${t.title}`"
                    @change="onLanguageChange(i, $event)"
                    :class="[
                      'h-7 rounded-control border bg-white text-xs text-ink pl-2 pr-1 cursor-pointer focus:border-accent focus:ring-2 focus:ring-accent/20 transition-shadow',
                      t.aiLanguageMatch ? 'border-hairline-strong' : 'border-warning'
                    ]"
                  >
                    <option v-for="lang in qcLanguages" :key="lang" :value="lang">{{ lang }}</option>
                  </select>
                </div>
                <StatusBadge
                  v-if="t.explicit !== 'Not Explicit'"
                  :variant="t.explicit === 'Explicit' ? 'warning' : 'neutral'"
                  :label="t.explicit"
                />
                <span class="text-xs text-subtext tabular-nums flex-shrink-0">{{ formatDuration(t.duration) }}</span>
              </div>
            </div>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Stores <span class="text-subtext font-normal">· {{ current.stores.length }} of {{ qcStores.length }} selected</span></h2>
              <p class="text-xs text-prompt hidden sm:block">Click a store to deselect it</p>
            </div>
            <div class="px-4 py-3 border-b border-hairline">
              <p class="text-2xs uppercase text-prompt mb-2">Quick deselect</p>
              <div class="flex flex-wrap gap-1.5">
                <button
                  v-for="o in quickDeselectOptions"
                  :key="o.id"
                  type="button"
                  role="switch"
                  :aria-checked="current.quickDeselect.includes(o.id)"
                  @click="toggleQuickDeselect(o.id)"
                  :class="[
                    'inline-flex items-center gap-1.5 h-7 px-2.5 rounded-full border text-xs font-medium transition-colors',
                    current.quickDeselect.includes(o.id)
                      ? 'bg-ink text-white border-ink'
                      : 'bg-white text-ink border-hairline-strong hover:bg-lavender-soft hover:border-prompt'
                  ]"
                >
                  <Icon :name="current.quickDeselect.includes(o.id) ? 'check' : 'plus'" :size="11" />
                  {{ o.label }}
                </button>
              </div>
            </div>
            <div class="px-4 py-3 flex flex-wrap gap-1.5">
              <button
                v-for="store in qcStores"
                :key="store"
                type="button"
                :aria-pressed="current.stores.includes(store)"
                @click="toggleStore(store)"
                :class="[
                  'inline-flex items-center gap-1.5 h-7 px-2.5 rounded-full border text-xs font-medium transition-colors',
                  current.stores.includes(store)
                    ? 'bg-accent-soft text-accent border-accent/20 hover:border-accent/50'
                    : 'bg-white text-subtext border-hairline-strong line-through hover:bg-lavender-soft'
                ]"
              >
                <Icon :name="current.stores.includes(store) ? 'check' : 'x'" :size="11" />
                {{ store }}
              </button>
            </div>
          </div>
        </div>

        <!-- Right: decision rail -->
        <div class="space-y-4 xl:sticky xl:top-[72px] xl:flex xl:flex-col xl:max-h-[calc(100vh-88px)]">
          <div
            :class="[
              'bg-white border border-hairline rounded-card p-3 grid grid-cols-2 xl:grid-cols-1 gap-2 flex-shrink-0',
              'fixed left-3 right-3 lg:left-[244px] z-30 shadow-pop xl:static xl:z-auto xl:shadow-card',
              activeTrack ? 'bottom-[84px]' : 'bottom-3'
            ]"
          >
            <button
              @click="decide('pass')"
              class="w-full h-11 rounded-control bg-success-ink text-white font-semibold text-[14px] flex items-center justify-center gap-2 hover:bg-success-ink/90 transition-colors focus-visible:ring-2 focus-visible:ring-success/50"
            >
              <Icon name="check" :size="16" /> Pass release
              <kbd class="ml-1 text-[10px] font-medium border border-white/30 rounded px-1.5 py-px">P</kbd>
            </button>
            <button
              @click="decide('flag')"
              :disabled="!selectedReasons.size"
              :class="[
                'w-full h-11 rounded-control font-semibold text-[14px] flex items-center justify-center gap-2 transition-colors focus-visible:ring-2 focus-visible:ring-danger/50',
                selectedReasons.size ? 'bg-danger text-white hover:bg-danger/90' : 'bg-lavender text-prompt cursor-not-allowed'
              ]"
            >
              <Icon name="flag" :size="15" /> Flag release
              <kbd class="ml-1 text-[10px] font-medium rounded px-1.5 py-px border" :class="selectedReasons.size ? 'border-white/30' : 'border-prompt/40'">F</kbd>
            </button>
            <div class="col-span-2 xl:col-span-1 flex items-center gap-2">
              <button
                @click="decide('skip')"
                title="Moves this release to the back of the queue — it still needs a decision"
                class="flex-1 h-8 rounded-control text-[13px] font-medium text-subtext hover:text-ink hover:bg-lavender-soft transition-colors flex items-center justify-center gap-1.5"
              >
                Skip <kbd class="text-[10px] border border-hairline-strong rounded px-1 py-px">S</kbd>
              </button>
              <button
                @click="undo"
                :disabled="!decisions.length"
                :class="[
                  'flex-1 h-8 rounded-control text-[13px] font-medium transition-colors flex items-center justify-center gap-1.5',
                  decisions.length ? 'text-subtext hover:text-ink hover:bg-lavender-soft' : 'text-prompt cursor-not-allowed'
                ]"
              >
                Undo <kbd class="text-[10px] border border-hairline-strong rounded px-1 py-px">U</kbd>
              </button>
            </div>
            <p v-if="!selectedReasons.size" class="hidden xl:block text-xs text-subtext text-center">Flagging requires at least one reason.</p>
          </div>

          <div class="bg-white border border-hairline rounded-card shadow-card overflow-hidden xl:flex xl:flex-col xl:min-h-0">
            <div class="px-4 py-3 border-b border-hairline">
              <h2 class="text-h3 text-ink">Flag reasons</h2>
              <p class="text-xs text-subtext mt-0.5">Toggle with keys 1–9. Selected reasons are emailed to the customer.</p>
            </div>
            <div class="py-1 xl:overflow-y-auto xl:min-h-0">
              <label
                v-for="r in flagReasons"
                :key="r.id"
                :class="[
                  'flex items-start gap-2.5 px-4 py-1.5 cursor-pointer transition-colors',
                  selectedReasons.has(r.id) ? 'bg-danger/5' : 'hover:bg-lavender-soft/60'
                ]"
              >
                <input
                  type="checkbox"
                  class="mt-0.5 accent-[#5f1fff] w-3.5 h-3.5 flex-shrink-0"
                  :checked="selectedReasons.has(r.id)"
                  @change="toggleReason(r.id)"
                />
                <span class="min-w-0">
                  <span class="text-[13px] leading-snug block" :class="selectedReasons.has(r.id) ? 'text-danger-ink font-medium' : 'text-ink'">{{ r.label }}</span>
                  <span class="text-[10px] uppercase tracking-wide text-prompt">{{ r.id }} · {{ r.category }}</span>
                </span>
              </label>
            </div>
            <div class="px-4 pb-3 pt-1">
              <TextAreaField v-model="note" placeholder="Note to the customer, sent with the flag…" :rows="2" />
            </div>
          </div>
        </div>
        </div>
      </div>
    </Transition>

    <div v-if="shiftState === 'active' && !done" class="h-32 xl:hidden"></div>

    <Transition name="qc-toast">
      <div
        v-if="toast"
        role="status"
        aria-live="polite"
        class="fixed bottom-24 left-1/2 lg:left-[calc(50%+116px)] -translate-x-1/2 z-50 flex items-center gap-2 bg-ink text-white text-[13px] font-medium rounded-control shadow-pop px-3.5 py-2"
      >
        <Icon name="check" :size="14" class="text-success" />
        {{ toast }}
      </div>
    </Transition>

    <div v-if="activeTrack" class="h-20"></div>
    <PlayerBar
      ref="playerRef"
      :track="activeTrack"
      @close="playingTrack = null"
      @playing="isPlaying = $event"
      @previous="stepPlaying(-1)"
      @next="stepPlaying(1)"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import Btn from '../../components/ui/Btn.vue'
import Icon from '../../components/ui/Icon.vue'
import StatusBadge from '../../components/ui/StatusBadge.vue'
import TextAreaField from '../../components/ui/TextAreaField.vue'
import PlayerBar, { type PlayerTrack } from '../../components/ui/PlayerBar.vue'
import { legacyAdmin } from '../../data/legacy'
import {
  qcReviewQueue,
  qcStores,
  qcLanguages,
  quickDeselectOptions,
  aiContributionOptions,
  flagReasons,
  qcShift,
  priorityScore,
  priorityFactors,
  type CheckStatus,
  type QcReviewItem,
  type QcAttributes,
  type AiContribution,
} from '../../data/mockQc'

type Action = 'pass' | 'flag' | 'skip'

interface Decision {
  id: number
  action: Action
  reasons: number[]
  /** The working copy, so undo brings back any inline fixes made to it. */
  item: QcReviewItem
}

// The feed is priority-ordered — highest score first — and assigns the next
// release automatically after every decision. Skipping never removes a release
// from the queue: it only moves it to the back of this reviewer's session.
const total = qcReviewQueue.length
const byPriority = (items: QcReviewItem[]) => [...items].sort((a, b) => priorityScore(b) - priorityScore(a))
// Reviewers fix things inline, so the session works on its own copies and the
// seed data stays clean for the next shift.
const freshQueue = (): QcReviewItem[] => byPriority(JSON.parse(JSON.stringify(qcReviewQueue)))
const pending = ref<QcReviewItem[]>(freshQueue())
const decisions = ref<Decision[]>([])
const skippedIds = ref(new Set<number>())
const selectedReasons = ref(new Set<number>())
const note = ref('')

const done = computed(() => pending.value.length === 0)
const current = computed(() => pending.value[0] ?? qcReviewQueue[0])
const nextUp = computed(() => pending.value[1] ?? null)
const position = computed(() => Math.min(decisions.value.length + 1, total))
const remaining = computed(() => Math.max(pending.value.length - 1, 0))
const progress = computed(() => decisions.value.length / total)
const skippedCount = computed(() => pending.value.filter(r => skippedIds.value.has(r.id)).length)

// ── Shift state ──────────────────────────────────────────────────────────────
// The timer only accrues while the shift is active; paused time never counts
// against the rate. Loads mid-shift from the seeded baseline for the demo.

type ShiftState = 'active' | 'paused' | 'ended'
const shiftState = ref<ShiftState>('active')
const seed = ref({ ...qcShift })
const accumulatedMs = ref(0)
const resumedAt = ref(Date.now())
const now = ref(Date.now())

const activeHours = computed(() => {
  const liveMs = accumulatedMs.value + (shiftState.value === 'active' ? now.value - resumedAt.value : 0)
  return seed.value.activeHours + liveMs / 3_600_000
})

const pauseShift = () => {
  if (shiftState.value !== 'active') return
  accumulatedMs.value += Date.now() - resumedAt.value
  shiftState.value = 'paused'
}

const resumeShift = () => {
  if (shiftState.value !== 'paused') return
  resumedAt.value = Date.now()
  now.value = Date.now()
  shiftState.value = 'active'
}

const endShift = () => {
  if (shiftState.value === 'active') accumulatedMs.value += Date.now() - resumedAt.value
  now.value = Date.now()
  shiftState.value = 'ended'
}

const startShift = () => {
  seed.value = { activeHours: 0, reviewed: 0, approved: 0, flagged: 0 }
  decisions.value = []
  skippedIds.value = new Set()
  fixes.value = []
  pending.value = freshQueue()
  accumulatedMs.value = 0
  resumedAt.value = Date.now()
  now.value = Date.now()
  resetItemState()
  shiftState.value = 'active'
}

// ── Session analytics ────────────────────────────────────────────────────────
// Shift baseline (since 09:00) + everything decided in this live session.

const sessionPassed = computed(() => decisions.value.filter(d => d.action === 'pass').length)
const sessionFlagged = computed(() => decisions.value.filter(d => d.action === 'flag').length)
const sessionReviewed = computed(() => sessionPassed.value + sessionFlagged.value)

const shiftReviewed = computed(() => seed.value.reviewed + sessionReviewed.value)
const shiftApproved = computed(() => seed.value.approved + sessionPassed.value)
const shiftFlagged = computed(() => seed.value.flagged + sessionFlagged.value)

const perHour = computed(() => (shiftReviewed.value / Math.max(activeHours.value, 0.25)).toFixed(1))
const approvedPct = computed(() =>
  shiftReviewed.value ? Math.round((shiftApproved.value / shiftReviewed.value) * 100) : 0
)

const shiftClock = computed(() => {
  const totalMin = Math.floor(activeHours.value * 60)
  return `${Math.floor(totalMin / 60)}:${String(totalMin % 60).padStart(2, '0')}`
})

const sessionStats = computed(() => [
  { label: 'Shift output', value: String(shiftReviewed.value), unit: '' },
  { label: 'Per hour', value: perHour.value, unit: '/hr' },
  { label: 'Approved', value: String(approvedPct.value), unit: '%' },
  { label: 'Shift time', value: shiftClock.value, unit: '' },
])

const summaryStats = computed(() => [
  { label: 'Reviewed', value: String(sessionReviewed.value) },
  { label: 'Passed', value: String(sessionPassed.value) },
  { label: 'Flagged', value: String(sessionFlagged.value) },
  { label: 'Shift rate', value: `${perHour.value}/hr` },
])

const endedStats = computed(() => [
  { label: 'Reviewed', value: String(shiftReviewed.value) },
  { label: 'Passed', value: String(shiftApproved.value) },
  { label: 'Flagged', value: String(shiftFlagged.value) },
  { label: 'Per hour', value: perHour.value },
  { label: 'Approved', value: `${approvedPct.value}%` },
  { label: 'Active time', value: shiftClock.value },
])

const reasonBreakdown = computed(() => {
  const counts = new Map<number, number>()
  for (const d of decisions.value) {
    for (const r of d.reasons) counts.set(r, (counts.get(r) ?? 0) + 1)
  }
  return [...counts.entries()]
    .map(([id, count]) => ({ label: flagReasons.find(r => r.id === id)?.label ?? '', count }))
    .sort((a, b) => b.count - a.count)
})

// ── Check + fact display ─────────────────────────────────────────────────────

const checkTint: Record<CheckStatus, string> = {
  pass: 'bg-success/10 text-success-ink',
  warn: 'bg-warning/10 text-warning-ink',
  fail: 'bg-danger/10 text-danger-ink',
}
const checkIcon: Record<CheckStatus, string> = {
  pass: 'check',
  warn: 'alert',
  fail: 'x',
}

const checkSummary = computed<{ variant: 'success' | 'warning' | 'danger'; label: string }>(() => {
  const fails = displayChecks.value.filter(c => c.status === 'fail').length
  const warns = displayChecks.value.filter(c => c.status === 'warn').length
  if (fails) return { variant: 'danger', label: `${fails} failed` }
  if (warns) return { variant: 'warning', label: `${warns} to review` }
  return { variant: 'success', label: 'All clear' }
})

// A check the reviewer has fixed inline stops asking for attention.
const displayChecks = computed(() =>
  current.value.autoChecks.map(c => {
    const languageFixed =
      c.label === 'Language detection' &&
      c.status !== 'pass' &&
      current.value.tracks.every(t => t.aiLanguageMatch)
    return languageFixed
      ? { ...c, status: 'pass' as CheckStatus, detail: 'Fixed here: track language now matches the audio' }
      : c
  })
)

const releaseFacts = computed(() => [
  { label: 'Type', value: current.value.releaseType },
  { label: 'Label', value: current.value.label },
  { label: 'Genre', value: current.value.genre },
  { label: 'Language', value: current.value.language },
  { label: 'UPC/EAN', value: current.value.barcode || 'Not assigned', muted: !current.value.barcode },
  { label: 'Release date', value: current.value.releaseDate },
  { label: 'Uploaded', value: current.value.uploadedDate },
  { label: 'Release ID', value: String(current.value.id) },
])

// ── Inline fixes ─────────────────────────────────────────────────────────────
// On the legacy page reviewers correct track language, stores and attributes
// themselves rather than sending the release back. Every change here applies
// at once (no edit mode) and confirms itself with a toast.

const fixes = ref<{ releaseId: number; label: string }[]>([])
const fixedReleases = computed(() => new Set(fixes.value.map(f => f.releaseId)).size)
const toast = ref('')
let toastTimer: ReturnType<typeof setTimeout> | null = null

const saved = (label: string) => {
  fixes.value.push({ releaseId: current.value.id, label })
  toast.value = `${label} · saved`
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toast.value = '' }, 2400)
}

const setTrackLanguage = (i: number, language: string) => {
  const t = current.value.tracks[i]
  if (!t || t.language === language) return
  t.language = language
  t.aiLanguageMatch = !t.detectedLanguage || t.detectedLanguage === language
  saved(`Track ${t.number} language set to ${language}`)
}

// Hand focus back to the page so the P / F / S shortcuts keep working.
const onLanguageChange = (i: number, e: Event) => {
  const el = e.target as HTMLSelectElement
  setTrackLanguage(i, el.value)
  el.blur()
}

const toggleStore = (store: string) => {
  const r = current.value
  const selected = r.stores.includes(store)
  r.stores = selected ? r.stores.filter(s => s !== store) : qcStores.filter(s => s === store || r.stores.includes(s))
  saved(`${store} ${selected ? 'deselected' : 'reselected'}`)
}

const toggleQuickDeselect = (id: string) => {
  const r = current.value
  const opt = quickDeselectOptions.find(o => o.id === id)
  if (!opt) return
  const on = r.quickDeselect.includes(id)
  r.quickDeselect = on ? r.quickDeselect.filter(x => x !== id) : [...r.quickDeselect, id]
  if (opt.stores.length) {
    r.stores = on
      ? qcStores.filter(s => r.stores.includes(s) || opt.stores.includes(s))
      : r.stores.filter(s => !opt.stores.includes(s))
  }
  saved(`${opt.label} ${on ? 'removed' : 'applied'}`)
}

type AttributeKey = Exclude<keyof QcAttributes, 'aiContribution'>

const attributeRows = computed(() => {
  const a = current.value.attributes
  const row = (key: AttributeKey, label: string, yes: string, no: string, yesTone: 'warning' | 'info') => ({
    key,
    label,
    on: a[key],
    value: a[key] ? yes : no,
    variant: a[key] ? yesTone : ('neutral' as const),
  })
  return [
    row('containsCovers', 'Contains covers', 'Covers', 'No covers', 'warning'),
    row('streamingOnly', 'Streaming only', 'Yes', 'No', 'info'),
    row('aiGenerated', 'AI generated', 'Yes', 'No', 'warning'),
  ]
})

const toggleAttribute = (key: AttributeKey) => {
  const a = current.value.attributes
  a[key] = !a[key]
  const label = attributeRows.value.find(r => r.key === key)?.label ?? key
  saved(`${label} set to ${a[key] ? 'yes' : 'no'}`)
}

const setAiContribution = (value: AiContribution) => {
  const a = current.value.attributes
  if (a.aiContribution === value) return
  a.aiContribution = value
  saved(`AI contribution set to ${value}`)
}

// ── Release notes ────────────────────────────────────────────────────────────

const noteDraft = ref('')
const noteInput = ref<HTMLInputElement | null>(null)

const addNote = () => {
  const text = noteDraft.value.trim()
  if (!text) return
  current.value.notes.push({ author: 'James Keane', time: 'Just now', text })
  noteDraft.value = ''
  toast.value = 'Note added · saved'
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => { toast.value = '' }, 2400)
}

// ── Decisions ────────────────────────────────────────────────────────────────

const resetItemState = () => {
  selectedReasons.value = new Set()
  note.value = ''
  noteDraft.value = ''
  trackIdx.value = 0
  playingTrack.value = null
}

const decide = (action: Action) => {
  if (done.value || shiftState.value !== 'active') return
  if (action === 'flag' && !selectedReasons.value.size) return
  if (action === 'skip') {
    // Personal pass-over: rotate to the back of the queue, still undecided.
    if (pending.value.length > 1) {
      const item = pending.value.shift()!
      skippedIds.value = new Set(skippedIds.value).add(item.id)
      pending.value.push(item)
      resetItemState()
    }
    return
  }
  const item = pending.value.shift()!
  decisions.value.push({
    id: item.id,
    action,
    reasons: action === 'flag' ? [...selectedReasons.value] : [],
    item,
  })
  resetItemState()
}

const undo = () => {
  if (shiftState.value !== 'active') return
  const last = decisions.value.pop()
  if (!last) return
  pending.value.unshift(last.item)
  resetItemState()
}

const toggleReason = (id: number) => {
  const next = new Set(selectedReasons.value)
  next.has(id) ? next.delete(id) : next.add(id)
  selectedReasons.value = next
}

// ── Track preview ────────────────────────────────────────────────────────────

const trackIdx = ref(0)
const playingTrack = ref<number | null>(null)
const isPlaying = ref(false)
const playerRef = ref<InstanceType<typeof PlayerBar> | null>(null)

const activeTrack = computed<PlayerTrack | null>(() => {
  if (done.value || playingTrack.value === null) return null
  const t = current.value.tracks[playingTrack.value]
  if (!t) return null
  return { title: t.title, artist: current.value.artist, duration: t.duration }
})

const toggleTrack = (i: number) => {
  trackIdx.value = i
  if (playingTrack.value !== i) {
    playingTrack.value = i
  } else if (isPlaying.value) {
    playerRef.value?.pause()
  } else {
    playerRef.value?.play()
  }
}

const stepPlaying = (dir: 1 | -1) => {
  if (playingTrack.value === null) return
  const n = current.value.tracks.length
  playingTrack.value = (playingTrack.value + dir + n) % n
  trackIdx.value = playingTrack.value
}

const formatDuration = (s: number) => `${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}`

// ── Keyboard ─────────────────────────────────────────────────────────────────

const onKeydown = (e: KeyboardEvent) => {
  const target = e.target as HTMLElement
  if (e.metaKey || e.ctrlKey || e.altKey) return
  const typing =
    target.tagName === 'TEXTAREA' ||
    target.tagName === 'SELECT' ||
    (target.tagName === 'INPUT' && (target as HTMLInputElement).type !== 'checkbox')
  if (typing) return
  if (shiftState.value !== 'active') return

  if (done.value) {
    if (e.key.toLowerCase() === 'u') { e.preventDefault(); undo() }
    return
  }

  const key = e.key.toLowerCase()
  if (key >= '1' && key <= '9') {
    e.preventDefault()
    toggleReason(Number(key))
  } else if (key === 'p') {
    e.preventDefault()
    decide('pass')
  } else if (key === 'f') {
    e.preventDefault()
    decide('flag')
  } else if (key === 's') {
    e.preventDefault()
    decide('skip')
  } else if (key === 'u') {
    e.preventDefault()
    undo()
  } else if (key === 'n') {
    e.preventDefault()
    noteInput.value?.focus()
  } else if (key === ' ') {
    e.preventDefault()
    toggleTrack(trackIdx.value)
  } else if (e.key === 'ArrowDown') {
    e.preventDefault()
    trackIdx.value = Math.min(trackIdx.value + 1, current.value.tracks.length - 1)
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    trackIdx.value = Math.max(trackIdx.value - 1, 0)
  }
}

let clock: ReturnType<typeof setInterval> | null = null

onMounted(() => {
  window.addEventListener('keydown', onKeydown)
  clock = setInterval(() => { now.value = Date.now() }, 1000)
})
onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown)
  if (clock) clearInterval(clock)
  if (toastTimer) clearTimeout(toastTimer)
})
</script>

<style scoped>
.qc-toast-enter-active,
.qc-toast-leave-active {
  transition: opacity 0.15s ease, transform 0.15s ease;
}
.qc-toast-enter-from,
.qc-toast-leave-to {
  opacity: 0;
  transform: translate(-50%, 6px);
}
.qc-item-enter-active,
.qc-item-leave-active {
  transition: opacity 0.15s ease;
}
@media (min-width: 1280px) {
  .qc-item-enter-active,
  .qc-item-leave-active {
    transition: opacity 0.15s ease, transform 0.15s ease;
  }
}
.qc-item-enter-from,
.qc-item-leave-to {
  opacity: 0;
}
@media (min-width: 1280px) {
  .qc-item-enter-from {
    transform: translateX(12px);
  }
  .qc-item-leave-to {
    transform: translateX(-12px);
  }
}
</style>
