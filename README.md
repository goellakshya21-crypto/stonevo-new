# Stonevo · Natural stone visualization and analytics

Stonevo helps people compare stone finishes before choosing a slab. A visitor can browse the catalog, select a stone, and preview it on a surface in their own room. The analytics dashboard shows which products attract attention, which get visualized, and how often visitors make a shortlist.

**React · Vite · Supabase · PostgreSQL · Vertex AI**

[Visualization workflow](src/lib/aiVisualizer.js) · [Analytics dashboard](src/components/AdminInsights.jsx) · [AI cost reporting](AI_COST_LOGGING_SETUP.sql) · [Local setup](#local-setup)

## From a slab photo to a room preview

1. **Select a material.** Choose a catalog stone or provide a custom reference. The [slab grid](src/components/SlabGridSelector.jsx) controls how adjacent pieces line up.
2. **Choose the surface.** The [visualization interface](src/components/AIVisualizationModal.jsx) collects the room image, stone reference, layout, and optional region mask.
3. **Generate a preview.** A [server endpoint](api/generate-image.js) sends the inputs to Vertex AI. The browser receives a rendered image. The [comparison slider](src/components/ImageCompareSlider.jsx) lets visitors inspect alternatives.

Generated previews help compare designs. Natural variation, scale, and room lighting still need to be checked against a physical sample.

## Product analytics

The [dashboard](src/components/AdminInsights.jsx) combines activity logs with saved project requirements. It can exclude team activity so repeated internal tests do not dominate customer trends.

| Question | How the dashboard measures it | What to watch for |
| --- | --- | --- |
| How far do visitors get? | Count unique active leads, then the subset who viewed a stone, also generated a preview, and have a named stone in their requirements. | These are overlapping user actions. The query does not enforce their time order or require the same stone at each step. |
| Which stones get visualized most often relative to views? | Divide catalog renders by views for stones with at least three views. | One visitor can try many layouts, so this ratio can exceed 100%. |
| What do visitors search for? | Group consecutive search edits from the same person less than five seconds apart and keep the final query. | A series of keystrokes counts as one search. |

## Monitoring the AI service

The [logging helper](api/_aiLog.js) captures usage and latency per call. [SQL views](AI_COST_LOGGING_SETUP.sql) combine token counts with model prices and summarize cost, retries, and failures by day, environment, and request type.

For example, an operator with access to the reporting views can compare reliability and cost across request types.

```sql
SELECT day, env, call_type, calls,
       ROUND(100.0 * failures / NULLIF(calls, 0), 1) AS failure_pct,
       p95_latency_ms,
       ROUND(est_cost_usd / NULLIF(calls, 0), 4) AS estimated_usd_per_call
FROM public.ai_cost_daily
ORDER BY day DESC, calls DESC
LIMIT 30;
```

A rise in estimated spend can come from more requests or a higher cost per call. Check both alongside the 95th percentile latency and failure rate.

## Local setup

Use a Node.js version compatible with the [Vite dependency](package.json), npm, and a separate development Supabase project. The application depends on existing database tables, storage, and authentication settings. The SQL files are feature-specific additions, so a fresh database requires further setup.

1. Run `npm ci` from the repository root.
2. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for your development project in an untracked local environment file.
3. For AI previews, configure `GOOGLE_SERVICE_ACCOUNT` as a server-side JSON secret for a Vertex AI project. Keep credentials out of browser variables and source control. Generating previews can incur charges.
4. Run `npm run dev` and open the local URL printed by Vite. The [Vite configuration](vite.config.js) also serves the API routes during development.

Use `npm run lint` for static checks and `npm run build` for the web build. See [mobile setup](APP_SETUP.md) for the Capacitor workflow.
