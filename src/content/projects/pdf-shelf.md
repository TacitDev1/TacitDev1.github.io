---
order: 6
title: PDF Shelf
tagline: 'A small Windows app that keeps my own PDFs in one place, sorted on shelves, with the first page as the cover.'
summary: 'A local PDF library for Windows: drop PDFs in, sort them onto shelves, open one and read.'
when: '2026'
role: Designed and built it with Claude Code
stack: [Python, PyMuPDF, HTML, CSS, JavaScript]
metrics:
  - { value: '3', label: 'screens: shelf, reader, discover' }
  - { value: '0', label: 'files leave the laptop' }
  - { value: '1', label: 'Python file, no framework' }
flowTitle: From file to shelf
flow:
  - { step: Drop a PDF, note: 'It is copied into the library. The original stays where it was' }
  - { step: Cover, note: 'The first page is drawn once and kept as the cover' }
  - { step: Sort, note: 'Drag it onto a shelf. A shelf is a normal Windows folder' }
  - { step: Read, note: 'Click the cover to read it, Esc to go back' }
cover: /media/pdf-shelf/shelf.webp
coverAlt: 'The library: shelves on the left and a grid of PDF covers'
shots:
  - { src: /media/pdf-shelf/discover.webp, alt: 'Discover: every PDF found on the laptop that is not in the library yet' }
  - { src: /media/pdf-shelf/discover-menu.webp, alt: 'The menu of a found PDF: open it, or copy or move it onto a shelf' }
  - { src: /media/pdf-shelf/reader.webp, alt: 'Reading a PDF, with Back to shelf in the top bar' }
  - { src: /media/pdf-shelf/menu.webp, alt: 'The menu of one PDF: open, rename, move to another shelf, delete to the Recycle Bin' }
  - { src: /media/pdf-shelf/search.webp, alt: 'Searching all PDFs by name' }
---

## What it does

- One place for PDFs that used to sit in many folders.
- Shelves to sort them, search by name, and a list of what I opened last.
- Discover finds every PDF on the laptop. Open one, or copy or move it onto a shelf.
- Rename, move and delete from the app. Delete goes to the Recycle Bin.
- Works without the internet. Nothing is uploaded anywhere.

## How it was built

- One small Python server and a plain HTML page. No framework, no build step.
- The library is a real folder, so it still works in File Explorer without the app.
- Local only: the server listens on this laptop and only its own page can call it.

<p class="small">Screenshots show a made-up library and made-up files.</p>
