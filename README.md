# Skillstory Resume Analyzer

A resume and ATS match analysis workspace built with React, TypeScript, TanStack Start, Tailwind CSS and n8n.

## Live demo

[Open Resume Analyzer](https://skillstory-resume-review.lovable.app/)

## Features

- Upload a resume and enter a job description.
- View ATS scores, matched and missing skills, and recommendations.
- Explore the dashboard, report and session history.
- Process analysis through an n8n webhook.

## Source files

Download [the complete source archive](skillstory-resume-analyzer-source.zip) and extract it to a folder. The [n8n workflow](resume-analyzer.json) is also available separately.

## Local setup

1. Install Bun and run `bun install`.
2. Import `n8n/resume-analyzer.json` into n8n and configure the model credentials in your own n8n instance.
3. Activate the workflow and copy its production webhook URL into a local `.env` file as `VITE_N8N_WEBHOOK_URL`. See `.env.example`.
4. Run `bun run dev` and open the local URL printed by Vite.

Run `bun run test` for the available tests and `bun run build` for a production build.

The exported workflow excludes pinned execution data and credential references. Configure your own credentials before running it. The webhook URL is supplied through the environment. Resume files are sent to the configured n8n workflow for analysis.
