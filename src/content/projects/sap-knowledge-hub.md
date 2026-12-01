---
order: 3
notice: No customer data is saved in this SAP Knowledge Hub. Nothing is stored, and everything is always expunged.
title: SAP knowledge hub
tagline: 'An offline SAP notebook: reference notes, code snippets, tickets and a linked wiki in one page.'
summary: 'An offline SAP notebook with reference notes, snippets, a linked wiki and search.'
when: '2026'
role: Designed and built it with Claude Code for my own daily use
stack: [HTML, CSS, JavaScript, Markdown]
metrics:
  - { value: '11', label: 'views in one page' }
  - { value: '0', label: 'dependencies and network requests' }
  - { value: '100+', label: 'wiki pages in my own copy' }
flowTitle: How content gets in
flow:
  - { step: Work happens, note: 'A ticket is solved, a function module is looked up, a note is taken' }
  - { step: Claude writes it up, note: 'As Markdown wiki pages and plain data files' }
  - { step: Build step, note: 'One script turns the wiki folder into a single data file' }
  - { step: The page reads it, note: 'Search, cross-links and the graph are built in the browser' }
template: true
cover: /media/sap-knowledge-hub/dashboard.webp
coverAlt: The dashboard of the template, with counts, workspaces and recent activity
shots:
  - { src: /media/sap-knowledge-hub/wiki-graph.webp, alt: 'The wiki shown as a graph of linked pages' }
  - { src: /media/sap-knowledge-hub/wiki-page.webp, alt: 'A wiki page with links to related pages' }
  - { src: /media/sap-knowledge-hub/search.webp, alt: 'Search across references, snippets, tickets and wiki pages' }
repo: sap-knowledge-hub
demoPath: /sap-knowledge-hub/
---

## What it does

- Reference for function modules, BAPIs and transactions, plus code snippets.
- A wiki with a link graph, and search across everything.
- Tickets and a timesheet in the same place.

## How it was built

- One HTML page that opens straight from a folder. No server, nothing to install.
- Stores nothing and makes no outside requests.
