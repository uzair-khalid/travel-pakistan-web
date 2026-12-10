# Travel Pakistan: Web App

React frontend for **Travel Pakistan**, a tourism platform that connects travellers with tour organizers across Pakistan. Built as our **final year project at NUST** (BSCS, 2023).

🔗 **Live demo:** [travel-pakistan-web.vercel.app](https://travel-pakistan-web.vercel.app) · Backend: [travel-pakistan-api](https://github.com/uzair-khalid/travel-pakistan-api)

## Features
- **Tour discovery:** search by source, destination, days and group size; browse destinations and top tours
- **Booking flow:** tour details, booking and payment screens, and a "My Account" page with purchased tours
- **Private tours:** request a custom trip and receive bids from organizers
- **Tour suggestions:** a "Suggest me a tour" page based on traveller preferences
- **Organizer side:** registration, agency profiles, and an organizer dashboard with sales charts
- **Virtual tour guide** page
- **Image uploads** with Firebase Storage

## Tech stack
React 18 · React Router · Axios · Bootstrap / React-Bootstrap · Material UI · Sass · Recharts · Firebase Storage · deployed on Vercel

## Project structure
```
src/
├── components/   # one folder per page/feature (home, searchBar, tourDetails, bookTour,
│                 #   privateTour, suggestTour, organizerDashboard, myAccount, ...)
├── config/       # Firebase config
├── utils/        # Axios instance (API base URL) and shared helpers
└── assets/       # images
```

## Run locally
```bash
npm install
npm start
```
Open `http://localhost:3000`. To use your own backend, set `baseURL` in `src/utils/axiosConfig.jsx` to your running API, e.g. `http://localhost:8000/api/`.
