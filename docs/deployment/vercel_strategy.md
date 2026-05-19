# Vercel Deployment Strategy

## Purpose

This document defines the deployment philosophy and hosting strategy for the Mathai Fenn ecosystem.

The ecosystem is designed around:
- one monorepository
- one build system
- multiple conceptual sites
- future separability

The deployment layer should remain:
- simple
- stable
- portable
- reversible

---

# Core Philosophy

Vercel is:
- a deployment layer
- a hosting system
- a publishing mechanism

Vercel is NOT:
- the conceptual center of the ecosystem
- the source of truth
- the primary working environment

The local repository remains:
> the true home of the ecosystem.

---

# Deployment Architecture

The ecosystem initially uses:

> One monorepository serving many domains.

This allows:
- shared infrastructure
- shared design DNA
- unified deployment
- easier experimentation
- easier maintenance

while preserving:
- conceptual independence
- future extraction capability

---

# Initial Strategy

One 11ty build generates all sites.

Example:

```text
_site/
├── mathai/
├── walkright/
├── samm/
├── fennfarm/
├── eugeria/
└── fenn/
```

Each domain maps to a subpath.

---

# Domain Mapping

Recommended mapping:

| Domain | Internal Path |
|---|---|
| mathai.fenn.net | /mathai/ |
| walkright.in | /walkright/ |
| samm.in | /samm/ |
| fennfarm.in | /fennfarm/ |
| eugeria.in | /eugeria/ |
| fenn.net | /fenn/ |

---

# Why This Strategy

This architecture provides:
- simplicity
- coherence
- lower maintenance burden
- faster experimentation

while allowing future migration into:
- independent repositories
- independent deployments
- independent hosting systems

without major redesign.

---

# Future Separability

Every ecosystem site should remain:
- conceptually independent
- structurally portable
- extraction-ready

This means:
- clean folder boundaries
- minimal hardcoded dependencies
- reusable layouts
- modular themes

Future extraction should require:
- minimal rewriting
- minimal redesign
- minimal disruption

---

# Recommended Repository Structure

```text
src/
├── mathai/
├── walkright/
├── samm/
├── fennfarm/
├── eugeria/
├── fenn/
├── layouts/
├── includes/
├── assets/
└── _data/
```

---

# 11ty Build Philosophy

11ty should remain:
- static-first
- minimal
- transparent
- human-readable

Avoid:
- unnecessary complexity
- excessive framework layering
- overengineered build systems

The ecosystem prioritizes:
- durability
- readability
- portability
- conceptual clarity

---

# Recommended package.json Scripts

```json
{
  "scripts": {
    "start": "eleventy --serve",
    "build": "eleventy"
  }
}
```

---

# Recommended .eleventy.js

```js
module.exports = function(eleventyConfig) {
  return {
    dir: {
      input: "src",
      output: "_site"
    }
  };
};
```

---

# Vercel Configuration

Recommended root file:

```text
vercel.json
```

Example:

```json
{
  "rewrites": [
    {
      "source": "/",
      "destination": "/mathai/"
    }
  ]
}
```

Additional rewrites may later map domains cleanly.

---

# GitHub → Vercel Flow

Publishing pipeline:

```text
Local Editing
↓
11ty Rendering
↓
Git Commit
↓
GitHub Push
↓
Vercel Auto Deploy
```

This preserves:
- local ownership
- version control
- transparent publishing
- reversible deployment

---

# .vercelignore Philosophy

`.vercelignore` controls:
- deployment exclusion

It does NOT:
- hide content from GitHub
- provide privacy
- secure internal notes

Therefore:
- use `.vercelignore` for deployment control only
- use separate private repositories for actual private material

---

# Recommended .vercelignore

```text
drafts/
notes/
current-status/
*.psd
*.ai
.DS_Store
```

Possible uses:
- experiments
- local-only notes
- temporary drafts
- design source files

---

# _site Philosophy

The `_site/` folder is:
- generated output
- disposable
- rebuildable

It should NEVER become:
- conceptual territory
- long-term storage
- source material

Safe to delete anytime:

```bash
rm -rf _site
```

11ty regenerates it automatically.

---

# Git Philosophy

Git should function as:
- conceptual memory
- ecosystem timeline
- rollback system
- publishing history

Commit messages should remain:
- meaningful
- human-readable
- conceptually clear

Avoid:
- chaotic commits
- unclear history
- unnecessary noise

---

# Deployment Ethics

The deployment system should privilege:
- stability
- readability
- maintainability
- human control

Avoid:
- platform lock-in
- opaque infrastructure
- deployment dependency traps

The ecosystem should remain:
- portable
- self-understandable
- resilient

---

# Future Possibilities

Possible future directions:
- independent deployments
- semantic search
- local AI retrieval
- contributor workflows
- static APIs
- partial builds
- deployment previews

without requiring architectural collapse.

---

# Closing Principle

The deployment architecture should support:

> a long-lived, human-centered ecosystem of reflective environments that remains portable, understandable, and resilient over time.
