# Skope Kitchens - UI Prototype

Clean, modern UI screens for the Skope Kitchens vendor onboarding journey. The focus is purely on frontend presentation—no authentication, persistence, or API logic is wired up. A lightweight Express backend scaffold is included for future integration but is not required to preview the UI.

## Project Structure

```
├── frontend/          # React + Tailwind CSS UI (UI-only)
├── backend/           # Express scaffold (unchanged, optional)
└── README.md          # This file
```

## Frontend (UI Only)

```bash
cd frontend
npm install
npm run dev
```

- Runs at `http://localhost:3000`
- All screens (Landing, Auth, Form, Skeleton, Result) are interactive mockups
- Forms keep local component state for validation feedback only
- Success/error banners explain that real APIs should be plugged in later

## Backend (Optional Scaffold)

```bash
cd backend
npm install
npm start   # or npm run dev
```

The backend folder mirrors the original Express + Mongoose setup but remains a placeholder. Keep it around if you plan to connect real endpoints later; otherwise, the frontend works independently.

## Tech Stack

### Frontend
- React 18 + Vite
- React Router for page navigation
- Tailwind CSS with a custom food-brand palette
- Mobile-first, responsive layouts

### Backend
- Express server entry point
- Ready for MongoDB + authentication wiring whenever needed

## Customization Tips

- Update colors and typography in `frontend/tailwind.config.js`
- Replace placeholder copy/images in `frontend/src/pages/*`
- Wire actual APIs by introducing service functions and form handlers when ready

For page-level details, check the `frontend/README.md`. The backend folder also has its own README describing next steps if you decide to reintroduce real logic later.
