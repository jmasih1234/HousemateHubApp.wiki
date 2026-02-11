# HouseHub – Sprint 1 (Home Page)
Rough Competition date Feb 22nd) If we dont no worries 
## Sprint 1 Goal
Deliver a fully functional **Home Dashboard** with:

- 6 clickable app tiles  
- Live calendar preview (Today + Tomorrow)  
- Backend API serving event data  
- Clean routing structure  
- Basic persistence for events  

---

# Team Structure (6 Developers)

- 3 Frontend Developers  
- 3 Backend Developers  

---

# Frontend Team Tasks

---

## Frontend Dev 1 – Layout & UI System - <Name>

### Responsibilities:
Home Page Structure + Design System

### Tasks:
- Create main Home layout container  
- Build CarPlay-style grid system  
- Implement responsive layout  
- Create reusable `AppTile` component  
- Add icons + labels for:
  - Calendar  
  - Chores  
  - Finances  
  - Availability  
  - Reserve  
  - Settings  
- Add hover + active states  
- Implement consistent color system  
- Add loading spinner component  
- Add empty state component ("No events today")  
- Create reusable card component for calendar preview  

---

## Frontend Dev 2 – Routing & Navigation - <Name>

### Responsibilities:
Navigation + Page Structure

### Tasks:
- Set up routing system  
- Create route paths:
  - `/calendar`
  - `/chores`
  - `/finances`
  - `/availability`
  - `/reserve`
  - `/settings`
- Create placeholder pages for each  
- Add navigation handler to `AppTile`  
- Add "Back to Home" navigation  
- Handle 404 page  
- Ensure URL reflects route changes  
- Add protected routing structure (future-proofing)  
- Write navigation tests  
- Fix route-based UI refresh bugs  

---

## Frontend Dev 3 – Calendar Preview Logic - <Name>

### Responsibilities:
Data Fetching + Filtering + Rendering

### Tasks:
- Connect to backend API endpoint (`GET /events`)  
- Build API service layer  
- Create data-fetching logic (e.g., useEffect)  
- Handle loading state  
- Handle error state  
- Filter events for:
  - Today  
  - Tomorrow  
- Sort events by time  
- Format date/time display  
- Render events inside Home preview card  
- Add auto-refresh logic (stretch goal)  
- Write unit tests for filtering logic  
- Write integration test for API connection  

---

# Backend Team Tasks

---

## Backend Dev 1 – Event Model & Database <Name>

### Responsibilities:
Data Modeling

### Tasks:
- Design Event schema:
  - `id`
  - `date`
  - `time`
  - `description`
  - `createdBy` (future-proofing)
- Set up database (Postgres / MongoDB / etc.)  
- Create migration script  
- Seed database with:
  - Today event  
  - Tomorrow event  
  - Future event  
- Implement validation rules  
- Ensure consistent date formatting  
- Write unit tests for model validation  

---

## Backend Dev 2 – API Development - <Name>

### Responsibilities:
Event API Endpoints

### Tasks:
- Create `GET /events` endpoint  
- Create `GET /events/today-tomorrow` endpoint  
- Implement server-side filtering logic  
- Add query parameters (optional stretch)  
- Add error handling  
- Add request logging  
- Configure CORS  
- Return standardized JSON format  
- Test endpoints with Postman  
- Write integration tests  

---

##  Backend Dev 3 – Server Infrastructure & Architecture - <Name>

### Responsibilities:
Server Setup + Stability

### Tasks:
- Set up backend project structure  
- Configure environment variables  
- Implement server initialization  
- Connect server to database  
- Add middleware:
  - JSON parsing  
  - Global error handler  
  - Logger  
- Create health check endpoint  
- Configure dev vs production mode  
- Add basic rate limiting (stretch)  
- Write backend setup documentation  
- Deploy to staging environment (Render / Railway / etc.)  

---

# Collaboration Tasks (Entire Team) 

## API Contract Meeting
- Define exact JSON structure for events  
- Agree on date format (ISO 8601 recommended)  
- Define response shape:

```json
{
  "events": [
    {
      "id": "",
      "date": "",
      "time": "",
      "description": ""
    }
  ]
}
