# AI Course Generator & Learning Platform

A full-stack learning platform for creating and managing structured programming courses with AI-assisted content generation.

## Overview

The application combines a Next.js App Router interface, Google Gemini integration, Clerk authentication, and a PostgreSQL data layer managed with Drizzle ORM. Course creators can generate course outlines and content, organize chapters, and enrich learning material with embedded YouTube videos.

## Features

- Clerk-based sign-in and session management
- AI-assisted course and chapter content generation using Google Gemini
- Course and chapter organization
- Rich learning content with text, code snippets, and embedded YouTube videos
- PostgreSQL persistence through Drizzle ORM
- Responsive interface styled with Tailwind CSS

## Technology Stack

| Area | Technologies |
| --- | --- |
| Application | Next.js 15, React 19 |
| Language | JavaScript |
| Styling and UI | Tailwind CSS, Radix UI |
| Authentication | Clerk |
| AI integration | Google Generative AI SDK (Gemini) |
| Database | PostgreSQL / Neon serverless driver |
| ORM and schema | Drizzle ORM, Drizzle Kit |
| Video integration | YouTube embeds |

## Getting Started

### Prerequisites

- Node.js and npm
- A PostgreSQL database (the project includes the Neon serverless PostgreSQL driver)
- Clerk application credentials
- Google Gemini API key
- Any additional API credentials required by the configured YouTube integration

### Install dependencies

```bash
git clone https://github.com/Tejaswini-co/AI_Course_Generator.git
cd AI_Course_Generator
npm install
```

### Configure environment

Create a local `.env.local` file and add the credentials required by the application. Check the source files for the exact environment-variable names before running the app. Do not commit real API keys, database credentials, or authentication secrets.

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Database commands

```bash
npm run db:push
npm run db:studio
```

Use the database push command only after configuring the correct database connection string and reviewing the schema changes.

## Available Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the application |
| `npm run start` | Start the production server |
| `npm run db:push` | Push the Drizzle schema to the configured database |
| `npm run db:studio` | Open Drizzle Studio |

## Project Notes

This repository is a learning and portfolio project. Deployment readiness depends on correctly configuring the external services, environment variables, database, and authentication provider. No production availability or service-level guarantee is implied.

## Author

**G. Tejaswini** — Computer Science and Engineering, NIT Delhi.
GitHub: [@Tejaswini-co](https://github.com/Tejaswini-co)
