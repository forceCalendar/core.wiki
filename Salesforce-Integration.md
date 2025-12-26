# Salesforce Integration

Getting the calendar working in your Salesforce org. Real examples, real code.

## Quick Setup

### Step 1: Copy the Core

Get the core engine into your Salesforce project:

```bash
# Clone the repo
git clone https://github.com/thedhanawada/lightning-calendar-core.git

# Copy core to your LWC
cp -r lightning-calendar-core/core force-app/main/default/lwc/calendarEngine/
```

### Step 2: Create Your LWC

Create a new Lightning Web Component:

```
force-app/main/default/lwc/
└── myCalendar/
    ├── myCalendar.js
    ├── myCalendar.html
    ├── myCalendar.js-meta.xml
    └── calendarEngine/     ← The core you copied
        └── ... all core files
```

### Step 3: Basic Implementation

**myCalendar.js:**

```javascript
import { LightningElement, wire } from 'lwc';
import { Calendar } from './calendarEngine/index.js';
import getEvents from '@salesforce/apex/CalendarController.getEvents';

export default class MyCalendar extends LightningElement {
    calendar;
    monthData;

    connectedCallback() {
        // Initialize calendar
        this.calendar = new Calendar({
            view: 'month',
            timezone: 'America/Los_Angeles'
        });
    }

    @wire(getEvents)
    loadEvents({ data, error }) {
        if (data) {
            // Convert Salesforce events to calendar format
            const events = data.map(evt => ({
                id: evt.Id,
                title: evt.Subject,
                start: new Date(evt.StartDateTime),
                end: new Date(evt.EndDateTime),
                location: evt.Location,
                description: evt.Description
            }));

            // Add to calendar
            this.calendar.addEvents(events);

            // Get view data for rendering
            this.monthData = this.calendar.getMonthView();
        }
    }

    handlePreviousMonth() {
        this.calendar.previous();
        this.monthData = this.calendar.getMonthView();
    }

    handleNextMonth() {
        this.calendar.next();
        this.monthData = this.calendar.getMonthView();
    }
}
```

**myCalendar.html:**

```html
<template>
    <lightning-card title="Calendar">
        <div class="slds-grid slds-gutters">
            <div class="slds-col">
                <lightning-button
                    label="Previous"
                    onclick={handlePreviousMonth}>
                </lightning-button>
            </div>
            <div class="slds-col">
                <lightning-button
                    label="Next"
                    onclick={handleNextMonth}>
                </lightning-button>
            </div>
        </div>

        <div class="calendar-grid">
            <template for:each={monthData.weeks} for:item="week">
                <div key={week.weekNumber} class="week-row">
                    <template for:each={week.days} for:item="day">
                        <div key={day.date} class="day-cell">
                            <div class="day-number">{day.dayOfMonth}</div>
                            <template for:each={day.events} for:item="event">
                                <div key={event.id} class="event">
                                    {event.title}
                                </div>
                            </template>
                        </div>
                    </template>
                </div>
            </template>
        </div>
    </lightning-card>
</template>
```

## Working with Salesforce Data

### Apex Controller

**CalendarController.cls:**

```apex
public with sharing class CalendarController {
    @AuraEnabled(cacheable=true)
    public static List<Event> getEvents() {
        return [
            SELECT Id, Subject, StartDateTime, EndDateTime,
                   Location, Description, IsAllDayEvent
            FROM Event
            WHERE StartDateTime >= :Date.today().addDays(-30)
            AND StartDateTime <= :Date.today().addDays(90)
            ORDER BY StartDateTime
        ];
    }

    @AuraEnabled
    public static Event saveEvent(String eventJson) {
        Map<String, Object> eventData = (Map<String, Object>) JSON.deserializeUntyped(eventJson);

        Event evt = new Event();
        evt.Subject = (String) eventData.get('title');
        evt.StartDateTime = DateTime.valueOf((String) eventData.get('start'));
        evt.EndDateTime = DateTime.valueOf((String) eventData.get('end'));
        evt.Location = (String) eventData.get('location');

        insert evt;
        return evt;
    }

    @AuraEnabled
    public static void deleteEvent(Id eventId) {
        delete [SELECT Id FROM Event WHERE Id = :eventId];
    }
}
```

### Handling Different Objects

Working with custom objects:

```javascript
// If using custom object (Meeting__c)
@wire(getMeetings)
loadMeetings({ data, error }) {
    if (data) {
        const events = data.map(meeting => ({
            id: meeting.Id,
            title: meeting.Name,
            start: new Date(meeting.Start_Time__c),
            end: new Date(meeting.End_Time__c),
            attendees: meeting.Attendees__r?.map(att => ({
                name: att.Name,
                email: att.Email__c
            }))
        }));

        this.calendar.addEvents(events);
    }
}
```

Working with Tasks:

```javascript
// Tasks as calendar events
const taskEvents = tasks.map(task => ({
    id: task.Id,
    title: task.Subject,
    start: new Date(task.ActivityDate),
    allDay: true,
    categories: ['task'],
    color: task.IsClosed ? '#4CAF50' : '#FF9800'
}));
```

## User Timezone Handling

Salesforce stores everything in UTC. Handle user timezones properly:

```javascript
import userId from '@salesforce/user/Id';
import timeZone from '@salesforce/i18n/timeZone';

connectedCallback() {
    // Use Salesforce user's timezone
    this.calendar = new Calendar({
        timezone: timeZone  // e.g., 'America/New_York'
    });
}
```

## Creating Events

Let users create events:

```javascript
handleCreateEvent(date) {
    // Open modal or form
    this.newEvent = {
        title: '',
        start: date,
        end: new Date(date.getTime() + 3600000)
    };
    this.showCreateModal = true;
}

async handleSaveNewEvent() {
    try {
        // Save to Salesforce
        const savedEvent = await saveEvent({
            eventJson: JSON.stringify(this.newEvent)
        });

        // Add to calendar
        this.calendar.addEvent({
            id: savedEvent.Id,
            ...this.newEvent
        });

        // Refresh view
        this.monthData = this.calendar.getMonthView();
        this.showCreateModal = false;

    } catch (error) {
        console.error('Error saving event:', error);
    }
}
```

## Event Click Handling

Navigate to record pages:

```javascript
import { NavigationMixin } from 'lightning/navigation';

export default class MyCalendar extends NavigationMixin(LightningElement) {

    handleEventClick(event) {
        const eventId = event.detail.eventId;

        // Navigate to record page
        this[NavigationMixin.Navigate]({
            type: 'standard__recordPage',
            attributes: {
                recordId: eventId,
                objectApiName: 'Event',
                actionName: 'view'
            }
        });
    }
}
```

## Permission Handling

Check user permissions:

```javascript
import hasViewPermission from '@salesforce/userPermission/ViewAllEvents';
import hasEditPermission from '@salesforce/userPermission/EditEvents';

connectedCallback() {
    this.canView = hasViewPermission;
    this.canEdit = hasEditPermission;

    if (!this.canView) {
        this.showError('You do not have permission to view events');
        return;
    }
}
```

## Real-Time Updates

Use Platform Events or Push Topics:

```javascript
import { subscribe, unsubscribe } from 'lightning/empApi';

connectedCallback() {
    // Subscribe to event changes
    this.subscription = subscribe('/event/Calendar_Update__e', -1, (message) => {
        // Refresh calendar when events change
        this.refreshCalendar();
    });
}

disconnectedCallback() {
    unsubscribe(this.subscription);
}
```

## Mobile Optimization

Make it work on Salesforce mobile:

```javascript
import FORM_FACTOR from '@salesforce/client/formFactor';

connectedCallback() {
    const isMobile = FORM_FACTOR === 'Small';

    this.calendar = new Calendar({
        view: isMobile ? 'day' : 'month',  // Day view on mobile
        swipeEnabled: isMobile  // Enable swipe navigation
    });
}
```

## Performance in Salesforce

### Limit Queries

Don't fetch too many events:

```apex
// Good: Limit date range
WHERE StartDateTime >= :Date.today().addDays(-30)
AND StartDateTime <= :Date.today().addDays(90)
LIMIT 500

// Bad: Fetching everything
SELECT * FROM Event  // Don't do this
```

### Use Caching

```javascript
import { refreshApex } from '@salesforce/apex';

@wire(getEvents, { month: '$currentMonth' })
wiredEvents;

handleRefresh() {
    // Refresh from server
    refreshApex(this.wiredEvents);
}
```

### Lazy Load

Load events as needed:

```javascript
handleViewChange() {
    const view = this.calendar.getView();
    const dateRange = this.calendar.getCurrentDateRange();

    // Only load events for current view
    loadEventsForRange({
        startDate: dateRange.start,
        endDate: dateRange.end
    });
}
```

## Common Patterns

### Resource Scheduling

Schedule conference rooms:

```javascript
// Load rooms as special events
const rooms = await getRooms();
rooms.forEach(room => {
    this.calendar.addResource({
        id: room.Id,
        title: room.Name,
        type: 'room',
        capacity: room.Capacity__c
    });
});

// Check room availability
const conflicts = this.calendar.checkResourceConflicts(
    roomId,
    startTime,
    endTime
);
```

### Color Coding

Visual organization:

```javascript
const eventColors = {
    'Meeting': '#1589EE',      // Salesforce blue
    'Call': '#4BC076',         // Green
    'Task': '#FF9A3C',         // Orange
    'Deadline': '#E4002B'      // Red
};

events.forEach(event => {
    event.color = eventColors[event.Type] || '#706E6B';
    this.calendar.addEvent(event);
});
```

### Filtering

Let users filter events:

```javascript
handleFilterChange(event) {
    const filterType = event.detail.value;

    // Use calendar's built-in filtering
    this.calendar.setFilter({
        categories: filterType === 'all' ? [] : [filterType]
    });

    // Re-render
    this.monthData = this.calendar.getMonthView();
}
```

## Deployment Checklist

Before going to production:

- [ ] Test with large datasets (1000+ events)
- [ ] Verify timezone handling for global users
- [ ] Check mobile responsiveness
- [ ] Add error handling for Apex failures
- [ ] Implement proper permission checks
- [ ] Add loading states
- [ ] Test in different browsers
- [ ] Verify Locker Service compatibility
- [ ] Add unit tests
- [ ] Document for other developers

## Troubleshooting

**"Cannot read property of undefined"**
- Make sure calendar is initialized before using
- Check that event data is properly formatted

**Events not showing**
- Verify dates are valid JavaScript Date objects
- Check timezone settings
- Look at browser console for errors

**Performance issues**
- Reduce number of events fetched
- Enable caching
- Use batch operations for bulk updates

**Locker Service errors**
- Ensure no external dependencies
- Check for eval or Function constructor usage
- Verify all code is ES6 compliant

## Next Steps

- [[Advanced Features]] - Recurring events, conflict detection
- [[Performance Optimization]] - Handle thousands of events
- [[Custom Styling]] - Match your org's branding