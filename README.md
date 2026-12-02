# Runway

A React and TypeScript UI prototype for manual expense planning. Runway explores how people could organise income and expenses and understand upcoming spending without connecting a bank account.

**Status: early UI prototype using sample data.** The current screens demonstrate interface concepts. They do not yet provide a complete cash-flow forecasting or household finance application.

## Current implementation

- An application shell with navigation between Calendar, People, Shared and Settings views.
- Calendar cards for January, February and March using sample descriptions, trend values and savings amounts.
- A People screen showing sample person cards.
- Interface components built with React, TypeScript, Tailwind CSS and shadcn/ui, with animation using Framer Motion.

## Known limitations

- The welcome message and displayed balance are hardcoded sample values.
- Calendar values and person details are sample data rather than a completed forecasting or account system.
- Shared and Settings currently display placeholder content.
- Some person images reference externally hosted URLs and may become unavailable.
- Data persistence and a complete forecasting workflow are not established features of this prototype.

## Intended direction

The longer-term idea is a planning tool where users enter income, recurring costs, variable spending and one-off events, then compare the effect on future balances. Scenario comparisons, shared-expense rules and savings-threshold indicators are development goals, rather than claims about the current implementation.

## Run locally

Install Node.js and npm compatible with Vite 7, then clone the repository and install its locked dependencies:

```sh
git clone https://github.com/lolalex1/runway.git
cd runway/runway-app
npm ci
npm run dev
```

Open the local URL printed by Vite in your terminal.

### Available commands

Run these commands from `runway-app/`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Run the TypeScript build and create the Vite production bundle. |
| `npm run preview` | Preview a previously built bundle locally. |
| `npm run lint` | Run ESLint. |

These commands are defined in `runway-app/package.json`. The package does not currently define an automated test command.

## Project structure

```text
runway-app/
  public/             Static assets
  src/
    components/       Reusable interface components
    lib/              Supporting utilities
    pages/            Calendar and People screens
    App.tsx           Application shell and view selection
    main.tsx          React entry point
  package.json        Dependencies and development commands
  vite.config.ts      Vite configuration
```

## Stack

React 19, TypeScript, Vite 7, Tailwind CSS 4, shadcn/ui and Radix UI components, Framer Motion, date-fns and React DayPicker.

## Author

[Alex Atanasovski](https://github.com/lolalex1)  
[LinkedIn](https://www.linkedin.com/in/alex-atanasovski-172144348/)
