# Publishing Workflow

## Purpose

This document defines the publishing workflow for the Mathai Fenn ecosystem.

The workflow is intentionally:
- local-first
- human-governed
- AI-assisted
- static-first
- version-controlled

The goal is not rapid content production.

The goal is:
> thoughtful and durable publishing.

---

# Core Philosophy

The ecosystem should behave like:
- a reflective editorial environment
- a conceptual publishing system
- a long-lived intellectual archive

not:
- a social media stream
- a content farm
- a rapid publishing machine

---

# Workflow Overview

```text
AI Assistance
↓
Local Editing
↓
11ty Rendering
↓
Local Review
↓
Git Commit
↓
GitHub Push
↓
Vercel Deployment
```

---

# Step-by-Step Workflow

## 1. Concept Formation

Ideas may begin through:
- reflection
- journaling
- dialogue
- AI-assisted exploration
- project discussions
- field observations

At this stage:
- speed matters less than clarity
- exploratory thinking is encouraged

---

## 2. Local Drafting

All writing should first exist locally.

Preferred formats:
- Markdown (`.md`)
- Nunjucks (`.njk`) for structured pages

Reasons:
- ownership
- portability
- version control
- long-term resilience

---

# 3. AI Assistance

AI may assist with:
- structural refinement
- conceptual clarification
- layout generation
- CSS generation
- metadata suggestions
- navigation ideas
- deployment guidance

However:
- conceptual direction remains human-governed
- AI is a collaborator, not an authority

---

# 4. Local Rendering

Render locally using 11ty before publishing.

Start local server:

```bash
npm run start
```

Build static output:

```bash
npm run build
```

Purpose:
- inspect typography
- evaluate pacing
- test navigation
- review emotional atmosphere
- check responsiveness

---

# 5. Git Version Control

After local review:

```bash
git add .
git commit -m "Meaningful description"
```

Git functions as:
- memory
- rollback system
- conceptual history
- ecosystem timeline

---

# 6. GitHub Push

Push changes:

```bash
git push
```

GitHub serves as:
- public repository layer
- collaboration layer
- deployment trigger

---

# 7. Vercel Deployment

Vercel automatically deploys the latest pushed version.

Vercel should function as:
- deployment infrastructure
- hosting layer

not:
- the conceptual center of the ecosystem

---

# Writing Philosophy

The ecosystem prioritizes:
- clarity
- depth
- coherence
- reflective pacing
- conceptual continuity

Avoid:
- rushed publication
- SEO-oriented filler
- manipulative engagement tactics

---

# Content Velocity

Different ecosystem layers evolve at different speeds.

## Fast-Evolving Layers

Examples:
- reflections
- blog
- WalkRight inquiry pages

Characteristics:
- rapid iteration
- active experimentation
- ongoing conceptual development

---

## Slow-Evolving Layers

Examples:
- SAMM foundations
- Fenn Farm
- Eugeria orientation pages
- family identity pages

Characteristics:
- stable structure
- slower refinement
- long-term conceptual continuity

---

# Local-First Philosophy

The ecosystem should remain:
- locally editable
- portable
- independent of platforms

The local repository is the true home of the ecosystem.

GitHub and Vercel are publishing layers.

---

# Future Possibilities

The workflow may later include:
- semantic search
- vector retrieval
- AI-assisted indexing
- contributor pipelines
- automated related-page generation

without altering the core philosophy.

---

# Closing Principle

The publishing workflow should help preserve:
- clarity
- reflection
- continuity
- human judgment

in an increasingly automated world.
