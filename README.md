# Tanusnigdha Biswas — Portfolio

A responsive, dark-theme portfolio website for a working professional transitioning into data science and analytics, with a separate learning-focus section for GenAI and Agentic AI.

## Files

- `index.html` — the complete website. This is the main file to edit.
- `profile-photo.webp` — the exact portfolio photograph supplied by Tanusnigdha. Keep it in the same folder as `index.html`.
- `GITHUB_PAGES_GUIDE.md` — step-by-step instructions to publish the site using GitHub Pages.

## Preview on your computer

1. Download and extract the ZIP file.
2. Open the `tanusnigdha_portfolio_final` folder.
3. Double-click `index.html` to open the site in your browser.
4. When you edit and save `index.html`, refresh the browser to see your changes.

The site is plain HTML, CSS and JavaScript. It does not need Node.js, a build command or a framework. Google Fonts are loaded when the browser is online; fallback fonts are included.

## Design theme

The website uses a dark navy/charcoal background with muted aqua-teal accents. To change the palette, open `index.html` and search for `DARK THEME`; edit the CSS variables in that block (`--bg`, `--paper`, `--text`, `--muted`, `--line`, and `--accent`).

## Where to update your details

Open `index.html` in Visual Studio Code, Notepad++ or another text editor. Search for `EDIT CONTENT` to jump between sections.

| Section | What to update |
|---|---|
| `HERO` | Your headline, professional positioning and short introduction |
| `ABOUT` | Your career-transition story and professional summary |
| `PROFESSIONAL STRENGTHS` | Transferable skills such as analysis, reporting, leadership and communication |
| `SKILLS` | Demonstrated Python, SQL, statistics, ML and BI skills; update the separate GenAI / Agentic AI learning-focus area only as you gain hands-on experience |
| `PROJECTS` | Add a project by duplicating an existing `<article class="project">` card; include the problem, method, validation, outcome and tools |
| `EXPERIENCE` | Add new roles at the top of the timeline; update dates, responsibilities and evidence-backed results |
| `ACTIVITIES` | Add co-curricular activities, music society leadership, XADAM, dance/music training, sports, awards and workshops |
| `EDUCATION` | Update degrees, grades, certificates and credential verification links |
| `CONTACT` | Change email/phone or add LinkedIn and GitHub links |

### Replace your profile photo

Save the new image in this folder using the exact filename `profile-photo.webp`, replacing the existing file. Keep the image beside `index.html`. The current photo is the portfolio image you most recently supplied and confirmed.

### Add LinkedIn and GitHub links

In `index.html`, search for `Add your LinkedIn and GitHub anchor links here`. Immediately below that comment, inside the `contact-links` div, add links like these and replace the example URLs with your actual profile URLs:

```html
<a href="https://www.linkedin.com/in/YOUR-PROFILE/" target="_blank" rel="noopener">LinkedIn ↗</a>
<a href="https://github.com/YOUR-USERNAME" target="_blank" rel="noopener">GitHub ↗</a>
```

Do not publish the example URLs unchanged.

## Profile content currently included

- Career positioning: working professional transitioning into data science and analytics.
- Experience: CodeAlpha; Contour Education; Allen Career Institute; Raman Research Institute; CB Classes; independent learning analysis.
- Projects: Ad Platform ROAS Analysis; Customer Segmentation using RFM; Hospital Appointment No-Show Reporting Pack; Item Response Theory latent-variable modeling; Hidden Markov Model sequential prediction.
- Education: M.Sc. Physics, St. Xavier's College (CU); B.Sc. Physics, University of Calcutta.
- Certifications: Google Data Analytics Professional Certificate; IBM Data Analyst Professional Certificate.
- Activities: Head, Music Society; XADAM membership; Bharatanatyam; Rabindra Sangeet; IMMO Olympiad bronze medal; swimming certificate; badminton and fitness; Google Machine Learning workshop.
- Languages: English, Bengali, Hindi and beginner French.

## Before making the site public

- Replace or add your real LinkedIn and GitHub profile URLs.
- Add the repository and Tableau Public links for each project where available.
- Add certificate verification URLs if you want recruiters to verify them.
- Confirm that your phone number and email address are appropriate to display publicly.
- Review dates, metrics and project results so every statement is accurate and interview-ready.
- Add a downloadable CV only after you have a final PDF you are happy to make public.


## Skills positioning

The Skills section separates resume-backed capabilities from GenAI and Agentic AI learning areas. The established skills are grounded in the supplied resume and project descriptions. GenAI / Agentic AI topics are explicitly labelled as a learning focus, not as completed professional or production experience. As you complete hands-on projects, update the learning-focus cards with tools actually used, repository links, evaluation methods and concrete results.

Suggested portfolio evidence to add next: (1) a small RAG application with a documented retrieval/evaluation approach, and (2) a tool-using agent workflow with clear limits, human approval where appropriate, and tests for reliability. Only change the status from “Learning focus” when you can explain and demonstrate the implementation.


## Hero portrait
The Professional Snapshot information card has been removed. The introduction now uses a simple standalone portrait beside the headline and introduction. Replace `profile-photo.webp` with a new image using the same filename to update the picture.
