# Dossani Paradise — Internal Tools

I'm the IT lead for **Dossani Paradise**, a Dallas-based operator of about **80 locations**: quick-service restaurants, convenience stores and car washes.

Since February 2026 I've built the company's internal software. The result is **40+ web apps** that store managers, area coaches, technicians, AP and HR use every day. Each one replaces a spreadsheet, a group text or a paper form.

## Flagship apps

| App | What it does |
|---|---|
| **[FixMi](https://github.com/DossaniParadise/DPM-FixMi)** | Maintenance from start to finish: photo tickets, technician and vendor dispatch, parts inventory by store and van, linked invoices, and repair-time analytics |
| **[PayMi](https://github.com/DossaniParadise/DPM-Paymi)** | AP invoice routing with approval chains set per store and dollar thresholds |
| **[FindMi](https://github.com/DossaniParadise/DPM-FindMi)** | The single source of truth for stores, managers, area coaches and hours, with an API the other apps read from |
| **[Team Hub](https://github.com/DossaniParadise/DossaniPortal)** | A role-aware launcher, so each person sees the apps and links meant for their job |

## The rest of the suite

**Finance & AP:** MatchMi (ACH invoice verification) · StateMi (statement visualizer) · Petro-Link Invoice Parser · LeaseMi

**Facilities & maintenance:** AC, pump and general filter-change trackers · Camera job tracker · AWT job board · Drive-thru headset exchange · HelpMi (tech contacts)

**Field operations:** Roadtrip store-visit planner · Store visit checklist · Acquisition tracker · DeliMi (C-store deli menu pricing) · MapMaker · Daily checklists

**People & HR:** HR portal · Interview scheduler · TrainMi (certification tracker) · ClotheMi (uniform sizes) · SignMi (email signatures) · Surveys · Counseling, termination, resignation and incident forms

**Community:** Maji donation tracker · PartyMi (guest list and seating)

## How I build

- **Start from the workflow, not the tech.** I sit with the people doing the job, find the step that wastes the most time, and build around that.
- **Ship small and iterate daily.** FixMi alone has 400+ releases, most of them driven by feedback from the field.
- **Keep it cheap.** The apps are static web apps on GitHub Pages and Vercel, with Firebase for data. There are no per-seat licenses.
- **Keep a human in the loop.** Automation drafts, routes and reminds. People approve.
