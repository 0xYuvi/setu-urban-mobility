# Setu — Exit-Aware Multimodal Commute Copilot for Pune

**Live app:** Coming soon  
**Code:** This repository

## What we are building

**Setu** is an exit-aware, multimodal commute copilot for Pune. It plans door-to-door journeys across metro, walking, bus, and feeder transport, then explains the trade-offs instead of only showing a route.

Core features:

- Constraint-aware planner for time, budget, walking, transfers, step-free access, and crowd preference.
- Crowd intelligence with freshness, confidence, and 15-minute decay.
- Gemini-powered last-mile assistant that calls allowlisted tools for feeder options, fares, ETAs, and service alerts.
- Provenance layer: every fare, ETA, and crowd estimate has a source and timestamp.

The key idea: the deterministic engine owns routes, fares, and feasibility. Gemini only explains and orchestrates — it never invents operational data.

## How we are building it

React + TypeScript frontend, Spring Boot or Next.js API layer, Postgres/PostGIS, OpenStreetMap walking data, and Gemini 2.5 Flash. Gemini uses structured output and read-only tool calling, with server-side keys, schema validation, timeouts, and deterministic fallback when AI fails.

## Why it matters

Pune commuters can find a route, but not a trustworthy answer to: which exit do I use, how crowded is it, what is the real last-mile option, and can I trust this fare or ETA? Setu answers those questions at the moment of decision. First-time riders and accessibility-conscious commuters are treated as primary users.

## Impact

- Faster decisions at station exits.
- Lower exposure to crowded platforms and vehicles.
- Better last-mile choices with fare and availability confidence.
- Accessible routes with step-free constraints.
- A feedback loop for operators on exits, crowding, and feeder gaps.

## Status

Prototype in development. Live app and demo links will be added after deployment.
