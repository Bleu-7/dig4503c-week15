# GameLog

GameLog is a personal game tracking app built for an academic midterm project. The idea was simple: a place to keep track of what you've played, what you're currently playing, and what's sitting in your backlog. It also has possesses the ability to leave ratings and short reviews so you can actually remember your gaming experiences.

## What Was Built

The core of the app is a personal game log tied to a user account. From the main page, you can search for any game by name and add it to your log with a status tag (Want to Play, Playing, or Played). Each entry supports a 1–10 rating and a freeform review that you can write or update at any time.

A few other things were added along the way:

- **Trailer lookup** — each log entry has a Trailer button that searches YouTube and plays the first result in a modal, so users can quickly pull up footage for a game you're considering.
- **Sort controls** — the log can be sorted by the date the user added it, the game's release year, or alphabetically, with a toggle for ascending or descending order.
- **Profile page** — shows a breakdown of a user's log by status and surfaces their five most recent reviews.
- **Authentication** — accounts are fully isolated, so each user only ever sees and manages their own log.

## Tech Stack

**UI framework:** React 19
**Build tool:** Vite
**Styling:** Tailwind CSS v4
**Routing:** React Router v7
**Component primitives:** Radix UI / shadcn/ui
**Database & auth:** Supabase (PostgreSQL + Row Level Security)
**Game data:** RAWG API
**Trailer search:** YouTube Data API v3
**Icons:** Lucide React
