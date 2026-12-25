# QueueLess

**Wait anywhere. Arrive on time.** A live queue and appointment system for clinics, built with the MERN stack.

**Live app:** https://queueless-gsnn.onrender.com  
The free server sleeps when unused, so the first visit can take about a minute.

## The problem

Patients sit in crowded waiting rooms without knowing when their turn will come. QueueLess lets them join a queue or book a slot, then follow their turn on their phone.

## Features

**Patients**
- Join a doctor's queue or book a 15-minute appointment slot
- See their token, position and estimated wait, updated live
- Get browser alerts while the page is open
- Open the app by scanning a QR code
- Ask the assistant, with suggested questions

**Staff**
- PIN-protected queue management for each doctor
- Call next, mark done or mark no-show
- See the current patient's reason for visit

**AI and machine learning**
- A linear regression model estimates visit duration
- Google Gemini answers queue questions and summarises visit reasons

## Tech stack

| Part | Technology |
|---|---|
| Front end | React, Vite, CSS |
| Back end | Node.js, Express |
| Database | MongoDB Atlas, Mongoose |
| Live updates | Socket.IO |
| Hosting | Render |

## How it works

- **Unique tokens:** an atomic MongoDB counter gives each patient a different number.
- **No double booking:** a unique index allows one active booking per doctor, date and time.
- **Live updates:** the server sends an event, and open pages fetch the latest data.
- **Wait estimate:** the model is used only if it beats a fixed estimate on held-back visits.

## Run locally

Requires Node.js 22.13 or newer and a MongoDB connection string.

```bash
export MONGODB_URI="your-connection-string"
export GEMINI_API_KEY="your-key"   # optional, for AI features
npm install
npm run build
npm run seed                       # adds sample visit data
npm start
```

Patient page: `http://localhost:3000`  
Staff page: `http://localhost:3000/staff`

## Environment variables

| Name | Purpose |
|---|---|
| `MONGODB_URI` | Database connection |
| `GEMINI_API_KEY` | AI assistant and summaries |
| `STAFF_PIN` | Staff sign-in PIN (change the default) |
| `TZ` | Time zone, for example `Asia/Kolkata` |

## Limitations

- This is a learning project. Use made-up patient details only.
- The wait model is trained mostly on sample data, so real-world accuracy is unknown.
- Staff share one PIN, and alerts need the page to be open.

## Future improvements

- Separate staff and admin logins
- SMS or push notifications
- Training on real visit durations

*Built with AI assistance, then run, tested and deployed by me.*
