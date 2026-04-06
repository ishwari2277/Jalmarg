# JalMarg 2.0

JalMarg 2.0 is a maritime route planning and analysis project focused on the Indian Ocean region. It combines route finding, grid and port data processing, and weather-aware enhancements to support smarter navigation decisions.

## Project Structure

- `backend/`: Core scripts and services for grid generation, port handling, routing, scoring, and weather integration.
- `frontend/`: Frontend application (UI/client layer).
- `Land data/`: Supporting land and geospatial data.
- `*.md`: Documentation files for setup, performance, weather integration, and implementation notes.

## Key Capabilities

- Maritime route finding across ocean grids.
- Port data parsing and import workflows.
- Weather-aware route updates and scheduling.
- Grid generation and caching utilities.
- Scoring engine for route evaluation.

## Prerequisites

- Node.js 18+ (recommended)
- npm 9+ (or compatible package manager)
- Git

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/krusnap/Jalmarg-2.0.git
cd Jalmarg-2.0
```

2. Install backend dependencies:

```bash
cd backend
npm install
```

3. Run backend scripts as needed (examples):

```bash
node routeFinder.js
node autoWeatherScheduler.js
```

4. If frontend is configured with its own `package.json`, install and run it similarly:

```bash
cd ../frontend
npm install
npm run dev
```

## Common Workflow

- Prepare/import grid and port data.
- Run route generation.
- Apply weather updates.
- Evaluate route quality using scoring utilities.

## Documentation

For detailed guides, see:

- `SETUP_GUIDE.md`
- `COMPLETE_PROJECT_DOCUMENTATION.md`
- `WEATHER_DEMO_README.md`
- `PERFORMANCE_OPTIMIZATIONS.md`

## Contributing

1. Create a feature branch.
2. Make changes with clear commit messages.
3. Run relevant scripts/tests.
4. Open a pull request.

## License

Add your project license here (for example, MIT).