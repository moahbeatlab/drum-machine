<template>
  <div>
  <button class="theme-toggle" :title="isLight ? 'Switch to dark mode' : 'Switch to light mode'" @click="toggleTheme">
    {{ isLight ? 'DARK' : 'LIGHT' }}
  </button>

  <div class="app-layout">
    <Sidebar />

    <div class="app-main">
      <div class="app-header">
        <h1 style="margin-bottom:2px">
          Beat Lab <span style="font-size:9px;font-weight:400;color:var(--text-dim);letter-spacing:0.05em">v0.5.0</span>
        </h1>
        <p class="hint" style="margin:4px 0 0">
          A step sequencer built to explore swing, syncopation and groove — inspired by house music.
        </p>
      </div>

      <TransportBar />
      <LibraryPanel />
      <SequencerGrid />

      <p class="hint" style="margin-top:4px">
        Built with
        <a href="https://www.anthropic.com/claude-code" target="_blank" style="color:var(--accent);text-decoration:none">Claude Code</a>
        by
        <a href="https://www.youtube.com/@moahbeatlab" target="_blank" style="color:var(--accent);text-decoration:none">moahbeatlab</a>
      </p>
    </div>
  </div>

  <SP404Modal      v-if="sp404Open" @close="sp404Open = false" />
  <HelpModal       v-if="helpOpen"  @close="helpOpen  = false" />
  <PatternPngModal v-if="pngOpen"   @close="pngOpen   = false" />

  <div class="toast" :class="{ show: !!store.toast }">{{ store.toast }}</div>

  <!-- iOS audio debug panel — remove after debugging -->
  <div style="position:fixed;bottom:60px;left:8px;right:8px;background:#000;color:#0f0;font-family:monospace;font-size:11px;padding:8px;border-radius:6px;z-index:999;opacity:0.9">
    <div>ctx state: <b>{{ audioDebug.state }}</b></div>
    <div>ctx time: <b>{{ audioDebug.time }}</b></div>
    <div>playing: <b>{{ audioDebug.playing }}</b></div>
    <div>steps fired: <b>{{ audioDebug.stepsFired }}</b></div>
    <div>last error: <b>{{ audioDebug.error }}</b></div>
    <button @click="testBeep" style="margin-top:4px;padding:4px 10px;background:#0f0;color:#000;border:none;border-radius:4px;font-family:monospace">TEST BEEP</button>
  </div>
  </div>
</template>

<script setup>
import { ref, onMounted, provide, reactive } from 'vue'
import { useSequencerStore } from './stores/sequencer.js'
import { getSharedPattern } from './lib/urlShare.js'
import { startPlayback, stopPlayback } from './lib/scheduler.js'
import { unlockAudio, getAudioCtx } from './lib/audio.js'
import TransportBar   from './components/TransportBar.vue'
import LibraryPanel   from './components/LibraryPanel.vue'
import SequencerGrid  from './components/SequencerGrid.vue'
import SP404Modal     from './components/SP404Modal.vue'
import HelpModal      from './components/HelpModal.vue'
import PatternPngModal from './components/PatternPngModal.vue'
import Sidebar        from './components/Sidebar.vue'

const store          = useSequencerStore()
const isLight        = ref(false)

const audioDebug = reactive({ state: 'none', time: '?', playing: false, stepsFired: 0, error: '' })

function updateDebug() {
  try {
    const ctx = getAudioCtx()
    audioDebug.state = ctx.state
    audioDebug.time  = ctx.currentTime.toFixed(2)
  } catch(e) { audioDebug.error = e.message }
}

function testBeep() {
  try {
    const ctx = getAudioCtx()
    audioDebug.state = ctx.state
    const osc = ctx.createOscillator()
    const g   = ctx.createGain()
    osc.frequency.value = 440
    g.gain.setValueAtTime(0.3, ctx.currentTime)
    g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.5)
    osc.connect(g); g.connect(ctx.destination)
    osc.start(ctx.currentTime)
    osc.stop(ctx.currentTime + 0.5)
    audioDebug.state = ctx.state + ' (beeped)'
  } catch(e) { audioDebug.error = e.message }
}
const sp404Open      = ref(false)
const helpOpen       = ref(false)
const pngOpen        = ref(false)

provide('openSP404', () => { sp404Open.value = true })
provide('openHelp',  () => { helpOpen.value  = true })
provide('openPng',   () => { pngOpen.value   = true })

function toggleTheme() {
  isLight.value = !isLight.value
  document.documentElement.classList.toggle('light', isLight.value)
  localStorage.setItem('beatLabTheme', isLight.value ? 'light' : 'dark')
}

onMounted(() => {
  // Restore theme
  if (localStorage.getItem('beatLabTheme') === 'light') {
    isLight.value = true
    document.documentElement.classList.add('light')
  }

  // Load from URL if ?p= present
  const shared = getSharedPattern()
  if (shared) {
    store.applyPattern(shared)
    history.replaceState(null, '', location.pathname)
    store.showToast('✓ Pattern loaded from shared link')
  } else {
    store.loadPreset('blueprint')
  }

  // Unlock Web Audio on first gesture (required on iOS)
  function unlockOnce() { unlockAudio(); updateDebug() }
  document.addEventListener('touchstart', unlockOnce, { once: true })
  document.addEventListener('click',      unlockOnce, { once: true })
  setInterval(updateDebug, 500)

  // Space = play/stop
  document.addEventListener('keydown', e => {
    if (e.code === 'Space' && e.target === document.body) {
      e.preventDefault()
      if (store.playing) stopPlayback()
      else startPlayback()
    }
  })
})
</script>
