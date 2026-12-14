# AI Usage and Development Notes

## Content-generation prompt

The following prompt was used to generate the marketing content:

 Write original, professional website copy for a digital services company called Prodesk IT. The company provides web design and development, technical SEO, and digital marketing. Create concise copy for a hero section, an About section, three service cards, and a Contact section. Use a confident but human tone, avoid exaggerated claims, avoid generic buzzwords, and focus on clarity, trust, measurable business value, and accessibility. The hero headline must begin with “We Build Digital Experiences”.

## Content refinement prompt

 Rewrite this website copy so it sounds polished, natural, and suitable for a professional technology and marketing agency. Keep the meaning accurate, remove repetition, avoid overly casual phrases, and use short sentences that are easy to scan on a landing page. Do not copy wording from a brief or reference document.

## Technical review prompt

Review this static landing page for semantic HTML, keyboard accessibility, responsive layout behavior, image performance, and unnecessary DOM complexity. Suggest practical improvements that can be implemented with Tailwind CSS while preserving the existing content and visual hierarchy.

## Technical review prompt

Review this static landing page for semantic HTML, keyboard accessibility, responsive layout behavior, image performance, and unnecessary DOM complexity. Suggest practical improvements that can be implemented with Tailwind CSS while preserving the existing content and visual hierarchy.

## Errors encountered and solved with AI assistance

### 1. Glassmorphism was not visible

**Problem:** The sticky navbar looked opaque even though a blur utility had been added.

**AI prompt used:**

> The sticky navbar backdrop blur is not visibly working. Review this Tailwind markup and explain why the glassmorphism effect is hidden. Provide the smallest accessible fix using a translucent background, backdrop blur, and dark-mode support.

### 2. JavaScript controls were not working

**Problem:** The mobile menu, dark-mode toggle, and contact form did not respond when clicked or submitted.

**AI prompt used:**

> Debug this static HTML page where the mobile menu, theme toggle, and contact form are not working. Check for missing script files, incorrect element IDs, script timing issues, and JavaScript errors. Suggest a small accessible implementation and explain how to test it in the browser Console.

### 3. Images were not loading

**Problem:** Several page images appeared as broken links in the browser.

**AI prompt used:**

> Inspect the project structure and HTML image paths. Identify why the images are not loading, then provide the correct relative paths and recommend image attributes that improve accessibility and reduce layout shift.
