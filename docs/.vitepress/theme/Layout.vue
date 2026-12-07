<script setup>
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'
import PortfolioHome from './PortfolioHome.vue'

const { frontmatter, page } = useData()
const links = [
  { label: 'Work', path: '/projects/', file: 'projects/index.md' },
  { label: 'Skills', path: '/skills.html', file: 'skills.md' },
  { label: 'About', path: '/about.html', file: 'about.md' }
]
const isProject = computed(() => page.value.relativePath.startsWith('projects/'))
const isCaseStudy = computed(() => isProject.value && page.value.relativePath !== 'projects/index.md')
const github = 'https://github.com/NorthernLadd'
const linkedin = 'https://www.linkedin.com/in/justin-santiago-aa3231293/'
</script>

<template>
  <a class="skip-link" href="#main-content">Skip to content</a>
  <header class="site-header">
    <div class="shell header-inner">
      <a class="wordmark" :href="withBase('/')" aria-label="Justin Santiago, home">
        <span class="monogram" aria-hidden="true">JS</span>
        <span class="wordmark-name">Justin Santiago</span>
      </a>
      <nav class="site-nav" aria-label="Main navigation">
        <a
          v-for="link in links"
          :key="link.path"
          :href="withBase(link.path)"
          :class="{ active: page.relativePath === link.file || (isProject && link.path === '/projects/') }"
          :aria-current="page.relativePath === link.file ? 'page' : undefined"
        >{{ link.label }}</a>
        <a class="nav-resume" :href="withBase('/justin-santiago-resume.pdf')" aria-label="Résumé (PDF)">Résumé <span aria-hidden="true">↗</span></a>
        <a :href="withBase('/about.html#contact')">Contact</a>
      </nav>
    </div>
  </header>

  <main id="main-content" tabindex="-1" :class="{ 'document-page': frontmatter.layout !== 'portfolio' }">
    <PortfolioHome v-if="frontmatter.layout === 'portfolio'" />
    <div v-else-if="page.isNotFound" class="shell document">
      <h1>Page not found</h1>
      <p><a :href="withBase('/')">Return to the portfolio</a></p>
    </div>
    <div v-else class="shell document">
      <div class="document-inner">
        <a v-if="isCaseStudy" class="back-link" :href="withBase('/projects/')">← All projects</a>
        <Content class="prose" />
      </div>
    </div>
  </main>

  <footer class="site-footer">
    <div class="shell footer-inner">
      <div class="footer-identity">
        <span class="monogram footer-mark" aria-hidden="true">JS</span>
        <span>Justin Santiago</span>
      </div>
      <nav aria-label="Contact links">
        <a :href="github">GitHub <span aria-hidden="true">↗</span></a>
        <a :href="linkedin">LinkedIn <span aria-hidden="true">↗</span></a>
      </nav>
    </div>
  </footer>
</template>
