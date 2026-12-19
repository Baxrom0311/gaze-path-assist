# Gaze Path Assist — Project Site

Pitch and demo site for the gaze-driven assistive navigation project: what the
problem is, how the system works, the roadmap, and the team — in three languages,
with a chat widget for questions.

[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](src/)
[![Supabase](https://img.shields.io/badge/Supabase-edge%20function-3ECF8E?logo=supabase&logoColor=white)](supabase/functions/chat/)
[![i18n](https://img.shields.io/badge/i18n-uz%20%7C%20ru%20%7C%20en-555)](src/i18n/translations/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Sections

`HeroSection` · `ProblemSolutionSection` · `ImplementationSection` ·
`RoadmapSection` · `TeamSection` · `WhyTeamSection`, plus a `DemoPage` that plays
`public/demo.mp4`.

Light and dark themes via `ThemeContext`; language switching via `src/i18n`
(Uzbek, Russian, English).

## Chat widget

`ChatWidget.tsx` talks to a Supabase edge function in
`supabase/functions/chat/index.ts`, so the model API key stays server-side rather
than shipping in the bundle.

## Run

```bash
cp .env.example .env     # VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY
npm ci
npm run dev
npm run test             # Vitest
```

The publishable (anon) key is designed to be public — row-level security is what
protects the data, so it belongs in the client. Service-role keys do not.

## Related

- [eyetracking](https://github.com/Baxrom0311/eyetracking) — the GazeSpeak desktop application

## License

MIT — see [LICENSE](LICENSE).
