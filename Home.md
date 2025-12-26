# Lightning Calendar Core

Think of this as the brain of a calendar - it handles all the thinking but doesn't do any drawing.

## The Problem

You're building a calendar in Salesforce. Maybe for scheduling meetings, tracking project deadlines, or showing field service appointments. You quickly discover:

- FullCalendar doesn't work in Lightning (Locker Service blocks it)
- Building date logic from scratch is surprisingly hard
- Timezones are a nightmare
- Recurring events are even worse
- Conflict detection gets complicated fast

So you either spend weeks building your own calendar engine, or you use this one.

## What This Actually Is

It's JavaScript code that handles the hard parts of calendars:

```javascript
// You give it events
calendar.addEvent({
  title: "Team Meeting",
  start: new Date("2024-12-26T14:00:00"),
  end: new Date("2024-12-26T15:00:00")
});

// It gives you back organized data
const december = calendar.getMonthView();
// Returns which events go on which days,
// handles month boundaries, figures out positioning
```

That's it. No HTML. No CSS. No UI components. Just the logic.

## Why It Works in Salesforce

Most JavaScript libraries break in Salesforce because Locker Service is paranoid about security. It blocks:
- External dependencies (no npm packages)
- DOM manipulation (no direct HTML access)
- Dynamic code (no eval, no new Function)

This engine was written to avoid all those things. Pure JavaScript, no tricks, no dependencies.

## The Mental Model

Think of it like a spreadsheet engine:
- Excel's engine knows how to calculate formulas, sort data, handle dates
- But it doesn't draw the cells or buttons
- That's separate

Same here:
- The core knows how to organize events, handle dates, detect conflicts
- Your Lightning component draws the calendar
- They're separate

## Quick Example

Here's what using it looks like in a real LWC:

```javascript
import { Calendar } from 'c/calendarCore';

export default class MyCalendar extends LightningElement {
    calendar = new Calendar({
        view: 'month',
        timezone: 'America/New_York'
    });

    connectedCallback() {
        // Load your Salesforce events
        this.calendar.addEvents(this.salesforceEvents);

        // Get the data for rendering
        this.monthData = this.calendar.getMonthView();
        // Returns organized weeks and days with events positioned
    }

    handleNextMonth() {
        this.calendar.next();
        this.monthData = this.calendar.getMonthView();
        // Re-render your template
    }
}
```

## Main Features

**Event Management**
- Add, update, delete events
- Recurring events (daily, weekly, monthly, yearly)
- All-day events
- Multi-day events

**Smart Calculations**
- Figures out which events appear on which day
- Handles events that span multiple days
- Deals with month boundaries (those grayed-out days)
- Positions events so they don't overlap visually

**Timezone Support**
- Store events in any timezone
- Display them in user's timezone
- Handles daylight saving time automatically
- Critical for global Salesforce orgs

**Conflict Detection**
- Finds double-booked time slots
- Checks attendee availability
- Resource conflict checking (rooms, equipment)

**Performance**
- Handles thousands of events smoothly
- Caching for repeated queries
- Batch operations for bulk updates

## What You Build

You still need to build the UI. This could be:
- Lightning Web Components (most common)
- Aura Components (legacy but works)
- Visualforce pages (if you're stuck there)
- Even a mobile app using JSforce

The engine doesn't care. It just gives you the data.

## Getting Started

Check out:
- [[How the Core Works]] - Understanding the internals
- [[Basic Usage]] - Your first calendar
- [[Salesforce Integration]] - Connecting to your org's data
- [[API Reference]] - All the methods and options

## The Bottom Line

If you need a calendar in Salesforce and don't want to spend weeks writing date logic, use this. It handles the hard parts so you can focus on making it look good and connecting it to your data.