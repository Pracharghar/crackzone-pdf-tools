# CrackZone PDF Tools - Starter Build

## Included
- One home page listing all six tools
- Six separate tool pages
- Shared responsive CSS and JavaScript
- Blogger iframe snippets for the home page and each tool page

## Important limitations
- PDF to Word extracts selectable text and creates a basic DOCX; it does not preserve complex layout and does not OCR scanned pages.
- Word to PDF converts DOCX content through Mammoth HTML and html2pdf; complex formatting may differ.
- PDF to Image exports pages into a ZIP.
- Image to PDF combines JPG/PNG images.
- PDF Compressor rasterizes pages to JPEG and rebuilds a PDF. Text selection, links, accessibility and vector details may be lost.
- PDF Organizer removes/reorders pages.
- The included starter build performs processing in the browser. Server processing is not configured. The UI intentionally does not claim that uploads are sent to a server.

## Deploy
1. Upload the complete contents of this folder to a new GitHub repository.
2. Connect that repository to Cloudflare Pages (or use GitHub Pages).
3. Deploy the project with no build command; output directory is the repository root.
4. Copy the deployed site URL.
5. In Blogger, create a Page for each route listed below. Switch the editor to HTML view and paste the matching snippet from `blogger-snippets/`.
6. Replace `https://YOUR-DEPLOYED-SITE-URL` with your real deployment URL.
7. Set the iframe height to suit your Blogger theme; test on mobile and desktop.

## Blogger page routes
- /p/pdf-tools.html -> index.html
- /p/pdf-to-word.html -> tools/pdf-to-word.html
- /p/word-to-pdf.html -> tools/word-to-pdf.html
- /p/pdf-to-image.html -> tools/pdf-to-image.html
- /p/image-to-pdf.html -> tools/image-to-pdf.html
- /p/pdf-compressor.html -> tools/pdf-compressor.html
- /p/pdf-organizer.html -> tools/pdf-organizer.html

## Before public launch
Test with normal, large, malformed, password-protected and scanned files. Add a real backend only after choosing a server that can safely handle DOCX/PDF conversion and temporary file deletion. Do not claim that all files are deleted from a backend until that backend is implemented and verified.
