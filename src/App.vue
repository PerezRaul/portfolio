<template>
  <div class="app-shell">
    <Navbar />
    <main class="main-content">
      <router-view v-slot="{ Component }">
        <Transition name="route" mode="out-in">
          <component :is="Component" />
        </Transition>
      </router-view>
    </main>
  </div>
</template>

<script setup>
import Navbar from '@/components/Navbar.vue'
</script>

<style>
:root {
  --ide-bg: #111522;
  --ide-surface: #191f2e;
  --ide-raised: #20283a;
  --ide-line: rgba(192, 198, 226, 0.13);
  --ide-text: #e6e9f4;
  --ide-muted: #a0a9c1;
  --ide-violet: #aa96f5;
  --ide-cyan: #72dfd2;
  --ide-blue: #79b8ff;
  --ide-coral: #ff829c;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  min-width: 320px;
  background: var(--ide-bg);
  scroll-behavior: smooth;
}

body {
  min-width: 320px;
  margin: 0;
  color: var(--ide-text);
  background:
    radial-gradient(ellipse at 82% 10%, rgba(108, 91, 178, 0.15), transparent 34rem),
    linear-gradient(rgba(179, 190, 225, 0.025) 1px, transparent 1px),
    linear-gradient(90deg, rgba(179, 190, 225, 0.025) 1px, transparent 1px),
    var(--ide-bg);
  background-size: auto, 34px 34px, 34px 34px, auto;
  font-family: "SF Pro Text", "Segoe UI", sans-serif;
}

button,
a {
  -webkit-tap-highlight-color: transparent;
}

.app-shell {
  min-height: 100vh;
  color: var(--ide-text);
  background:
    radial-gradient(ellipse at 82% 10%, rgba(108, 91, 178, 0.15), transparent 34rem),
    linear-gradient(rgba(179, 190, 225, 0.025) 1px, transparent 1px),
    linear-gradient(90deg, rgba(179, 190, 225, 0.025) 1px, transparent 1px),
    var(--ide-bg);
  background-size: auto, 34px 34px, 34px 34px, auto;
}

.main-content {
  width: min(100% - 2rem, 1280px);
  min-height: calc(100vh - 74px);
  margin: 0 auto;
  padding: clamp(1.5rem, 4vw, 3.75rem) 0;
}

.route-enter-active,
.route-leave-active {
  transition: opacity 0.24s ease, transform 0.24s ease;
}

.route-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.route-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

@media (max-width: 575.98px) {
  .main-content {
    width: min(100% - 1.5rem, 1280px);
    padding-top: 1.5rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
