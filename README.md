# LICA Design Skills

This repository contains a collection of structured design skills for AI agents, covering common graphic design document types. Skills are derived from the [LICA dataset](https://github.com/purvanshi/lica-dataset) and are designed to be used as system prompts or context blocks for AI models.

Each skill defines layout principles, typography rules, color guidelines, component placement patterns, and critique checklists — grounded in real-world design data.

## Design Comparison (With vs Without Skill Files)

Side-by-side comparison of Figma designs generated **without** any skill file versus **with** a LICA design skill loaded.

| Category | Without Skill | With LICA Skill |
|:---|:---:|:---:|
| Flyer | <a href="https://www.figma.com/design/iOLVHynwncsmVRFZHZ8DDw/%F0%9F%8E%89-Event-Flyer-%E2%80%94-No-Skill?node-id=0-1&p=f&t=NYoRxCHtjGz3XLCr-0"><img src="assets/comparison/flyer-no-skill.png" alt="Flyer — Without Skill" width="180"/></a> | <a href="https://www.figma.com/design/4Bn1q0O16fAbxo9mbZHNkP/%F0%9F%8E%89-Event-Flyer-%E2%80%94-LICA-Design-Skill?node-id=0-1&p=f&t=o0FQYXnuA1RTV4la-0"><img src="assets/comparison/flyer-with-skill.png" alt="Flyer — With LICA Skill" width="180"/></a> |
| Brochure (front) | <img src="without_skills/Brochure — Front Side (Outside).png" alt="Brochure Front — Without Skill" width="180"/> | <img src="with_skills/Brochure — Front Side (Inside Spread).png" alt="Brochure Front — With LICA Skill" width="180"/> |
| Brochure (back) | <img src="without_skills/Brochure — Back Side (Inside).png" alt="Brochure Back — Without Skill" width="180"/> | <img src="with_skills/Brochure — Back Side (Outer).png" alt="Brochure Back — With LICA Skill" width="180"/> |
| Business Card (front) | <img src="without_skills/Business Card — Front.png" alt="Business Card Front — Without Skill" width="180"/> | <img src="with_skills/Business Card — Front.png" alt="Business Card Front — With LICA Skill" width="180"/> |
| Business Card (back) | <img src="without_skills/Business Card — Back.png" alt="Business Card Back — Without Skill" width="180"/> | <img src="with_skills/Business Card — Back.png" alt="Business Card Back — With LICA Skill" width="180"/> |
| Resume | <img src="without_skills/Resume — Jordan Mitchell.png" alt="Resume — Without Skill" width="180"/> | <img src="with_skills/Jordan Mitchell — Senior Product Designer Resume.png" alt="Resume — With LICA Skill" width="180"/> |
| Logo (primary) | <img src="without_skills/Nimbü — Primary Logo.png" alt="Logo — Without Skill" width="180"/> | <img src="with_skills/Nimbü Logo — Primary Lockup.png" alt="Logo Primary — With LICA Skill" width="180"/> |
| Logo (icon) | <img src="without_skills/Nimbü — Icon Only.png" alt="Icon — Without Skill" width="180"/> | <img src="with_skills/Nimbü Logo — Icon Only.png" alt="Logo Icon — With LICA Skill" width="180"/> |
| Logo (inverted) | | <img src="with_skills/Nimbü Logo — Inverted (Dark).png" alt="Logo Inverted — With LICA Skill" width="180"/> |
| Logo (monochrome) | | <img src="with_skills/Nimbü Logo — Monochrome.png" alt="Logo Monochrome — With LICA Skill" width="180"/> |
| Logo (icon inverted) | | <img src="with_skills/Nimbü Icon — Inverted.png" alt="Icon Inverted — With LICA Skill" width="180"/> |
| Logo (icon mono) | | <img src="with_skills/Nimbü Icon — Monochrome.png" alt="Icon Monochrome — With LICA Skill" width="180"/> |
| Logo (clearspace) | | <img src="with_skills/Nimbü Logo — Clearspace Guide.png" alt="Logo Clearspace Guide — With LICA Skill" width="180"/> |
| Logo (color palette) | | <img src="with_skills/Nimbü — Color Palette.png" alt="Color Palette — With LICA Skill" width="180"/> |
| Infographic | <img src="without_skills/The Life of a Plastic Bottle — Infographic.png" alt="Infographic — Without Skill" width="180"/> | <img src="with_skills/The Life of a Plastic Bottle — Infographic.png" alt="Infographic — With LICA Skill" width="180"/> |
| Planner | <img src="without_skills/Weekly Planner - A4.png" alt="Planner — Without Skill" width="180"/> | <img src="with_skills/Weekly Planner — Muse & Method.png" alt="Planner — With LICA Skill" width="180"/> |

Image files are located in [`with_skills/`](with_skills/) and [`without_skills/`](without_skills/). The flyer comparison images are at [`assets/comparison/`](assets/comparison).

## Start Here (Recommended)

If you are using this with Claude in Figma, start with: **[Using with Claude + Figma MCP Plugin](#using-with-claude--figma-mcp-plugin)**.

This is the primary workflow for applying these skills end-to-end.

## Dataset

All skills are derived from the **LICA dataset**:
👉 [github.com/purvanshi/lica-dataset](https://github.com/purvanshi/lica-dataset)

LICA (Layout Intent and Composition Annotations) is a dataset of annotated graphic design layouts spanning multiple document types. The annotations capture user intent, element placement, typographic hierarchy, color usage, and compositional structure — providing the empirical foundation for the skills in this repo.

## Skills

The skills are located in the [skills/](skills/) folder:

LICA category coverage (from `metadata.csv`) is included below.

| Category | Skill File | Description |
|---|---|---|
| Art & Design | [design-art-design.md](skills/design-art-design.md) | |
| Brochure | [design-brochure.md](skills/design-brochure.md) | |
| Business Cards | [design-business-card.md](skills/design-business-card.md) | |
| Business Documents | [design-business-documents.md](skills/design-business-documents.md) | |
| Cards & Invitations | [design-card-invitation.md](skills/design-card-invitation.md) | |
| Education | [design-education.md](skills/design-education.md) | |
| Flyers | [design-flyer.md](skills/design-flyer.md) | |
| Generic | [design-generic.md](skills/design-generic.md) | Cross-category universal design framework adaptable to any LICA category |
| Infographics | [design-infographics.md](skills/design-infographics.md) | |
| Instagram Posts | [design-instagram-posts.md](skills/design-instagram-posts.md) | |
| Logo | [design-logo.md](skills/design-logo.md) | |
| Menu | [design-menu.md](skills/design-menu.md) | |
| Newsletter | [design-newsletter.md](skills/design-newsletter.md) | |
| Planner & Calendar | [design-planner-calendar.md](skills/design-planner-calendar.md) | |
| Posters | [design-poster.md](skills/design-poster.md) | |
| Presentations | [design-presentation.md](skills/design-presentation.md) | |
| Print Products | [design-print-products.md](skills/design-print-products.md) | |
| Report & Proposal | [design-report.md](skills/design-report.md) | Structured layouts for reports, proposals, and data narratives |
| Resume | [design-resume.md](skills/design-resume.md) | |
| Social Media | [design-social-media.md](skills/design-social-media.md) | |
| Video | [design-video.md](skills/design-video.md) | Motion graphic and video overlay layout guidelines |

## Usage

Each skill file is designed to be injected as a system prompt or context block for an AI model. When a user asks the model to design, critique, or improve a specific document type, the corresponding skill provides structured, data-backed guidance.

## Using with Claude + Figma MCP Plugin

You can use this repo as a prompt library for Claude when connected to Figma via MCP.

### 1) Connect Claude to Figma MCP
- Install and enable your Figma MCP plugin/server in your Claude environment.
- Confirm Claude can read the current file/frame, inspect layers, and create/edit nodes.

### 2) Choose a skill file
- Pick one category-specific skill from [skills/](skills/) (for example, [skills/design-presentation.md](skills/design-presentation.md)).
- For mixed or unknown tasks, use [skills/design-generic.md](skills/design-generic.md).

### 3) Paste skill context into Claude
- Add the selected skill content as system context/instructions.
- Then provide task-specific input: goal, audience, dimensions, brand colors, required copy, and CTA.

### 4) Prompt Claude to execute in Figma
Recommended prompt pattern:

1. Analyze the selected skill.
2. Inspect the target Figma frame/page.
3. Propose layout plan (hierarchy, grid, typography, color).
4. Apply updates directly in Figma.
5. Run a critique pass against the checklist in the skill.

### 5) Iterate with structured feedback
- Ask for alternatives (e.g., “version A: conservative, version B: bold”).
- Request explicit diffs: what changed in spacing, type scale, and component placement.
- Keep the same skill loaded to maintain consistency across iterations.

### Practical Tips
- Use one skill file per task when possible to avoid conflicting instructions.
- If your design spans multiple categories, load [skills/design-generic.md](skills/design-generic.md) first, then append one specialized skill.
- Preserve reusable design tokens (color, type scale, spacing) across frames for consistent output.
