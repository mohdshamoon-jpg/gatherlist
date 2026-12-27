# Gatherlist

A shared signup-list web app for club trips and events. Organizers create lists with optional capacity limits and can delete a cancelled list after confirming. Members can add their name and what they are bringing or doing. Confirmed spots stay within capacity, and the oldest waitlisted member is promoted when a spot opens.

## Run locally

From this folder, run:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The prototype stores lists in the current browser and updates other tabs in the same browser profile. It does not yet synchronize across different devices.

## Demo the waitlist

Create a list with one spot, join it with your name, then use **Add demo member** from the list page. The second entry goes onto the waitlist. Leave the list to show the next person being promoted.

## Export

Export downloads numbered WhatsApp-ready text or CSV. The PDF option opens a print window; choose **Save as PDF** in the browser print dialog.
