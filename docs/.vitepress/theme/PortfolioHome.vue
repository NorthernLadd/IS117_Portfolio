<script setup>
import { withBase } from 'vitepress'

const projects = [
  {
    title: 'Olympus T-shirt',
    tone: 'blue',
    status: 'Storefront prototype',
    description: 'A fictional storefront and live style guide for a white T-shirt.',
    contribution: 'I chose the modernist direction and used it across both pages.',
    path: '/projects/olympus.html',
    evidenceLabel: 'Identity changes',
    evidence: 'https://github.com/NorthernLadd/Is117_White_Tshirt/commit/77c045301a05c98690a310c9935a256bca83959c'
  },
  {
    title: 'Red Bull Events',
    tone: 'violet',
    status: 'Group research proposal',
    description: 'A proposed event-discovery flow for spectators planning to attend in person.',
    contribution: 'I researched three event calendars and proposed a ticket or RSVP path.',
    path: '/projects/red-bull-events.html',
    evidenceLabel: 'Research brief',
    evidence: 'https://github.com/NorthernLadd/Is117_Group_Business/blob/main/red-bull-events.md#1-research'
  },
  {
    title: 'Personal portfolio',
    tone: 'teal',
    status: 'VitePress site',
    description: 'A project-first site for technical reviewers and internship hiring teams.',
    contribution: 'I planned the project order and used VitePress to present each contribution alongside its evidence.',
    path: '/projects/portfolio.html',
    evidenceLabel: 'Portfolio plan',
    evidence: 'https://github.com/NorthernLadd/Is117_Plan_Portfolio/blob/main/portfolio-plan.md'
  }
]
</script>

<template>
  <section class="hero" aria-labelledby="portfolio-title">
    <div class="shell hero-inner">
      <p class="eyebrow"><span class="eyebrow-mark" aria-hidden="true"></span> Computer Science Portfolio</p>
      <h1 id="portfolio-title">Justin Santiago<span>.</span></h1>
      <p class="hero-description">I’m an NJIT computer science student seeking a front-end web development internship. I work across the stack with React, Flask, and SQL.</p>
    </div>
  </section>

  <section id="selected-work" class="work-section" aria-labelledby="work-title">
    <div class="shell">
      <div class="section-header">
        <h2 id="work-title">Selected work</h2>
        <a class="text-link section-link" :href="withBase('/projects/')">All projects <span aria-hidden="true">→</span></a>
      </div>

      <div class="project-grid">
        <article v-for="project in projects" :key="project.path" class="project-card" :data-tone="project.tone">
          <p class="project-type">{{ project.status }}</p>
          <h3>{{ project.title }}</h3>
          <p class="project-description">{{ project.description }}</p>
          <p class="project-contribution">{{ project.contribution }}</p>
          <div class="project-actions">
            <a class="text-link" :href="withBase(project.path)" :aria-label="`Read case study: ${project.title}`">Read case study <span aria-hidden="true">→</span></a>
            <a class="text-link evidence-link" :href="project.evidence">{{ project.evidenceLabel }} <span aria-hidden="true">↗</span></a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
