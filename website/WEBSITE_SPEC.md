# VAYURA E-Portfolio — Website Specification

## Purpose
A public-facing research portfolio for the Machine Learning Bake-Off. It must present verified research and link to downloadable deliverables. It must not substitute for the reproducible notebooks or backend.

## Proposed stack
- Next.js + TypeScript
- Tailwind CSS
- Recharts or Plotly for charts
- Vercel for frontend deployment
- Python FastAPI backend hosted separately if a live inference API is implemented

## Pages / sections
1. Home — VAYURA name, tagline, concise research summary
2. Problem — PM2.5 monitoring and low-cost sensor calibration
3. Dataset — provenance, three locations, variables and data limitations
4. Methodology — preprocessing, chronological split, models and metrics
5. Experiments — validation and held-out test results from the official log
6. Drift analysis — temporal stability and cross-location findings
7. Demo — only if a validated inference pipeline is deployed
8. Documentation — report, poster, slides, AI disclosure and notebooks
9. Team — names, roll numbers and evidence-based contributions

## Design direction
- Premium scientific dashboard aesthetic
- Deep navy, white, restrained teal/green accents
- Clear charts, accessible contrast, responsive layout
- Avoid decorative fake data, fake counters and placeholder accuracy badges

## Data integrity rules
- All displayed metrics must be sourced from the final model-performance log.
- Clearly label validation vs test metrics.
- State dataset limitations and model scope.
- Do not display a live demo until the deployed backend is validated against the Python pipeline.
- Never claim universal sensor calibration from this dataset alone.
