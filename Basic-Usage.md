# Basic Usage

Let's build a calendar step by step. Real code you can copy and use.

## Installation

### For Salesforce LWC

Copy the `core` folder into your Lightning Web Component:

```
force-app/main/default/lwc/
└── yourCalendarComponent/
    ├── yourCalendarComponent.js
    ├── yourCalendarComponent.html
    └── core/                    ← Copy this folder
        ├── calendar/
        ├── events/
        ├── timezone/
        └── ...
```

### For Node.js/Web

```bash
npm install lightning-calendar-core
```

## Your First Calendar

Here's the simplest working calendar:

```javascript
import { Calendar } from './core/index.js';

// Create calendar
const calendar = new Calendar();

// Add an event
calendar.addEvent({
    id: 'evt-1',
    title: 'Team Meeting',
    start: new Date('2024-12-26T14:00'),
    end: new Date('2024-12-26T15:00')
});

// Get the current month view
const monthData = calendar.getMonthView();
console.log(monthData);
```

That's it. You have a working calendar.

## Understanding the Output

When you call `getMonthView()`, you get back:

```javascript
{
    type: 'month',
    year: 2024,
    month: 11,  // December (0-indexed)
    weeks: [
        {
            weekNumber: 48,
            days: [
                {
                    date: Date,
                    dayOfMonth: 1,
                    isCurrentMonth: true,
                    isToday: false,
                    isWeekend: false,
                    events: [
                        {
                            id: 'evt-1',
                            title: 'Team Meeting',
                            start: Date,
                            end: Date,
                            // ... other event properties
                        }
                    ]
                },
                // ... more days
            ]
        },
        // ... more weeks
    ]
}
```

This structure makes rendering easy - just loop through weeks and days.

## Common Operations

### Adding Events

```javascript
// Single event
calendar.addEvent({
    id: 'lunch-1',
    title: 'Lunch with Client',
    start: new Date('2024-12-27T12:00'),
    end: new Date('2024-12-27T13:00'),
    location: 'Downtown Cafe'
});

// Multiple events at once
calendar.addEvents([
    { id: 'evt-2', title: 'Morning Standup', start: new Date(...) },
    { id: 'evt-3', title: 'Code Review', start: new Date(...) },
    { id: 'evt-4', title: 'Deploy to Prod', start: new Date(...) }
]);
```

### Navigating

```javascript
// Go to next month
calendar.next();

// Go to previous month
calendar.previous();

// Go to today
calendar.today();

// Go to specific date
calendar.goToDate(new Date('2025-01-15'));
```

### Changing Views

```javascript
// Switch to week view
calendar.setView('week');
const weekData = calendar.getWeekView();

// Switch to day view
calendar.setView('day');
const dayData = calendar.getDayView();

// Back to month
calendar.setView('month');
const monthData = calendar.getMonthView();
```

### Updating Events

```javascript
// Update an existing event
calendar.updateEvent('evt-1', {
    title: 'Team Meeting (Rescheduled)',
    start: new Date('2024-12-26T15:00'),
    end: new Date('2024-12-26T16:00')
});
```

### Deleting Events

```javascript
// Remove single event
calendar.removeEvent('evt-1');

// Clear all events
calendar.clearEvents();
```

## All-Day Events

All-day events don't have specific times:

```javascript
calendar.addEvent({
    id: 'holiday-1',
    title: 'Christmas',
    start: new Date('2024-12-25'),
    allDay: true
});

// Multi-day event
calendar.addEvent({
    id: 'vacation-1',
    title: 'Winter Break',
    start: new Date('2024-12-23'),
    end: new Date('2024-12-27'),
    allDay: true
});
```

## Recurring Events

Daily standup that repeats weekdays:

```javascript
calendar.addEvent({
    id: 'standup',
    title: 'Daily Standup',
    start: new Date('2024-01-01T09:00'),
    end: new Date('2024-01-01T09:15'),
    recurring: true,
    recurrenceRule: 'FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR'
});
```

Weekly team meeting:

```javascript
calendar.addEvent({
    id: 'weekly-meeting',
    title: 'Team Sync',
    start: new Date('2024-01-03T14:00'),  // Wednesday
    end: new Date('2024-01-03T15:00'),
    recurring: true,
    recurrenceRule: 'FREQ=WEEKLY;INTERVAL=1'
});
```

Monthly report due on the 15th:

```javascript
calendar.addEvent({
    id: 'monthly-report',
    title: 'Report Due',
    start: new Date('2024-01-15'),
    allDay: true,
    recurring: true,
    recurrenceRule: 'FREQ=MONTHLY;BYMONTHDAY=15'
});
```

## Working with Timezones

```javascript
// Create calendar in specific timezone
const calendar = new Calendar({
    timezone: 'America/New_York'
});

// Add event in different timezone
calendar.addEvent({
    id: 'global-meeting',
    title: 'Global All-Hands',
    start: new Date('2024-12-26T09:00'),
    end: new Date('2024-12-26T10:00'),
    timezone: 'Europe/London'  // 9am London time
});

// Users in New York will see it at 4am
// Users in Los Angeles will see it at 1am
```

## Filtering Events

```javascript
// Get events for specific date
const todayEvents = calendar.getEventsForDate(new Date());

// Get events in date range
const weekEvents = calendar.getEventsInRange(
    new Date('2024-12-23'),
    new Date('2024-12-29')
);

// Query with filters
const workEvents = calendar.queryEvents({
    categories: ['work'],
    start: new Date('2024-12-01'),
    end: new Date('2024-12-31')
});
```

## Checking Conflicts

```javascript
const newEvent = {
    id: 'new-meeting',
    title: 'Planning Session',
    start: new Date('2024-12-26T14:00'),
    end: new Date('2024-12-26T15:00')
};

// Check if this conflicts with existing events
const conflicts = calendar.checkConflicts(newEvent);

if (conflicts.length > 0) {
    console.log('This time slot is already booked!');
    conflicts.forEach(conflict => {
        console.log(`Conflicts with: ${conflict.event.title}`);
    });
}
```

## Event Categories

Organize events by type:

```javascript
calendar.addEvent({
    id: 'doc-apt',
    title: 'Doctor Appointment',
    start: new Date('2024-12-27T10:00'),
    categories: ['personal', 'health']
});

calendar.addEvent({
    id: 'client-call',
    title: 'Client Call',
    start: new Date('2024-12-27T14:00'),
    categories: ['work', 'urgent']
});

// Filter by category
const workEvents = calendar.queryEvents({
    categories: ['work']
});
```

## Attendees

Track who's invited:

```javascript
calendar.addEvent({
    id: 'planning-meeting',
    title: 'Q1 Planning',
    start: new Date('2024-12-28T10:00'),
    end: new Date('2024-12-28T12:00'),
    attendees: [
        { name: 'John Smith', email: 'john@company.com', responseStatus: 'accepted' },
        { name: 'Jane Doe', email: 'jane@company.com', responseStatus: 'tentative' },
        { name: 'Conference Room A', email: 'room-a@company.com', isResource: true }
    ]
});

// Check attendee availability
const conflicts = calendar.checkAttendeeAvailability(
    'john@company.com',
    new Date('2024-12-28T10:00'),
    new Date('2024-12-28T11:00')
);
```

## Listening for Changes

React to calendar changes:

```javascript
// Listen for any event changes
calendar.on('eventChange', (change) => {
    console.log('Event changed:', change);
    // Re-render your UI
});

// Listen for navigation
calendar.on('navigate', (nav) => {
    console.log('Navigated to:', nav.date);
    // Update your UI
});

// Remove listener
calendar.off('eventChange', myHandler);
```

## Performance Tips

### Batch Operations

When adding many events, use batch mode:

```javascript
// Slow way (triggers update for each event)
events.forEach(event => calendar.addEvent(event));

// Fast way (one update at the end)
calendar.startBatch();
events.forEach(event => calendar.addEvent(event));
calendar.endBatch();
```

### Lazy Loading

For large datasets:

```javascript
const calendar = new Calendar({
    lazyLoad: true,
    loadRange: 90  // Only load 90 days of events
});

// Load more as needed
calendar.loadDateRange(startDate, endDate);
```

## Error Handling

The calendar validates everything:

```javascript
try {
    calendar.addEvent({
        title: 'Invalid Event'  // Missing required fields
    });
} catch (error) {
    console.error('Invalid event:', error.message);
    // "Event must have an id"
}

try {
    calendar.addEvent({
        id: 'backwards',
        title: 'Backwards Event',
        start: new Date('2024-12-26T15:00'),
        end: new Date('2024-12-26T14:00')  // End before start
    });
} catch (error) {
    console.error('Invalid dates:', error.message);
    // "Event end time cannot be before start time"
}
```

## Real World Example

Here's a more complete example showing common patterns:

```javascript
class CalendarManager {
    constructor() {
        this.calendar = new Calendar({
            view: 'month',
            timezone: 'America/Los_Angeles'
        });

        this.setupEventListeners();
        this.loadEvents();
    }

    setupEventListeners() {
        this.calendar.on('eventChange', () => this.render());
        this.calendar.on('navigate', () => this.render());
    }

    async loadEvents() {
        // Load from your data source
        const events = await fetchEventsFromAPI();

        this.calendar.startBatch();
        events.forEach(event => {
            this.calendar.addEvent({
                id: event.Id,
                title: event.Subject,
                start: new Date(event.StartDateTime),
                end: new Date(event.EndDateTime),
                location: event.Location,
                description: event.Description
            });
        });
        this.calendar.endBatch();

        this.render();
    }

    render() {
        const view = this.calendar.getView();
        const data = this.calendar.getViewData();

        // Update your UI
        this.updateCalendarUI(data);
    }

    handleEventClick(eventId) {
        const event = this.calendar.getEvent(eventId);
        this.showEventDetails(event);
    }

    handleDateClick(date) {
        // Create new event
        const newEvent = {
            id: generateId(),
            title: 'New Event',
            start: date,
            end: new Date(date.getTime() + 3600000) // 1 hour later
        };

        this.calendar.addEvent(newEvent);
        this.editEvent(newEvent.id);
    }
}
```

## Next Steps

Now you know the basics. Check out:
- [[Advanced Features]] for complex scenarios
- [[Salesforce Integration]] for LWC specifics
- [[Performance Optimization]] for large calendars
- [[API Reference]] for all available methods