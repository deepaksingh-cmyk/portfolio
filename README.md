# 📊 Business Analyst Portfolio — Notion Template

> A comprehensive, production-ready portfolio template for Business Analysts — covering projects, deliverables, skills, certifications, experience, and interview prep. Built as a single HTML file that can be embedded directly into Notion or hosted as a standalone site.

---

## 🖼️ Preview

```
┌─────────────────────────────────────────────────────────┐
│  SIDEBAR                  MAIN CONTENT                  │
│  ─────────                ────────────                  │
│  🏠 Home & About          📊 BA Portfolio               │
│  📁 Project Portfolio     ├── Quick Stats (4 metrics)   │
│    🔍 Case Studies        ├── About Me (properties)     │
│    📄 BRD Samples         ├── Project Cards (grid)      │
│  📋 Deliverables Vault    ├── Deliverables Vault        │
│    🔄 Process Flows       ├── Skills Matrix (bars)      │
│    🗒️ User Stories        ├── Experience (timeline)     │
│    🖼️ Wireframes & IA     ├── Certifications            │
│    📊 Gap Analysis        ├── Learning Journal (kanban) │
│  ⚡ Skills Matrix         ├── Interview Prep Bank       │
│  🏆 Certifications        └── Contact & Links           │
│  📚 Learning Journal                                    │
│  💼 Experience                                          │
│  🎤 Interview Prep                                      │
│  📬 Contact & Links                                     │
└─────────────────────────────────────────────────────────┘
```

---

## 📁 Files in This Package

| File | Description |
|------|-------------|
| `BA_Portfolio_Notion_Template.html` | The complete portfolio — single self-contained HTML file |
| `README.md` | This file — setup guide, customization reference, and section breakdown |

---

## 🚀 Quick Start — 3 Ways to Use

### Option 1 — Embed in Notion (Recommended, 2 minutes)

The fastest way to display this inside Notion with full design fidelity.

1. Go to **[netlify.com/drop](https://app.netlify.com/drop)**
2. Drag and drop `BA_Portfolio_Notion_Template.html` onto the page
3. Copy the generated public URL (e.g. `https://your-name.netlify.app`)
4. Open your Notion page → type `/embed` → paste the URL
5. Set width to **Full** and height to **~2000px**

> ✅ This preserves 100% of the design — sidebar, colors, skill bars, kanban, tables, and animations.

---

### Option 2 — Host on GitHub Pages (Free, permanent URL)

Best if you want a shareable public portfolio link.

```bash
# 1. Create a new GitHub repository
# 2. Upload BA_Portfolio_Notion_Template.html
# 3. Rename it to index.html
# 4. Go to Settings → Pages → Source: main branch → root
# 5. Your portfolio is live at: https://yourusername.github.io/repo-name
```

---

### Option 3 — Open Locally (Instant preview)

```bash
# Just double-click the file, or:
open BA_Portfolio_Notion_Template.html       # macOS
start BA_Portfolio_Notion_Template.html      # Windows
xdg-open BA_Portfolio_Notion_Template.html  # Linux
```

---

## 🗂️ Sections & What to Customize

### 🏠 Home & About
| Field | What to Change |
|-------|----------------|
| Page title | Replace `Business Analyst Portfolio` with your name |
| Quick stats | Update project count, years of experience, certifications |
| About Me properties | Name, current role, location, education, domains, LinkedIn, email |
| Professional tagline | Rewrite the quote block with your own positioning statement |
| Tags | Update location, availability status, certification level |

---

### 📁 Project Portfolio
Each project card contains:
- **Emoji** — choose one that represents the domain
- **Title** — project name
- **Description** — 2-line impact summary (use numbers where possible)
- **Status badge** — `Completed` / `In Progress` / `Planned`
- **Domain tag** — FinTech, Healthcare, BFSI, E-Commerce, etc.

**To add a new project card**, copy this block inside `.card-grid`:

```html
<div class="card">
  <div class="card-emoji">🏢</div>
  <div class="card-title">Your Project Name</div>
  <div class="card-desc">Brief 2-line description with measurable impact.</div>
  <div class="card-footer">
    <span class="status done">Completed</span>
    <span class="tag teal" style="font-size:10px;">Domain</span>
  </div>
</div>
```

---

### 📄 BRD Samples & Deliverables
Update the `<table>` rows under each section:
- **BRD table** — document name, project, version, approval status, page count
- **User Stories table** — story ID, persona, story text, priority, sprint
- **Gap Analysis table** — area, current state, target state, gap description, priority

---

### ⚡ Skills Matrix
Each skill bar is controlled by one line. Change the percentage in `width:XX%`:

```html
<!-- Example: set Requirements Elicitation to 95% -->
<div class="skill-item">
  <div class="skill-name">Requirements Elicitation</div>
  <div class="skill-bar-track">
    <div class="skill-bar-fill" style="width:95%;"></div>
  </div>
  <div class="skill-pct">95%</div>
</div>
```

Bar colors can be changed with: `background:var(--gold)` / `var(--teal)` / `var(--slate)` / `var(--rose)`

---

### 💼 Experience Timeline
Each role follows this structure:

```html
<div class="timeline-item">
  <div class="timeline-dot"></div>
  <div class="timeline-date">MMM YYYY — MMM YYYY</div>
  <div class="timeline-title">Your Job Title</div>
  <div class="timeline-org">🏢 Company Name · City</div>
  <div class="timeline-desc">2-3 lines of key achievements with metrics.</div>
</div>
```

---

### 🏆 Certifications
Each certification entry:

```html
<div class="cert-item">
  <div class="cert-icon">📜</div>
  <div>
    <div class="cert-name">Certification Full Name</div>
    <div class="cert-org">Issuing Body</div>
    <div class="cert-date">Issued Mon YYYY  ·  Credential ID: XXXX</div>
  </div>
</div>
```

---

### 📚 Learning Journal (Kanban)
Three columns — **Currently Learning**, **On the List**, **Completed**.
Add/remove `<div class="kanban-card">` blocks inside each column.

---

### 🎤 Interview Prep Bank
Uses expandable `<details>` / `<summary>` toggle blocks.
- Add new question categories by duplicating a `<details>` block
- Mark questions as done by changing `<div class="check-box">` to `<div class="check-box checked">✓</div>`

---

### 📬 Contact & Links
Update the 4 cards with your actual:
- LinkedIn URL
- Email address
- Resume download link (upload PDF to Google Drive / Dropbox and use share link)
- Personal website or Medium/Hashnode blog URL

---

## 🎨 Color System

The template uses a consistent color language. Use these classes anywhere:

| Class | Color | Use for |
|-------|-------|---------|
| `.tag.gold` | Warm gold | Highlights, achievements, status |
| `.tag.teal` | Deep teal | Tech domains, tools, completed items |
| `.tag.slate` | Navy slate | Methodology, process, neutral info |
| `.tag.rose` | Muted rose | High priority, critical, BFSI domain |

**CSS variables** (edit in `:root` at top of `<style>`):

```css
--gold: #C8922A;        /* Primary accent */
--teal: #1D6E5A;        /* Secondary accent */
--rose: #B84455;        /* Alert / priority */
--slate: #2D4A6E;       /* Information / tech */
--cream: #FAF7F2;       /* Page background */
--ink: #1A1714;         /* Primary text */
```

---

## 📐 Status Badge Reference

```html
<span class="status done">Completed</span>      <!-- Green -->
<span class="status inprog">In Progress</span>  <!-- Amber -->
<span class="status planned">Planned</span>     <!-- Blue -->
<span class="status draft">Draft</span>         <!-- Gray -->
```

---

## 🧱 Section ID Reference (for sidebar links)

| Section | HTML ID |
|---------|---------|
| Home | `#home` |
| Projects | `#projects` |
| Case Studies | `#case-studies` |
| BRD Samples | `#brd-samples` |
| Deliverables | `#deliverables` |
| Process Flows | `#process-flows` |
| User Stories | `#user-stories` |
| Wireframes | `#wireframes` |
| Gap Analysis | `#gap-analysis` |
| Skills | `#skills` |
| Certifications | `#certifications` |
| Learning | `#learning` |
| Experience | `#experience` |
| Interviews | `#interviews` |
| Contact | `#contact` |

To add a new section to the sidebar:
```html
<a class="nav-item" href="#your-section-id">
  <span class="nav-emoji">📌</span> Section Name
</a>
```

---

## 💡 Tips for a Strong BA Portfolio

- **Lead with impact numbers** — "Reduced TAT by 70%" beats "improved process efficiency"
- **Show the artifact, not just the title** — paste sanitized BRD excerpts, real user story tables
- **Domain depth matters** — go deep on 2 domains rather than listing 8 superficially
- **Keep status honest** — In Progress / Planned statuses signal active work and growth mindset
- **Update monthly** — a stale portfolio signals disengagement; Notion makes this frictionless
- **Add a case study per project** — even a 300-word narrative with Before/After metrics is powerful

---

## 🔧 Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure and content |
| CSS3 (custom properties) | Theming, layout, responsive design |
| Google Fonts | Playfair Display (headings) + DM Sans (body) + JetBrains Mono (code/dates) |
| Pure CSS animations | Hover transitions on cards |
| No JavaScript dependencies | Zero build step, works offline |

---

## 📄 License

This template is free for personal and professional use. You may customize, share, and adapt it. Attribution appreciated but not required.

---

## 🙋 Need Help?

If you want additional sections — stakeholder maps, wireframe gallery, feedback tracker, or a dark mode toggle — just ask and the template can be extended.

---

*Built for Business Analysts · Version 2.0 · May 2026*
