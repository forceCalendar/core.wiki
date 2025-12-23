# Salesforce LWC Integration

Understanding how the core engine works with Salesforce Lightning Web Components.

## The Two Layers

This project has two distinct parts:

### 1. The Core Engine
Pure JavaScript calendar logic. Lives in `packages/core/src/core/`.

- Does date math
- Stores events
- Handles timezones
- Detects conflicts
- Calculates what to display

Zero dependencies. No DOM. No framework. Works anywhere JavaScript runs.

### 2. The LWC Wrapper
Salesforce Lightning Web Component. Lives in `packages/examples/salesforce-lwc/`.

- Embeds the core engine
- Renders the UI using Lightning components
- Connects to Salesforce data (Events, Tasks, custom objects)
- Handles user interactions
- Fires Salesforce events

## Why This Architecture

Salesforce's Locker Service blocks most external JavaScript libraries. Libraries like FullCalendar, Moment.js, or date-fns don't work in LWCs.

**The core engine was built from scratch to work within these restrictions:**

- No external dependencies (Locker Service blocks npm packages)
- No direct DOM access (uses LWC's template system)
- No eval or new Function (Locker Service blocks dynamic code)
- Pure ES6 JavaScript (works in modern browsers and Salesforce runtime)

**The result:** A calendar engine that runs natively in Salesforce without workarounds.

## How They Work Together

```
Salesforce Data (Events/Tasks)
        ↓
LWC fetches data via wire/imperative calls
        ↓
LWC passes data to Core Engine
        ↓
Core Engine processes (timezone conversion, conflict detection, view generation)
        ↓
Core Engine returns data structure
        ↓
LWC renders it using Lightning components
        ↓
User sees calendar on page
```

The core doesn't know it's running in Salesforce. The LWC handles all Salesforce-specific logic.

## What the Core Engine Provides

The LWC imports the core and uses it like this:

```javascript
import { Calendar } from 'c/lightningCalendar/core/calendar/Calendar';

// Create calendar instance
this.calendar = new Calendar({
    view: 'month',
    date: new Date(),
    timeZone: 'America/New_York'
});

// Add Salesforce events
this.calendar.addEvents(salesforceEvents);

// Get view data
const viewData = this.calendar.getViewData();

// Render viewData in template
```

The core returns plain JavaScript objects. The LWC decides how to render them.

## What the LWC Adds

The wrapper adds Salesforce-specific features:

**Data Integration:**
- Connects to Salesforce Event and Task objects
- Uses @wire to fetch records
- Maps Salesforce fields to calendar format
- Handles record updates

**UI Rendering:**
- Uses `<lightning-card>`, `<lightning-button>`, etc.
- Follows SLDS design system
- Mobile responsive
- Accessibility compliant

**Salesforce Features:**
- Navigation to record pages
- Quick actions (edit event, create event)
- Permission checks (who can see what)
- Sharing rules enforcement

## Why Separate Them

**Core stays portable:**
- Can be used in Aura components
- Can be used in Visualforce pages
- Can be used in Node.js for server-side processing
- Can be used in plain HTML outside Salesforce

**LWC stays focused:**
- Doesn't duplicate calendar logic
- Just handles Salesforce integration
- Easy to update when Salesforce APIs change

## Deployment

When you deploy the LWC, both layers go to Salesforce:

```
packages/examples/salesforce-lwc/
└── force-app/main/default/lwc/
    └── lightningCalendar/
        ├── lightningCalendar.js        ← LWC wrapper
        ├── lightningCalendar.html       ← Template
        ├── lightningCalendar.js-meta.xml ← Config
        └── core/                        ← Embedded core engine
            ├── calendar/
            ├── events/
            ├── state/
            ├── timezone/
            ├── conflicts/
            └── performance/
```

The core engine is embedded directly in the LWC component directory. Salesforce deploys it as part of the component.

## Keeping Them in Sync

The core lives in `packages/core/src/core/` and gets copied to the LWC before deployment:

```bash
npm run sync:lwc   # Copies core to LWC
```

This ensures the LWC always has the latest core features. CI checks that they stay in sync.

## What This Means for You

**If you're building calendar features:**

Use the core engine. It handles the hard parts (date math, timezones, conflicts).

**If you're integrating with Salesforce:**

Use the LWC wrapper. It handles Salesforce data and UI.

**If you're extending functionality:**

Add features to the core (timezone support, new view types, etc.). The LWC automatically gets them after syncing.

## Performance in Salesforce

The core is optimized for Salesforce constraints:

- LRU cache reduces repeated queries
- Batch operations minimize Apex callouts
- Lazy loading for large datasets
- Sub-50ms query times for typical calendars

Tested with thousands of events in production Salesforce orgs.

## Limitations

**What works:**
- Standard Events and Tasks
- Custom objects with date fields
- Multiple timezones
- Conflict detection
- Recurring events

**What doesn't (yet):**
- Drag-and-drop rescheduling
- Real-time collaboration
- External calendar sync (Google, Outlook)
- Mobile app native views

These are UI/integration features, not core engine limitations. Can be added to the LWC layer.

## The Point

The core engine solves the hard problem: making calendar logic work in Salesforce's restricted environment.

The LWC wrapper is just one way to use it. You could build different wrappers for different use cases (Aura, Visualforce, mobile, etc.) using the same core.

This is what makes it reusable across your Salesforce org.
