# anonim-notes

**English** · [Türkçe](README.tr.md)

**Anonim Duvar** (Anonymous Wall) is a digital pinboard where anyone can pin a note without signing in. Notes are stored in Supabase and show up for everyone in real time.

## Features

- Post anonymous notes (up to 200 characters) to a shared board
- Pick one of 8 colors and 5 shapes for each note (square, circle, rectangle, cloud, heart)
- Drag notes around the board; the new position is saved to the database
- New and moved notes appear live for everyone through Supabase Realtime
- 10-second cooldown between posts
- Without Supabase settings, the board shows a few sample notes so the UI still runs

## Tech Stack

- React 19
- Vite
- Supabase (`@supabase/supabase-js`)
- lucide-react (icons)
- ESLint

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set the environment variables

Copy `.env.local.example` to `.env.local` and fill in your Supabase project's values:

```
VITE_SUPABASE_URL=buraya_supabase_url_gelecek
VITE_SUPABASE_ANON_KEY=buraya_supabase_anon_key_gelecek
```

| Variable | Description |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key |

### 3. Database

The app reads from and writes to a `messages` table. The code uses these columns:

| Column | Description |
| --- | --- |
| `id` | Note ID |
| `content` | Note text |
| `color` | Color and shape, stored as `color\|shape` (e.g. `#feff9c\|heart`) |
| `position_x` | Horizontal position on the board (%) |
| `position_y` | Vertical position on the board (%) |
| `created_at` | Creation time |

For live updates, Realtime must be enabled for the `messages` table in Supabase.

### 4. Run

```bash
npm run dev
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
