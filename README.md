<p align="center">
  <img src="./icon.svg" alt="sello. icon" width="72" height="72" />
</p>

<h1 align="center">sello.</h1>

<p align="center">
  A social travel photo app. Every user has a world map — a country <strong>unlocks</strong> when you post your first photo from it, opening into an album of your photos there.
</p>

<p align="center">
  <a href="https://mysello.ca"><strong>mysello.ca →</strong></a>
</p>

---

### What it does

- **Interactive World Map** — Custom SVG world map with pan, pinch-to-zoom, and tap-to-open country albums. Countries light up teal when unlocked (or soft teal for places you've been without photos yet).
- **Map Comparison** — Visit a friend's profile to see how many countries you've both been to, and toggle **Compare with mine** on their map.
- **Photo Posts & Notes** — Multi-photo posts (up to 10 photos, tagged by country and optional city) and short location-tagged notes, with likes, nested replies, and a *Been here* badge on commenters who've visited.
- **Daily Guess (`/play`)** — 5 travel photos shared by everyone each UTC day. Tap the map or type a country to guess, earn distance-based points, keep a daily streak, and compete in a weekly mini-league with friends.
- **Explore** — Global heatmap of everyone's unlocked countries, trending destinations, people & country search, and per-country photo/note feeds.
- **Messages & Notifications** — Real-time 1:1 chat between mutual followers (including sharing posts directly into chat) and activity notifications.
- **iOS App** — Native iOS wrapper built with Capacitor, bringing the live experience to iPhone.

### Tech Stack

- **Frontend:** Next.js 16 (App Router, Turbopack), React 19, TypeScript, Tailwind CSS v4
- **Backend & Auth:** Supabase (Postgres with Row Level Security, Storage, Realtime)
- **Mobile:** Capacitor 9 (iOS)
- **Hosting & DNS:** Vercel, Cloudflare, Resend

---

<p align="center">
  <sub>Built by <a href="https://github.com/aatalon">Aatalon</a> · Source code is kept in a private repository.</sub>
</p>
