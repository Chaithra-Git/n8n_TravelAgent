# ✈️ Travel Planner Email Agent – n8n Workflow

This n8n workflow helps convert structured travel requests into an attractive HTML email itinerary. It extracts travel information from chat input, formats it into structured JSON, and sends a personalized travel email via your preferred email provider (like Gmail or Outlook).

---

## 📌 Features

- Accepts user travel input (via Chat Trigger)
- Converts JSON to structured travel data
- Generates a formatted HTML itinerary
- Sends the email with subject and HTML body
- Can include Flights, Resorts, and Activities

---

## ⚙️ Workflow Overview

### 🔁 Trigger
**Chat Trigger** node receives a message like:
```json
{
  "origin": "Seattle",
  "destination": "Chicago",
  "departure_date": "July 10",
  "arrival_date": "July 15",
  "travelers": "1",
  "email": "youremail@gmail.com"
}
