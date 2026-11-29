# Silent Ledgers

A network-first dashboard that shows money laundering as a graph, so analysts at small banks and fintechs can spot patterns without enterprise AML tooling.

**Live:** https://silent-ledgers.vercel.app/ · **Case study:** https://darshni-portfolio.pages.dev/ · 🏆 Top 10 finalist, Hackbattle, VIT Gravitas (Sept 2026)

## The problem
A $9,450 transfer looks normal on its own. Laundering only shows up as a shape across accounts, and transaction lists can't show shapes.
- **Structuring:** many accounts funnelling into one
- **Layering:** a chain that loses a little value at each hop
- **Round-tripping:** money returning to its origin

## What it does
- Three pattern families with inline ML explanations
- A pattern navigator that drives the graph: one click reaches the hub, chain or loop
- Category tabs with counts, so dozens of detections stay readable
- Only edges of $15,000 or more are drawn thick and labelled
- A 30-day timeline for a single account, and an account table
- Landing page, CSV upload and a Regenerate action

## How I approached it
I started from the analyst's questions: is there a problem, what kind, which accounts? I wrote five user jobs and derived the layout from them.

## My role
Frontend developer in a team of 2: UX structure, UI design, the React build, the graph visualization and the API integration. My teammate built the backend (Python, FastAPI, NetworkX). Built in 24 hours.

## Tech
React, Vite, Tailwind, React Flow, dagre, Recharts, axios, Figma, Vercel

## Run locally
```bash
git clone https://github.com/Darshni06/silent-ledgers
cd silent-ledgers
npm install
npm run dev
```

## Limitations
Targets a 1280px desktop demo and is not designed for mobile. Not tested with real compliance analysts.
