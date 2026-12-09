# Salman Lab Paper Radar

A reading list that updates itself every morning for Prof. Mootaz Salman's lab (University of Oxford). The lab works on cerebral small vessel disease, the blood-brain barrier and drugs tested for Alzheimer's and other neurodegenerative diseases.

**Live site:** https://melindaszegedi.github.io/Salman-lab-paper-radar/

## How it works
- A scheduled **GitHub Actions** workflow searches **PubMed**, **bioRxiv** and **medRxiv**, plus trial and drug news
- Each paper is scored against weighted topic keywords (small vessel disease and CAA, BBB biology and in vitro models, brain delivery and TfR shuttles, AD drugs, glymphatics and AQP4), and Q1 journals are flagged
- New papers are added to a permanent archive and the site is republished on **GitHub Pages**
- The site has Day, Week and Month views, a calendar strip of papers per day, topic filters, journal club and trial tabs, and save, cite and mark-as-read buttons
- Sign-in and personal preferences use **Supabase**, and an optional email digest goes out to the lab

All settings, including search terms, topic weights and the Q1 journal list, are in `salman-paper-radar/config.yaml`. Code is in `salman-paper-radar/scripts/`, and the site is in `salman-paper-radar/site/`.

Built by Melinda Szegedi with help from Claude.
