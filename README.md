# Smart Task and Calendar Management Automation System Using n8n

An automated workflow system built using **n8n** to simplify task management, organize task records, and deliver WhatsApp notifications for newly created Google Calendar events.

## Project Overview

The **Smart Task and Calendar Management Automation System** integrates Google Tasks, Google Sheets, Google Calendar, and WhatsApp through n8n workflows.

The system automates two major processes:

1. Retrieves tasks from Google Tasks through the Google Tasks API and stores task information in Google Sheets.
2. Detects newly created Google Calendar events and automatically sends WhatsApp notifications containing event details.

The primary objective is to reduce manual effort, improve task organization, and ensure users stay informed about their scheduled events.

## Project Objectives

- Automate task retrieval using the Google Tasks API.
- Store retrieved task information in Google Sheets.
- Monitor newly created Google Calendar events.
- Generate dynamic WhatsApp notifications using calendar event details.
- Reduce repetitive manual activities through workflow automation.
- Improve productivity through integration of multiple cloud services.

## Technologies & Tools Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Google Tasks API | Retrieve task information |
| Google Sheets | Store and organize task records |
| Google Calendar | Detect newly created events |
| WhatsApp | Deliver event notifications |
| HTTP Request | Communicate with external APIs |
| Webhook | Trigger workflow execution |
| Visual Studio Code | Testing and development support |

## Workflow Implementation

### Task 1: Retrieve Google Tasks and Store in Google Sheets

This workflow automatically retrieves task information and stores it in Google Sheets.

**Workflow Steps:**

1. **Webhook Node:** Initiates the workflow when a request containing a user message is received.
2. **HTTP Request Node:** Communicates with the Google Tasks API to retrieve task information.
3. **Google Sheets Node:** Appends the retrieved task information to a Google Sheet as a new row.
4. **Response Handling:** Records relevant task details, including status and response information.

**Expected Output:**

Task records are automatically added to Google Sheets, making them easier to organize, monitor, and track.

### Task 2: WhatsApp Notifications for Google Calendar Events

This workflow automatically sends WhatsApp notifications whenever a new event is created in Google Calendar.

**Workflow Steps:**

1. **Google Calendar Trigger:** Monitors Google Calendar for newly created events.
2. **Event Information Extraction:** Retrieves relevant event details, including the event title and start time.
3. **Message Generation:** Dynamically generates a WhatsApp message using the extracted information.
4. **WhatsApp Integration:** Sends the generated notification through the configured messaging service.

**Example Notification:**

```text
New Event Created

Title: Project Meeting
Time: 3:00 PM
```

**Expected Output:**

Users receive automated WhatsApp notifications about newly created calendar events without manually checking their calendars.

## Challenges Faced

During implementation, several technical challenges were encountered:

### 1. Data Mapping Issues
Mapping the correct data fields between different workflow nodes required careful configuration. Incorrect mappings sometimes resulted in missing or inaccurate information.

### 2. Message Body Configuration
Changes to the webhook response configuration initially caused the workflow to display the previous message instead of the updated message. This required reviewing message mappings and node connections.

### 3. Google Sheets Response Format
Initially, the response column displayed JSON content instead of a simple success message. The workflow was modified to return a clear `success` response after successfully appending data to Google Sheets.

## n8n vs. Selenium

| Feature | n8n | Selenium |
|---|---|---|
| Automation | API-based workflow automation | Browser-based automation |
| Speed | Generally faster with direct API integration | Depends on browser execution |
| Reliability | Less dependent on website UI changes | Can break when website UI changes |
| Complexity | Visual workflow configuration | Requires programming |
| Integration | Connects services through APIs and nodes | Primarily automates browser interactions |

## Project Outcomes

The project demonstrates successful workflow automation and integration across multiple services.

Key outcomes include:

- Automated retrieval of Google Tasks.
- Organized task storage in Google Sheets.
- Automated detection of new Google Calendar events.
- Dynamic WhatsApp notification generation.
- Reduced manual effort in task and event management.
- Improved productivity through interconnected workflows.

## Future Enhancements

Potential improvements include:

- Add scheduled task reminders through WhatsApp.
- Implement overdue task notifications.
- Add task completion tracking.
- Introduce customizable notification templates.
- Develop a centralized dashboard for task and event monitoring.

## Conclusion

This project demonstrates how n8n can be used to automate repetitive tasks and integrate multiple cloud-based services into a unified workflow.

By combining Google Tasks, Google Sheets, Google Calendar, and WhatsApp, the system simplifies task tracking, organizes information, and delivers timely event notifications.

The implementation highlights the practical value of workflow automation in improving productivity, reducing manual effort, and streamlining everyday task management.

## Project Information

- **Project Title:** Smart Task and Calendar Management Automation System Using n8n
- **Project Advisor:** Muhammad Rizwan
- **Presented By:** Hafsa Zahoor
- **Registration Number:** L1F23BSDS0032
- **Department:** Faculty of Information Technology
- **University:** University of Central Punjab

---

*Developed as an academic automation project using n8n.*
