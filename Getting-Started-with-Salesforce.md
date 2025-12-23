# Getting Started with Salesforce

This is a calendar component you can add to your Salesforce org. It shows your events, meetings, and tasks in a calendar view.

## What You're Getting

A Lightning Web Component (LWC) that displays calendars. You can:

- View your Salesforce Events and Tasks in calendar format
- Switch between month, week, and day views
- See conflicts when meetings overlap
- Handle multiple timezones (useful for global teams)
- Add it to any Lightning page in your org

## What This Isn't

This isn't a standalone app. It's a component you add to your existing Salesforce pages - like Record Pages, Home Pages, or App Pages.

You need someone with admin access or a developer to install it.

## How It Works

The calendar connects to your Salesforce data:

```
Your Salesforce Events/Tasks
        ↓
Calendar Component reads them
        ↓
Displays them in calendar view
        ↓
You interact with it on the page
```

Changes you make (add event, update time, etc.) save back to Salesforce.

## Installation Options

### Option 1: Deploy from GitHub (Recommended)

Your admin or developer needs to:

1. Install Salesforce CLI
2. Connect to your org
3. Run the deployment command:
   ```bash
   npm run deploy:lwc
   ```

The component installs into your org.

### Option 2: Manual Deploy

1. Download the LWC files from GitHub
2. Upload to Salesforce via Setup → Custom Code → Lightning Components
3. Deploy to your org

## Adding to a Page

Once installed, your admin can add it to any Lightning page:

1. Edit the page in Lightning App Builder
2. Find "Lightning Calendar" in the component list
3. Drag it onto the page
4. Configure which events to show (all events, specific record types, etc.)
5. Save and activate the page

## Configuration

The component has settings you can adjust:

- **Data Source:** Which Salesforce objects to pull from (Events, Tasks, custom objects)
- **Default View:** Month, week, or day
- **Timezone:** Set the display timezone
- **Business Hours:** Define working hours for your org
- **Filters:** Show only certain types of events

Your admin configures these in the component properties panel.

## What You Can Do With It

### View Events
See all your meetings, tasks, and events in one place. Switch between month view (overview) and day view (details).

### Detect Conflicts
The calendar highlights when you're double-booked. Useful for scheduling coordination.

### Multi-Timezone Support
If your team spans timezones, the calendar converts event times to your local timezone automatically.

### Connect to Salesforce Data
Works with standard Salesforce Events and Tasks. Can also connect to custom objects (Appointments, Bookings, etc.) with some setup.

## Common Use Cases

**Sales Teams:** View all your customer meetings and follow-up tasks in calendar format.

**Support Teams:** See case-related appointments and scheduled callbacks.

**Resource Management:** Track room bookings, equipment reservations, or staff schedules.

**Project Teams:** View project milestones and deadlines on a timeline.

## What You Need

- Salesforce Lightning Experience (doesn't work in Salesforce Classic)
- Events or Tasks in Salesforce to display
- Admin or developer to install the component
- Lightning pages to add it to (Home, Record, App pages)

## Limitations

- Read-only in initial version (view events, can't drag-and-drop to reschedule yet)
- Requires Lightning Experience (not Classic)
- Performance optimized for hundreds of events, not tens of thousands
- Works with standard Event/Task objects, custom object support requires configuration

## Getting Help

If something doesn't work:

1. Check that the component is properly installed
2. Verify you have access to the Events/Tasks you're trying to view
3. Make sure you're using Lightning Experience, not Classic
4. Check Salesforce debug logs for errors

For bugs or feature requests, open an issue on GitHub.

## Next Steps After Installation

1. Add the component to a test page first
2. Configure it to show a small dataset
3. Test the different views (month, week, day)
4. Once it works, add it to production pages
5. Train your users on how to read the calendar

The component is ready to use out of the box. No complex setup required.
