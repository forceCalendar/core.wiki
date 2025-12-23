# Lightning Calendar Core

A zero-dependency JavaScript calendar engine built for Salesforce Lightning Web Components.

## What This Is

Calendar logic without the UI. You get event management, timezone handling, conflict detection, and date calculations. No DOM manipulation, no framework lock-in, no external dependencies.

Built specifically to work inside Salesforce's Locker Service restrictions where most calendar libraries break.

## Why This Exists

Salesforce locks down what JavaScript you can run. Libraries like FullCalendar or Moment.js don't work in LWCs. Building a calendar from scratch takes weeks. This gives you the core engine so you can focus on building your UI.

## What You Get

- Event CRUD with recurrence support
- Timezone conversions (critical for global orgs)
- Conflict detection for scheduling
- Performance optimizations (LRU cache, batch operations)
- Multiple calendar views (month, week, day, list)
- Works in any JavaScript environment

## What You Don't Get

No rendering. No drag-and-drop. No pretty UI. Just the logic layer.

You build the interface however you want - Lightning components, Aura, Visualforce, or plain HTML.

## Architecture

```
Core Engine (packages/core/src/core/)
├── Event management
├── State handling
├── Date calculations
├── Timezone support
├── Conflict detection
└── Performance layer

Your UI Layer
└── Renders however you want
```

The core is framework-agnostic. Import it, call methods, render the data structure it returns.

## Current Status

v0.1.0 - Production-ready for Salesforce deployment.

Tested in Lightning Web Components, handles thousands of events with sub-50ms queries.
