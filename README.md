# Aashni's Portfolio

A small, self-contained portfolio you can open and edit in VS Code.

## Run it
1. Extract this folder.
2. Open the `aashni-portfolio` folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension.

## Add your photos
Put your JPG images in the `images/` folder and keep the filenames below. The page looks for these exact names:

- `images/about.jpg`
- `images/about-2.jpg`
- `images/about-3.jpg`
- `images/g-1.jpg`
- `images/g-2.jpg`
- `images/g-3.jpg`
- `images/g-4.jpg`
- `images/g-5.jpg`
- `images/g-6.jpg`
- `images/hero.jpg`
- `images/hero-2.jpg`
- `images/m-gh.jpg`
- `images/m-gym.jpg`
- `images/m-nlp.jpg`
- `images/p-digigig.jpg`
- `images/p-ecodrive.jpg`
- `images/p-prahar.jpg`
- `images/p-research.jpg`
- `images/p-samarth.jpg`
- `images/p-universe.jpg`
- `images/x-college.jpg`
- `images/x-debate.jpg`
- `images/x-hack.jpg`
- `images/x-publicis.jpg`
- `images/x-school.jpg`
- `images/x-tarranum.jpg`

Replace the placeholder files with actual JPG images (do not leave the empty files).

## Add your links and contact details
Open `index.html` and find `const CONFIG` near the bottom of the file. Update your email, phone, LinkedIn, and GitHub URLs. Add your resume as `resume.pdf` in this folder.

Each featured project has `code` and `live` fields in the `P` array. Paste the relevant URLs there. If a field is blank, that link is not displayed.

## Edit project content
Every project now has two separate parts: **the problem** (the problem statement) and **what I built** (the project description). Edit the `problem` and `d` values in the `P` and `M` arrays in `index.html`. Keep text inside quotation marks.

The problem statements are concise portfolio drafts based on the project descriptions currently in the site. Please verify and refine them to match the exact scope and implementation of each project before publishing.

## Contact form
The contact form currently falls back to opening the visitor's default mail app. To receive submissions directly, create a Formspree form and paste its endpoint into `CONFIG.endpoint`.

## Before publishing
- Replace all photo placeholders.
- Update LinkedIn and GitHub placeholder URLs.
- Add `resume.pdf`.
- Add project repository and live-demo links.
- Check your phone number and email.
- Test the site on mobile and desktop.
