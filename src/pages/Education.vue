<template>
  <section id="education" class="education-page">
    <header class="page-heading">
      <p class="terminal-label"><span class="terminal-dot"></span> ~/learning/index.json</p>
      <h1>{{ $t("educationPage.academicTitles.title") }}</h1>
    </header>

    <div class="education-layout">
      <div class="learning-column">
        <section class="learning-section">
          <header class="section-heading"><span>01</span><h2>{{ $t("educationPage.academicTitles.sectionTitle") }}</h2></header>
          <div class="academic-list">
            <article
              v-for="(academicTitle, index) in academicTitles"
              :key="index"
              class="academic-card"
              :style="{ '--delay': `${index * 70}ms` }"
            >
              <span class="academic-index">0{{ index + 1 }}</span>
              <img :src="academicTitle.logo" :alt="$t(academicTitle.title)" />
              <div class="academic-copy">
                <h3>{{ $t(academicTitle.title) }}</h3>
                <p>{{ $t(academicTitle.school) }}</p>
                <time>{{ $t(academicTitle.years) }}</time>
              </div>
            </article>
          </div>
        </section>

        <section class="learning-section training-section">
          <header class="section-heading"><span>02</span><h2>{{ $t("educationPage.additionalTraining.title") }}</h2></header>
          <div class="training-list">
            <article v-for="training in additionalTraining" :key="$t(training.title)" class="training-card">
              <h3>{{ $t(training.title) }}</h3>
              <p>{{ $t(training.school) }} <span>{{ $t(training.years) }}</span></p>
            </article>
          </div>
          
        </section>
      </div>

      <aside class="language-panel">
        <header class="language-heading">
          <p>// communication</p>
          <h2>{{ $t("educationPage.languages.title") }}</h2>
        </header>
        <article v-for="(language, index) in languages" :key="index" class="language-row">
          <img :src="language.flag" :alt="$t(language.name)" />
          <div class="language-info">
            <div class="language-label">
              <h3>{{ $t(language.name) }}</h3>
              <span>{{ $t(language.level) }}</span>
            </div>
            <div class="level-bars" :aria-label="$t(language.level)">
              <i v-for="n in 4" :key="n" :class="{ filled: n <= language.progress }"></i>
            </div>
          </div>
        </article>
      </aside>
    </div>
  </section>
</template>

<script setup>
import logoES from '@/assets/images/languages/es.png'
import logoCAT from '@/assets/images/languages/cat.png'
import logoEN from '@/assets/images/languages/en.png'
import logoFJE from '@/assets/images/education/fje.jpeg'

const academicTitles = [
  {
    title: "educationPage.academicTitles.asix.title",
    school: "educationPage.academicTitles.asix.school",
    years: "educationPage.academicTitles.asix.years",
    logo: logoFJE,
  },
  {
    title: "educationPage.academicTitles.daw.title",
    school: "educationPage.academicTitles.daw.school",
    years: "educationPage.academicTitles.daw.years",
    logo: logoFJE,
  },
  {
    title: "educationPage.academicTitles.smx.title",
    school: "educationPage.academicTitles.smx.school",
    years: "educationPage.academicTitles.smx.years",
    logo: logoFJE,
  },
];

const languages = [
  {
    name: "educationPage.languages.spanish.title",
    level: "educationPage.languages.spanish.level",
    progress: 4,
    flag: logoES,
  },
  {
    name: "educationPage.languages.catalan.title",
    level: "educationPage.languages.catalan.level",
    progress: 3,
    flag: logoCAT,
  },
  {
    name: "educationPage.languages.english.title",
    level: "educationPage.languages.english.level",
    progress: 2,
    flag: logoEN,
  },
];

const additionalTraining = [
  {
    title: "educationPage.additionalTraining.iaDevelopment.title",
    school: "educationPage.additionalTraining.iaDevelopment.school",
    years: "educationPage.additionalTraining.iaDevelopment.years",
    logo: logoFJE,
  },
  {
    title: "educationPage.additionalTraining.iaFlows.title",
    school: "educationPage.additionalTraining.iaFlows.school",
    years: "educationPage.additionalTraining.iaFlows.years",
    logo: logoFJE,
  },
];
</script>

<style scoped>
.education-page { display: grid; gap: 2rem; padding-bottom: 3rem; }

.page-heading {
  position: relative;
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.15rem 0 1rem;
  border-bottom: 1px solid var(--ide-line);
}

.terminal-label {
  position: absolute;
  top: -0.75rem;
  left: 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0;
  color: var(--ide-cyan);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.7rem;
}

.terminal-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--ide-cyan); box-shadow: 0 0 10px var(--ide-cyan); }

.page-heading h1 {
  margin: 0;
  color: var(--ide-text);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: clamp(2.5rem, 6vw, 5rem);
  line-height: 1;
}

.education-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.4fr) minmax(270px, 0.6fr);
  align-items: start;
  gap: 1.25rem;
}

.learning-column { display: grid; gap: 1.25rem; }

.learning-section {
  padding: 1.25rem;
  background: rgba(25, 31, 46, 0.72);
  border: 1px solid var(--ide-line);
  border-radius: 9px;
}

.section-heading {
  display: flex;
  align-items: baseline;
  gap: 0.65rem;
  margin-bottom: 1rem;
}

.section-heading > span {
  color: var(--ide-violet);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.68rem;
}

.section-heading h2 { margin: 0; color: var(--ide-text); font-size: 1rem; }
.academic-list { display: grid; gap: 0.65rem; }

.academic-card {
  display: grid;
  grid-template-columns: 38px 52px minmax(0, 1fr);
  align-items: center;
  gap: 0.85rem;
  min-width: 0;
  padding: 0.85rem;
  background: rgba(17, 21, 34, 0.7);
  border: 1px solid var(--ide-line);
  border-radius: 7px;
  animation: card-in 0.45s ease both;
  animation-delay: var(--delay);
  transition: border-color 0.18s ease, transform 0.18s ease;
}

.academic-card:hover { transform: translateX(4px); border-color: rgba(170, 150, 245, 0.5); }

.academic-index {
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  color: var(--ide-cyan);
  background: rgba(114, 223, 210, 0.08);
  border: 1px solid rgba(114, 223, 210, 0.17);
  border-radius: 6px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.64rem;
}

.academic-card > img {
  width: 52px;
  height: 52px;
  object-fit: contain;
  padding: 4px;
  background: #f7f8fb;
  border-radius: 6px;
}

.academic-copy { min-width: 0; }
.academic-copy h3 { margin: 0 0 0.35rem; color: var(--ide-text); font-size: 0.91rem; line-height: 1.45; }
.academic-copy p { margin: 0 0 0.25rem; color: var(--ide-violet); font-size: 0.76rem; }
.academic-copy time { color: var(--ide-muted); font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; font-size: 0.65rem; }

.training-section { border-top: 2px solid rgba(121, 184, 255, 0.5); }

.training-empty {
  min-height: 105px;
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: rgba(17, 21, 34, 0.45);
  border: 1px dashed rgba(121, 184, 255, 0.27);
  border-radius: 7px;
}

.empty-prompt {
  width: 42px;
  height: 42px;
  flex: 0 0 42px;
  display: grid;
  place-items: center;
  color: var(--ide-blue);
  border: 1px solid rgba(121, 184, 255, 0.35);
  border-radius: 7px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 1.2rem;
}

.training-empty p { max-width: 420px; margin: 0; color: var(--ide-muted); font-size: 0.82rem; line-height: 1.6; }
.training-list { display: grid; gap: 0.65rem; }

.training-card {
  padding: 1rem;
  background: rgba(17, 21, 34, 0.7);
  border: 1px solid var(--ide-line);
  border-radius: 7px;
}

.training-card h3 { margin: 0 0 0.4rem; color: var(--ide-text); font-size: 0.9rem; }
.training-card p { display: flex; justify-content: space-between; gap: 0.6rem; margin: 0; color: var(--ide-muted); font-size: 0.74rem; }
.training-card p span { color: var(--ide-cyan); font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; }

.language-panel {
  padding: 1.25rem;
  background: linear-gradient(155deg, rgba(33, 39, 59, 0.95), rgba(24, 29, 44, 0.95));
  border: 1px solid rgba(170, 150, 245, 0.25);
  border-radius: 9px;
}

.language-heading { margin-bottom: 0.6rem; padding-bottom: 0.9rem; border-bottom: 1px solid var(--ide-line); }
.language-heading p { margin: 0 0 0.3rem; color: var(--ide-cyan); font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace; font-size: 0.66rem; }
.language-heading h2 { margin: 0; color: var(--ide-text); font-size: 1.15rem; }

.language-row {
  display: grid;
  grid-template-columns: 38px minmax(0, 1fr);
  align-items: center;
  gap: 0.75rem;
  padding: 0.9rem 0;
  border-bottom: 1px solid var(--ide-line);
}

.language-row:last-child { border-bottom: 0; }
.language-row > img { width: 38px; height: 38px; object-fit: cover; border-radius: 50%; }
.language-info { min-width: 0; }
.language-label { display: flex; align-items: baseline; justify-content: space-between; gap: 0.5rem; }
.language-label h3 { margin: 0; color: var(--ide-text); font-size: 0.84rem; }
.language-label span { color: var(--ide-muted); font-size: 0.68rem; }
.level-bars { display: grid; grid-template-columns: repeat(4, 1fr); gap: 4px; margin-top: 0.55rem; }
.level-bars i { height: 4px; background: rgba(230, 233, 244, 0.12); border-radius: 3px; }
.level-bars i.filled { background: var(--ide-cyan); box-shadow: 0 0 9px rgba(114, 223, 210, 0.28); }

@keyframes card-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 850px) {
  .education-layout { grid-template-columns: 1fr; }
  .language-panel { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 0 1rem; }
  .language-heading { grid-column: 1 / -1; }
  .language-row { border-bottom: 0; }
}

@media (max-width: 580px) {
  .page-heading { align-items: start; flex-direction: column; padding-top: 1.25rem; }
  .learning-section, .language-panel { padding: 1rem; }
  .academic-card { grid-template-columns: 34px minmax(0, 1fr); gap: 0.7rem; }
  .academic-index { width: 34px; height: 34px; }
  .academic-card > img { display: none; }
  .language-panel { display: block; }
  .language-row { border-bottom: 1px solid var(--ide-line); }
}
</style>
