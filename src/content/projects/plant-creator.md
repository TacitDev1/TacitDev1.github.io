---
order: 4
title: Plant Creator
tagline: 'A custom SAP Fiori app that sets up a new plant and all its organisational data in one guided wizard.'
summary: 'A custom SAP Fiori app that creates a new plant in S/4HANA through one guided, checked wizard.'
when: '2025 to 2026'
role: Designed and built it
stack: [SAPUI5, ABAP, SAP Gateway OData, S/4HANA, Fiori Launchpad]
flowTitle: The wizard
flow:
  - { step: Basic data }
  - { step: Company code }
  - { step: Sales org }
  - { step: Purchasing org }
  - { step: Storage location }
  - { step: Business partner }
  - { step: Review and create }
cover: /media/plant-creator/list.webp
coverAlt: 'The plant list, with Import, Export and Create New Plant'
shots:
  - { src: /media/plant-creator/wizard-sales.webp, alt: 'Wizard step 3: sales organisation and distribution channel' }
  - { src: /media/plant-creator/wizard-storage.webp, alt: 'Wizard step 5: storage location' }
  - { src: /media/plant-creator/import.webp, alt: 'Importing plants from a CSV file' }
  - { src: /media/plant-creator/export.webp, alt: 'Exporting selected plants to CSV' }
---

## What it does

- Creates a plant and its company code, sales, purchasing and storage settings in one 7-step wizard.
- Checks every field and dependency before anything is created in SAP.
- Imports many plants from a CSV file with the same checks, and exports them back out.

## How it was built

- SAPUI5 front end, ABAP back end, connected by a custom OData service.
- Runs on S/4HANA through the Fiori Launchpad, secured with standard SAP roles.
- A clean-core extension: no changes to SAP standard code.

<p class="small">Screenshots are from a sandbox system with SAP demo data.</p>
