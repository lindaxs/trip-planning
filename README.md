# Trip Planning AI

An AI-powered trip planning app that synthesizes travel content (blogs, Reddit, Facebook groups) to generate fully fleshed-out itineraries with hotel recommendations and Google Maps exports.

## Features

- **Input**: Trip destination + dates
- **Preference Q&A**: Interactive questions to tailor recommendations (budget, food preferences, activity style, etc.)
- **Content synthesis**: Aggregates insights from travel blogs, Reddit threads, and community recommendations
- **Smart prioritization**: Flags restaurants, hotels, and experiences that require advance booking
- **Itinerary output**: Day-by-day plan with recommended hotels, restaurants, and activities
- **Google Maps export**: Export locations directly to Google Maps for navigation

## How It Works

1. Enter your destination and travel dates
2. Answer a short Q&A to capture your preferences
3. The app synthesizes top travel content sources to surface the best options
4. Review a fully structured itinerary with booking flags
5. Export all locations to Google Maps

## Project Structure

```
trip-planning/
├── frontend/        # UI (destination input, Q&A flow, itinerary display)
├── backend/         # API server, LLM orchestration, content synthesis
├── data/            # Scrapers / connectors for blogs, Reddit, etc.
└── exports/         # Google Maps export logic
```

## Getting Started

_Setup instructions coming soon._

## Tech Stack

TBD — likely: Next.js frontend, Python/FastAPI backend, Claude API for synthesis and Q&A, Google Maps API for export.
