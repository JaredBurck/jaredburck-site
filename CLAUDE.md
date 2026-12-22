# Jared Burck's Personal Site - AI Guidelines

Context: This is the source code for Jared Burck's personal portfolio and blog. Jared is a Managing Architect at Red Hat with a focus on OpenShift, AI, Automation, and Open Source. The site should reflect professional architectural standards and clean, modern web practices.

## 🛠 Tech Stack & Environment
- **Primary Framework:** Hugo, CareerCanvas Theme (by Felipe Cordero)
- **Hosting:** Cloudflare Pages
- **Environment:** macOS (Homebrew), Hugo Extended (`0.172.4`), Node.js (`26`) / npm (for Tailwind/PostCSS)
- **Deployment:** Automatic via Cloudflare Pages; GitHub Actions runs build verification on push/PR

## 📜 Coding Standards
- **General:** Prefer semantic HTML5 and accessible (A11Y) components
- **Styling:** Follow the existing theme's CSS/SCSS patterns. If using Tailwind, avoid over-nesting classes
- **Content:** Blog posts are in Markdown (`content/en/blog/`). Front-matter should use YAML (`---`)
- **Naming:** Use kebab-case for filenames and image assets
- **Tone:** Professional, technical, and architecturally focused (consistent with a Red Hat Managing Architect profile)

## 🚀 Key Commands
- **Development:** `npm run dev` (loads `.env` if present) or `hugo server -D`
- **Build:** `npm run build` (`hugo --gc --minify`)
- **New Content:** `hugo new content/en/blog/my-new-post.md`
- **Secrets:** Set `HUGO_PARAMS_PEXELSAPIKEY` and `HUGO_PARAMS_WEB3FORMSKEY` in `.env` (local) or Cloudflare Pages environment variables — never commit keys to `config.toml`

## 🏗 Architecture Decisions
- **Structure:** - `/content`: All Markdown and media assets.
  - `/layouts` or `/src/components`: Custom overrides and UI components.
  - `/static` or `/public`: Global assets like favicons or PDFs.
- **Data-Driven:** Prefer using data files (`data/` or `src/data/`) for resume items (skills, experience) rather than hardcoding in HTML.
- **Architecture over Hacks:** When adding features, prioritize sustainable, theme-compliant methods over quick CSS hacks.

## ✅ Verification Checklist
- Before finished: 
  - Run the local build command to ensure no breakage.
  - Check that Markdown front-matter follows the project's required schema (e.g., date, categories, author).
  - IMPORTANT: If adding images, ensure they are optimized for web performance.
