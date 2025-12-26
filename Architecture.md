# Architecture

How the pieces fit together and why they're built that way.

## The Big Picture

```
Your App (LWC, React, etc.)
    ↓ calls methods
Calendar (orchestrator)
    ├── EventStore (data storage)
    ├── StateManager (current view state)
    ├── TimezoneManager (timezone conversions)
    ├── ConflictDetector (overlap checking)
    ├── RecurrenceEngine (repeat events)
    └── PerformanceOptimizer (caching)
```

Each piece has one job. They work together but don't depend on each other too much.

## Design Principles

### 1. No Dependencies

Why? Salesforce Locker Service blocks npm packages. Had to build everything from scratch.

```javascript
// Can't do this in Salesforce:
import moment from 'moment';  ❌

// Have to do this:
import { DateUtils } from './DateUtils.js';  ✅
```

### 2. No DOM

The core doesn't know about HTML. It just returns data.

```javascript
// Core doesn't do this:
document.getElementById('calendar').innerHTML = '<div>...';  ❌

// Core does this:
return { weeks: [...], events: [...] };  ✅
```

You decide how to render it.

### 3. Fast Lookups

Events are stored in Maps, not arrays. Why? Speed.

```javascript
// Slow (array):
events.find(e => e.id === 'evt-123');  // O(n)

// Fast (Map):
events.get('evt-123');  // O(1)
```

With thousands of events, this matters.

## Module Breakdown

### Calendar Module

The main API. Everything goes through here.

```javascript
calendar.addEvent(...)     // Calendar validates, then calls EventStore
calendar.getMonthView()    // Calendar gets events, then organizes them
calendar.next()            // Calendar updates state, then gets new view
```

Think of it as a manager - it doesn't do the work itself, but coordinates who does what.

### EventStore Module

Where events live. Smart storage with indexes.

```javascript
// Primary storage
events: Map<id, event>

// Secondary indexes for fast queries
byDate: Map<date, Set<eventIds>>
byMonth: Map<month, Set<eventIds>>
byCategory: Map<category, Set<eventIds>>
```

When you query events for December, it looks in the `byMonth` index. Instant results instead of checking every event.

### StateManager Module

Tracks what you're looking at.

```javascript
state = {
    view: 'month',
    currentDate: Date,
    selectedEventId: string,
    filters: { ... }
}
```

Why separate? When state changes, UI updates. Keeping it isolated makes the flow predictable.

### TimezoneManager Module

The hardest part of calendars. Seriously.

```javascript
// Event in Tokyo
event.timezone = 'Asia/Tokyo'
event.start = "2024-12-26 09:00 JST"

// User in New York sees:
"December 25, 7:00 PM EST"  // Previous day!
```

This module handles all that complexity. Uses browser's Intl API when possible, falls back to timezone database.

### RecurrenceEngine Module

Turns one event into many.

```javascript
// Stored once:
{ id: 'standup', recurrence: 'DAILY', start: Jan1 }

// Expanded on demand:
Jan1: Standup
Jan2: Standup
Jan3: Standup
// ... continues
```

Smart about it - only expands events you're actually viewing.

### ConflictDetector Module

Finds overlaps.

```javascript
// Checks:
1. Time overlaps (double-booked)
2. Attendee conflicts (person in two places)
3. Resource conflicts (room already taken)
```

Simple brute-force algorithm. Fast enough for normal use (hundreds of events).

### PerformanceOptimizer Module

Makes everything faster.

**LRU Cache**: Frequently accessed items stay in memory
**Batch Operations**: Update 100 events = 1 update, not 100
**Lazy Indexing**: Only index events near today

## Data Flow Example

Let's trace what happens when you add an event:

```javascript
calendar.addEvent({
    title: 'Meeting',
    start: new Date('2024-12-26T14:00')
});
```

1. **Calendar** receives the event
2. **Calendar** asks **Event** class to validate it
3. **Event** checks required fields, date order, etc.
4. **Calendar** passes validated event to **EventStore**
5. **EventStore** stores in main Map
6. **EventStore** updates date index
7. **EventStore** invalidates relevant caches
8. **Calendar** emits 'eventAdd' event
9. Your UI listener catches event and re-renders

## Memory Management

Everything lives in memory (no database). For typical use:

- 100 events ≈ 50KB
- 1,000 events ≈ 500KB
- 10,000 events ≈ 5MB

Adaptive memory management kicks in when memory gets tight:

```javascript
if (memoryUsage > 80%) {
    reduceCacheSize();
}
if (memoryUsage > 95%) {
    emergencyClearCache();
}
```

## Thread Model

JavaScript is single-threaded. The calendar assumes:
- All operations complete synchronously
- No concurrent modifications
- Events fire in order

Don't share one calendar between Web Workers or you'll have problems.

## Error Handling

Errors bubble up to caller:

```javascript
try {
    calendar.addEvent(badEvent);
} catch (error) {
    // You handle it
}
```

The calendar validates everything but doesn't try to fix bad data. Fail fast, fail loud.

## Extensibility

To add features:

```javascript
// Option 1: Extend class
class MyCalendar extends Calendar {
    myNewMethod() { ... }
}

// Option 2: Composition
class CalendarWrapper {
    constructor() {
        this.calendar = new Calendar();
    }
    myFeature() { ... }
}
```

No plugin system. Just modify or wrap as needed.

## Why This Architecture?

**Why Maps over arrays?**
Speed. O(1) lookup vs O(n) search.

**Why separate modules?**
Testing. Can test EventStore without Calendar.

**Why no database?**
Simplicity. Works everywhere. No setup.

**Why no reactive framework?**
Works with any framework. Or no framework.

**Why event emitters?**
Loose coupling. Calendar doesn't know about your UI.

## Performance Characteristics

| Operation | Time Complexity | Typical Time |
|-----------|----------------|--------------|
| Add event | O(1) | < 1ms |
| Get event by ID | O(1) | < 1ms |
| Get events for date | O(k) where k = events on date | < 5ms |
| Get month view | O(d*k) where d = days, k = events/day | < 20ms |
| Navigate | O(1) | < 1ms |
| Check conflicts | O(n) where n = events in range | < 10ms |

## Limits

- **Events**: Tested with 10,000+ events
- **Date range**: Years 1900-2100 (JavaScript Date limits)
- **Timezones**: All IANA zones supported
- **Recurrence**: RFC 5545 compliant (common patterns)
- **Attendees**: No limit (but UI might struggle with 1000+)

## Security

The core:
- Doesn't eval() anything
- Doesn't use Function constructor
- Doesn't access DOM
- Doesn't make network requests
- Validates all inputs

Safe for Locker Service and Content Security Policy.

## What's Not Included

The core doesn't handle:
- Rendering (that's your job)
- Persistence (no database)
- Network sync (no API calls)
- Authentication (no user management)
- Permissions (no access control)

These belong in your application layer, not the calendar engine.

## Future Considerations

If the calendar grows:
1. **Database backend**: For massive datasets
2. **Web Workers**: For background processing
3. **Virtual scrolling**: For huge views
4. **Differential updates**: For real-time sync

But for 99% of use cases, the current architecture works great.