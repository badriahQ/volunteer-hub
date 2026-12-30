# VolunteerHub: Volunteering Platform

A full-stack website where university students can browse, search, and register for volunteer opportunities. The interface is in Arabic, with a right-to-left layout that adapts to phones and tablets.

![Home page](screenshot-home.png)

## Features

- Browse volunteer opportunities as cards
- Search by keyword and filter by category
- View the location, date, hours, and available seats for each opportunity
- Register with a name and email, with checks in the browser and on the server
- Seats update after each registration, and duplicate registrations are blocked
- Live Jeddah weather for outdoor activities, using the Open-Meteo API

![Opportunities page](screenshot-opportunities.png)

## My contribution

This was a team project by four Data Science students at the University of Jeddah for the Web Development course (CEDS 411). I built the opportunity details and registration pages, along with search and filtering, input validation, and the success and error messages.

## Technologies

- **Frontend:** HTML, CSS, Bootstrap 5, JavaScript
- **Backend:** Node.js, Express.js
- **Storage:** JSON files

## API

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/opportunities` | List opportunities, with optional `search` and `category` |
| GET | `/api/opportunities/:id` | Get one opportunity |
| POST | `/api/registrations` | Validate and save a registration |

## How to run

You need [Node.js](https://nodejs.org/).

```bash
npm install
npm start
```

Then open http://localhost:3000

## Security and privacy

- Only a name and an email are collected, and the demo data is fictional.
- Server files, including saved registrations, are not reachable from the browser.
- API text is displayed as plain text, which prevents HTML injection.

## Next steps

- Add user accounts and an admin dashboard
- Replace the JSON files with a database
- Send confirmation emails

## Credits

The opportunity images were generated with ChatGPT. The University of Jeddah logo is used for academic purposes only. This is a student project, not an official university platform.
