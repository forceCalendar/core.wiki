# How the Core Works

Let's look under the hood. Not too deep - just enough to understand what's happening.

## The Basic Flow

When you use the calendar, here's what happens:

```
1. You add events to the calendar
2. Calendar stores them in EventStore
3. When you ask for a view (like month view)
4. Calendar asks EventStore for events in that date range
5. Calendar organizes those events into a structure
6. You get back a nice data object to render
```

Simple, right? Let's dig into each piece.

## The Main Parts

### Calendar - The Orchestrator

Think of this as the conductor of an orchestra. It doesn't play any instruments, but it tells everyone what to do.

```javascript
const calendar = new Calendar({
    view: 'month',
    date: new Date(),
    timezone: 'America/Los_Angeles'
});
```

The Calendar class coordinates everything:
- Keeps track of what view you're looking at (month, week, day)
- Knows what date you're currently viewing
- Manages the event store
- Handles navigation (next month, previous week, etc.)

When you call `calendar.next()`, it updates the current date and then asks for new data.

### EventStore - The Database

This is where your events live. But it's not a database - it's just JavaScript Maps and arrays organized cleverly.

```javascript
// Internally looks like this (simplified)
eventStore = {
    events: new Map([
        ['event-123', { id: 'event-123', title: 'Meeting', ... }],
        ['event-124', { id: 'event-124', title: 'Lunch', ... }]
    ]),

    // Events indexed by date for fast lookups
    byDate: new Map([
        ['2024-12-26', ['event-123', 'event-124']],
        ['2024-12-27', ['event-125']]
    ])
}
```

Why Maps instead of regular objects? Maps are faster for lookups when you have lots of events. The `byDate` index means "give me all events on December 26th" is instant instead of checking every event.

### Event - The Data Model

Each event is an object with rules about what fields are allowed:

```javascript
{
    id: 'evt-123',           // Required, unique
    title: 'Team Standup',    // Required
    start: Date,              // Required
    end: Date,                // Optional (defaults to start)
    allDay: false,            // Optional
    timezone: 'UTC',          // Optional
    recurring: false,         // Optional
    recurrenceRule: 'FREQ=DAILY;INTERVAL=1'  // If recurring
}
```

The Event class validates this data. Try to add an event without a title? It throws an error. End date before start date? Error. This catches mistakes early.

### DateUtils - The Math Helper

Dates in JavaScript are weird. Really weird. DateUtils makes them bearable:

```javascript
// Instead of this mess:
const firstDay = new Date(date.getFullYear(), date.getMonth(), 1);
const lastDay = new Date(date.getFullYear(), date.getMonth() + 1, 0);

// You get this:
const firstDay = DateUtils.startOfMonth(date);
const lastDay = DateUtils.endOfMonth(date);
```

It also handles the tricky stuff like "what week of the year is this?" and "how many days between these dates?"

### StateManager - The Memory

Keeps track of what the calendar is currently showing:

```javascript
state = {
    view: 'month',              // What view type
    currentDate: Date,          // What date we're looking at
    selectedEventId: 'evt-123', // What event is selected
    filters: {                  // Any active filters
        categories: ['work']
    }
}
```

When you navigate or change views, state updates. Components can listen for state changes to re-render.

## How Views Work

Let's say you want the month view for December 2024:

### Step 1: Figure out the date range

December doesn't start on Sunday. So the month view needs some days from November:

```
November 24-30 (previous month, grayed out)
December 1-31 (current month)
January 1-4 (next month, grayed out)
```

The calendar figures this out automatically.

### Step 2: Get events for those dates

```javascript
const events = eventStore.getEventsInRange(
    new Date('2024-11-24'),
    new Date('2025-01-04')
);
```

This is fast because events are indexed by date.

### Step 3: Organize into weeks

The calendar creates a structure like:

```javascript
{
    month: 11,  // December (0-indexed)
    year: 2024,
    weeks: [
        {
            weekNumber: 48,
            days: [
                { date: Nov24, events: [], isCurrentMonth: false },
                { date: Nov25, events: [], isCurrentMonth: false },
                // ... rest of week
            ]
        },
        // ... more weeks
    ]
}
```

### Step 4: You render it

The calendar doesn't know or care how you display this. Could be a table, could be divs, could be SVG. That's your job.

## Recurring Events Magic

Recurring events are stored once but appear multiple times:

```javascript
// Stored as:
{
    id: 'daily-standup',
    title: 'Standup',
    start: new Date('2024-01-01T09:00'),
    recurring: true,
    recurrenceRule: 'FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR'
}

// Expanded to:
// Jan 1 (Mon): Standup at 9am
// Jan 2 (Tue): Standup at 9am
// Jan 3 (Wed): Standup at 9am
// Jan 4 (Thu): Standup at 9am
// Jan 5 (Fri): Standup at 9am
// Jan 8 (Mon): Standup at 9am  (skips weekend)
// ... continues forever
```

The RecurrenceEngine handles this expansion. It's smart about it - only expands events in the date range you're viewing.

## Timezone Handling

This is where things get complex. Events can be in different timezones:

```javascript
// Meeting scheduled by someone in New York
{
    title: 'Client Call',
    start: new Date('2024-12-26T15:00'),
    timezone: 'America/New_York'  // 3pm EST
}

// Viewer in Los Angeles sees:
// "Client Call at 12:00 PM"  (3pm EST = 12pm PST)
```

The TimezoneManager handles conversions. It uses the browser's built-in Intl API when possible, falls back to a timezone database when needed.

## Conflict Detection

When you add an event, the ConflictDetector checks:

1. **Time conflicts**: Does this overlap with existing events?
2. **Attendee conflicts**: Is someone double-booked?
3. **Resource conflicts**: Is the room already reserved?

```javascript
const conflicts = calendar.checkConflicts(newEvent);
// Returns:
// [{
//     type: 'time',
//     conflictingEvent: existingEvent,
//     severity: 'error'
// }]
```

## Performance Tricks

### Caching

If you ask for December's events twice in a row, the second request comes from cache:

```javascript
calendar.getMonthView(); // Hits database
calendar.getMonthView(); // Returns cached result (instant)
```

Cache clears when events change.

### Indexing

Events are indexed multiple ways:
- By ID (for quick lookups)
- By date (for range queries)
- By month (for month views)
- By category (for filtering)

This uses more memory but makes queries way faster.

### Lazy Loading

For huge calendars, the engine can lazy-load:
- Only index events within the next year
- Load older events on demand
- Keep memory usage reasonable

## Why It's Built This Way

**Why no external dependencies?**
Salesforce Locker Service blocks npm packages. Had to build everything from scratch.

**Why Maps instead of objects?**
Maps are faster for large datasets and preserve insertion order.

**Why separate state from data?**
Makes it predictable. State changes trigger UI updates. Data changes trigger state changes. One-way flow.

**Why no rendering?**
Every Salesforce org has different UI needs. Some want Lightning Design System. Some want custom branding. Some need mobile-first. Separating logic from UI means everyone can use it.

## The Payoff

All this complexity is hidden. You just do:

```javascript
calendar.addEvent(event);
const view = calendar.getMonthView();
// Render view
```

The engine handles the rest. That's the point - make the hard stuff invisible so you can focus on building your app.