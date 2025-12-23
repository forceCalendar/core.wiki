# Architecture

The core is organized into five modules. Each one does one job.

## Directory Structure

```
packages/core/src/core/
├── calendar/       # Date math and view generation
├── events/         # Event storage and querying
├── state/          # Current date, view, selections
├── timezone/       # Timezone conversions
├── conflicts/      # Scheduling conflict detection
└── performance/    # LRU cache and batch operations
```

## How It Works

### 1. Calendar Module

Handles date calculations and generates view data structures.

**What it does:**
- Calculate which dates belong in a month view (including overflow from previous/next month)
- Generate week views with proper week boundaries
- Handle day views and business hours
- Navigate between periods (next month, previous week, etc.)

**Key file:** `calendar/Calendar.js`

**Returns:** Plain objects with dates and metadata. You render them however you want.

```javascript
{
  type: 'month',
  year: 2024,
  month: 11,
  weeks: [
    { dates: [/* Date objects */] },
    // ...
  ]
}
```

### 2. Event Module

Stores events and queries them by date ranges.

**What it does:**
- Add/update/remove events
- Query events for specific dates or ranges
- Handle recurring events (daily, weekly, monthly)
- Calculate event positions for rendering (which row/column)

**Key files:**
- `events/Event.js` - Event data model
- `events/EventStore.js` - Storage and queries
- `events/RecurrenceEngine.js` - Recurring event expansion

**Storage:** Plain JavaScript Map. Events indexed by ID, with secondary indexes by date for fast lookups.

### 3. State Module

Tracks what the calendar is currently showing.

**What it does:**
- Current date (what month/week/day you're viewing)
- Current view type (month, week, day, list)
- Selected event ID
- Selected date

**Key file:** `state/StateManager.js`

**Why separate?** When you navigate or change views, state updates trigger re-renders. Keeping it isolated makes the flow predictable.

### 4. Timezone Module

Converts dates between timezones.

**What it does:**
- Store events in their native timezone
- Display events in user's timezone
- Handle DST transitions
- Support global organizations with users in different zones

**Key file:** `timezone/TimezoneManager.js`

**How it works:** Uses native `Intl.DateTimeFormat` (works in Locker Service). No external timezone database needed.

```javascript
// Event stored in Tokyo time
event.timezone = 'Asia/Tokyo';

// User viewing in New York
calendar.getEventInTimezone(event, 'America/New_York');
// Returns adjusted Date object
```

### 5. Conflict Detection

Finds overlapping events and resource conflicts.

**What it does:**
- Check if two events overlap in time
- Detect attendee conflicts (person double-booked)
- Detect resource conflicts (room double-booked)
- Calculate conflict severity (hard conflict vs. soft warning)

**Key file:** `conflicts/ConflictDetector.js`

**Algorithm:** O(n²) brute force comparison for simplicity. Fast enough for typical calendars (hundreds of events). Can be optimized with interval trees if needed.

### 6. Performance Module

Keeps queries fast as event count grows.

**What it does:**
- LRU cache for repeated queries
- Lazy indexing (only index events within 365 days)
- Batch operations (add 100 events in one call instead of 100 calls)

**Key files:**
- `performance/LRUCache.js` - Least-recently-used cache
- `performance/PerformanceOptimizer.js` - Batch helpers

**Why:** Salesforce orgs can have thousands of events. Without caching, rendering slows down. With it, repeated queries hit cache and return in <1ms.

## Data Flow

```
User Action (navigate, add event, etc.)
    ↓
Calendar.method()
    ↓
Updates State
    ↓
Queries EventStore (hits cache if available)
    ↓
Returns data structure
    ↓
Your UI renders it
```

No magic. No observers. No reactive framework. You call a method, you get data back, you render it.

## Event Lifecycle

```
1. calendar.addEvent({ title, start, end, ... })
2. Event validated and stored in EventStore
3. Indexes updated (by date, by ID)
4. Cache invalidated for affected date ranges
5. Returns event ID
```

Updating and removing follow the same pattern.

## Why No DOM?

The core doesn't know about HTML or browsers. It works in Node.js, Web Workers, Salesforce LWC, or anywhere JavaScript runs.

This means:
- You control the UI completely
- Testing is fast (no DOM required)
- Works in restricted environments (Locker Service)
- Portable across frameworks

## Thread Safety

Not thread-safe. Assumes single-threaded JavaScript execution. Don't share one calendar instance across Web Workers.

## Memory

Events stored in memory. No IndexedDB, no localStorage.

For typical calendars (hundreds of events), this is 1-2MB. For massive calendars (10,000+ events), consider lazy loading or pagination.

## Extending

To add features:
1. Add module in `core/`
2. Import it in Calendar.js
3. Expose methods as needed

No plugin system. Just edit the code. It's your calendar engine.
