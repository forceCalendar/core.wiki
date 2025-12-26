# API Reference

Complete reference for all calendar methods and options.

## Calendar Constructor

```javascript
new Calendar(config)
```

### Config Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `view` | string | 'month' | Initial view ('month', 'week', 'day', 'list') |
| `date` | Date | new Date() | Initial date to display |
| `timezone` | string | System timezone | IANA timezone identifier |
| `weekStartsOn` | number | 0 | Day week starts (0=Sunday, 1=Monday...) |
| `locale` | string | 'en-US' | Locale for date formatting |
| `showWeekNumbers` | boolean | false | Show week numbers in month view |
| `showWeekends` | boolean | true | Include weekends in views |
| `businessHours` | object | { start: '09:00', end: '17:00' } | Business hours for day view |
| `fixedWeekCount` | boolean | true | Always show 6 weeks in month view |

### Example

```javascript
const calendar = new Calendar({
    view: 'week',
    date: new Date('2024-12-26'),
    timezone: 'America/New_York',
    weekStartsOn: 1,  // Monday
    showWeekNumbers: true
});
```

## Event Methods

### addEvent(eventData)

Add a single event to the calendar.

```javascript
calendar.addEvent({
    id: 'evt-123',           // Required
    title: 'Meeting',         // Required
    start: Date,              // Required
    end: Date,                // Optional
    allDay: boolean,          // Optional
    location: string,         // Optional
    description: string,      // Optional
    categories: string[],     // Optional
    color: string,            // Optional
    timezone: string,         // Optional
    recurring: boolean,       // Optional
    recurrenceRule: string,   // Optional (if recurring)
    attendees: array,         // Optional
    reminders: array          // Optional
});
```

Returns: Event object

### addEvents(eventsArray)

Add multiple events at once.

```javascript
calendar.addEvents([
    { id: '1', title: 'Event 1', start: Date },
    { id: '2', title: 'Event 2', start: Date }
]);
```

Returns: Array of Event objects

### updateEvent(eventId, updates)

Update an existing event.

```javascript
calendar.updateEvent('evt-123', {
    title: 'Updated Title',
    start: new Date('2024-12-27T10:00')
});
```

Returns: Updated Event object

### removeEvent(eventId)

Remove an event by ID.

```javascript
calendar.removeEvent('evt-123');
```

Returns: boolean (true if removed)

### getEvent(eventId)

Get a single event by ID.

```javascript
const event = calendar.getEvent('evt-123');
```

Returns: Event object or null

### clearEvents()

Remove all events.

```javascript
calendar.clearEvents();
```

## View Methods

### getMonthView(date?)

Get month view data.

```javascript
const monthData = calendar.getMonthView();
// Or for specific month
const january = calendar.getMonthView(new Date('2024-01-15'));
```

Returns:
```javascript
{
    type: 'month',
    year: number,
    month: number,  // 0-indexed
    weeks: [{
        weekNumber: number,
        days: [{
            date: Date,
            dayOfMonth: number,
            isCurrentMonth: boolean,
            isToday: boolean,
            isWeekend: boolean,
            events: Event[]
        }]
    }]
}
```

### getWeekView(date?)

Get week view data.

```javascript
const weekData = calendar.getWeekView();
```

Returns:
```javascript
{
    type: 'week',
    weekNumber: number,
    year: number,
    startDate: Date,
    endDate: Date,
    days: [{
        date: Date,
        dayOfWeek: number,
        isToday: boolean,
        isWeekend: boolean,
        hours: [{
            hour: number,
            events: Event[]
        }]
    }]
}
```

### getDayView(date?)

Get day view data.

```javascript
const dayData = calendar.getDayView();
```

Returns:
```javascript
{
    type: 'day',
    date: Date,
    dayOfWeek: number,
    isToday: boolean,
    isWeekend: boolean,
    hours: [{
        hour: number,
        time: string,  // "09:00"
        isBusinessHour: boolean,
        events: Event[]
    }]
}
```

### getListView(startDate, endDate)

Get list view of events.

```javascript
const listData = calendar.getListView(
    new Date('2024-12-01'),
    new Date('2024-12-31')
);
```

Returns:
```javascript
{
    type: 'list',
    startDate: Date,
    endDate: Date,
    groups: [{
        date: Date,
        events: Event[]
    }]
}
```

## Navigation Methods

### next()

Navigate to next period (based on current view).

```javascript
calendar.next();
```

### previous()

Navigate to previous period.

```javascript
calendar.previous();
```

### today()

Navigate to today.

```javascript
calendar.today();
```

### goToDate(date)

Navigate to specific date.

```javascript
calendar.goToDate(new Date('2025-01-15'));
```

### setView(viewType)

Change calendar view.

```javascript
calendar.setView('week');  // 'month', 'week', 'day', 'list'
```

### getView()

Get current view type.

```javascript
const currentView = calendar.getView();  // Returns: 'month'
```

### getCurrentDate()

Get currently displayed date.

```javascript
const date = calendar.getCurrentDate();
```

## Query Methods

### getEventsForDate(date, timezone?)

Get all events on a specific date.

```javascript
const events = calendar.getEventsForDate(new Date('2024-12-26'));
```

Returns: Array of Event objects

### getEventsInRange(startDate, endDate)

Get events in date range.

```javascript
const events = calendar.getEventsInRange(
    new Date('2024-12-01'),
    new Date('2024-12-31')
);
```

Returns: Array of Event objects

### queryEvents(filters)

Query events with filters.

```javascript
const events = calendar.queryEvents({
    start: Date,           // Optional
    end: Date,             // Optional
    categories: string[],  // Optional
    status: string,        // Optional
    hasAttendees: boolean, // Optional
    allDay: boolean,       // Optional
    recurring: boolean     // Optional
});
```

Returns: Array of Event objects

## Conflict Detection

### checkConflicts(event, options?)

Check if event conflicts with existing events.

```javascript
const conflicts = calendar.checkConflicts({
    start: new Date('2024-12-26T14:00'),
    end: new Date('2024-12-26T15:00')
}, {
    checkAttendees: true,
    checkResources: true,
    bufferMinutes: 15
});
```

Returns:
```javascript
[{
    type: 'time' | 'attendee' | 'resource',
    event: Event,
    severity: 'error' | 'warning'
}]
```

### checkAttendeeAvailability(email, start, end)

Check if attendee is available.

```javascript
const isAvailable = calendar.checkAttendeeAvailability(
    'john@example.com',
    new Date('2024-12-26T14:00'),
    new Date('2024-12-26T15:00')
);
```

Returns: boolean

### getFreePeriods(start, end, duration, options?)

Find free time slots.

```javascript
const freeSlots = calendar.getFreePeriods(
    new Date('2024-12-26'),
    new Date('2024-12-27'),
    60,  // 60 minutes needed
    {
        businessHoursOnly: true,
        excludeWeekends: true
    }
);
```

Returns: Array of { start: Date, end: Date }

## State Methods

### getState()

Get current calendar state.

```javascript
const state = calendar.getState();
```

Returns:
```javascript
{
    view: string,
    currentDate: Date,
    selectedEventId: string,
    selectedDate: Date,
    filters: object,
    timezone: string,
    locale: string
}
```

### setState(updates)

Update calendar state.

```javascript
calendar.setState({
    selectedEventId: 'evt-123',
    filters: {
        categories: ['work']
    }
});
```

## Event Listeners

### on(eventName, handler)

Listen for calendar events.

```javascript
calendar.on('eventAdd', (data) => {
    console.log('Event added:', data.event);
});

calendar.on('navigate', (data) => {
    console.log('Navigated to:', data.date);
});
```

Available events:
- `eventAdd` - Event added
- `eventUpdate` - Event updated
- `eventRemove` - Event removed
- `eventsSet` - All events replaced
- `navigate` - Navigation occurred
- `viewChange` - View type changed
- `stateChange` - State updated

### off(eventName, handler)

Remove event listener.

```javascript
calendar.off('eventAdd', myHandler);
```

## Performance Methods

### startBatch()

Start batch operation mode.

```javascript
calendar.startBatch();
// Add many events...
calendar.endBatch();
```

### endBatch()

End batch mode and trigger updates.

```javascript
calendar.endBatch();
```

### clearCache()

Clear internal caches.

```javascript
calendar.clearCache();
```

### getMetrics()

Get performance metrics.

```javascript
const metrics = calendar.getMetrics();
```

Returns:
```javascript
{
    eventCount: number,
    cacheHitRate: number,
    averageQueryTime: number,
    memoryUsage: object
}
```

## Timezone Methods

### setTimezone(timezone)

Change calendar timezone.

```javascript
calendar.setTimezone('Europe/London');
```

### getTimezone()

Get current timezone.

```javascript
const tz = calendar.getTimezone();  // Returns: 'America/New_York'
```

### convertEventTime(eventId, timezone)

Get event times in different timezone.

```javascript
const londonTimes = calendar.convertEventTime('evt-123', 'Europe/London');
```

Returns: { start: Date, end: Date }

## Utility Methods

### export(format)

Export calendar data.

```javascript
const icsData = calendar.export('ics');  // iCalendar format
const jsonData = calendar.export('json');
```

### import(data, format)

Import calendar data.

```javascript
calendar.import(icsData, 'ics');
calendar.import(jsonData, 'json');
```

### destroy()

Clean up calendar instance.

```javascript
calendar.destroy();
```

## Event Object Structure

Complete Event object properties:

```javascript
{
    // Required
    id: string,
    title: string,
    start: Date,

    // Optional
    end: Date,
    allDay: boolean,
    timezone: string,

    // Display
    color: string,
    backgroundColor: string,
    borderColor: string,
    textColor: string,

    // Details
    location: string,
    description: string,
    url: string,

    // Organization
    categories: string[],
    status: 'confirmed' | 'tentative' | 'cancelled',
    visibility: 'public' | 'private' | 'confidential',

    // Recurrence
    recurring: boolean,
    recurrenceRule: string,
    recurrenceId: string,
    exceptionDates: Date[],

    // Attendees
    organizer: {
        name: string,
        email: string
    },
    attendees: [{
        name: string,
        email: string,
        responseStatus: 'accepted' | 'tentative' | 'declined' | 'needsAction',
        isOrganizer: boolean,
        isResource: boolean,
        isOptional: boolean
    }],

    // Reminders
    reminders: [{
        method: 'popup' | 'email' | 'sms',
        minutesBefore: number
    }],

    // Conference
    conferenceData: {
        type: string,  // 'zoom', 'teams', 'meet'
        url: string,
        conferenceId: string,
        notes: string
    },

    // Metadata
    created: Date,
    updated: Date,
    etag: string,
    attachments: [{
        fileName: string,
        fileUrl: string,
        mimeType: string,
        size: number
    }],

    // Custom fields
    customFields: object
}
```

## Error Codes

Common errors thrown by the calendar:

| Code | Message | Cause |
|------|---------|-------|
| `INVALID_EVENT` | "Event must have an id" | Missing required field |
| `DUPLICATE_ID` | "Event with id already exists" | Duplicate event ID |
| `INVALID_DATE` | "Invalid date format" | Malformed date |
| `DATE_ORDER` | "End time before start time" | Invalid date range |
| `INVALID_TIMEZONE` | "Unknown timezone" | Invalid IANA timezone |
| `INVALID_RRULE` | "Invalid recurrence rule" | Malformed RRULE |
| `NOT_FOUND` | "Event not found" | Event ID doesn't exist |