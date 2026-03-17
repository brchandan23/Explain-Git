# 1. Project Overview

## What is this project?

**Wanderlust (BookYourStay)** is a full-stack **Airbnb-inspired property rental platform** built using the **MERN stack** (MongoDB, Express.js, React.js, Node.js). It allows users to discover, list, and review vacation rental properties from around the world. The platform replicates the core experience of Airbnb -- browsing listings, viewing property details with maps, leaving reviews, managing a profile, and an admin dashboard for platform management.

---

## The Problem It Solves

Traditional hotel booking platforms offer limited variety and personal touch. Airbnb disrupted this by enabling anyone to list their property. This project solves the same fundamental problem on a smaller scale:

- **For Travelers:** Provides a searchable, category-filterable marketplace to discover unique stays worldwide, view property locations on interactive maps, read reviews from other travelers, and like/save properties they are interested in.
- **For Hosts:** Offers a clean, intuitive interface to list their properties with images, descriptions, pricing, and location details. Hosts can manage their listings from a dedicated profile page.
- **For Admins:** Delivers a dedicated dashboard to oversee the entire platform -- view KPI statistics, manage users, and moderate listings.

---

## Main Features

### User-Facing Features
- **User Authentication** -- Signup, login, logout with session-based authentication using Passport.js and secure password hashing
- **Browse Listings** -- Responsive grid layout with infinite scroll, category filter bar (Beach, Mountain, Pool, City, Forest, Camping, Arctic, Castle), and search functionality (by title, location, country, category, or price)
- **Listing Detail Page** -- Full property details with hero image, description, pricing, owner info, interactive Mapbox map showing the exact location, like/unlike functionality, and a sticky booking-style header on scroll
- **Create & Edit Listings** -- Multi-section form with image upload to Cloudinary, category selection, location input (auto-geocoded to coordinates via Mapbox Geocoding API), and price setting
- **Reviews & Ratings** -- Star-based (1-5) rating system with text comments; reviews are tied to both the listing and the author
- **User Profile** -- Displays user stats (total listings, total reviews, average rating), tabbed view of "My Listings" and "My Reviews" with edit/delete capabilities
- **Like/Unlike Listings** -- Toggle like on any listing with real-time like count display
- **Dark Mode / Light Mode** -- Full theme toggle with localStorage persistence and system preference detection

### Admin Features
- **Admin Dashboard** -- KPI cards (Total Users, Active Listings, Bookings, Revenue), user trend charts (Line + Bar using Recharts), and a searchable/paginated user management data table
- **Role-Based Access Control** -- Admin routes are protected on both frontend (AdminRoute component) and backend (verifyAdmin middleware)
- **User & Listing Management** -- Admins can delete users (cascading deletion of all their listings and reviews) and delete listings

### Technical Features
- **Infinite Scroll** -- Custom `useInfiniteScroll` hook for performant listing pagination
- **Responsive Design** -- 1-5 column grid adapting from mobile to ultrawide using CSS Grid and custom `useMediaQuery` hooks
- **Glassmorphism UI** -- Modern backdrop-blur navbar, frosted glass effects, gradient primary brand
- **Animation System** -- Framer Motion for page transitions, card entrance animations, skeleton loading states, and interactive hover effects
- **Cascading Delete** -- Mongoose middleware ensures that deleting a user removes all their listings and reviews, and deleting a listing removes all its reviews
- **Server-Side Validation** -- Joi schemas validate listing, review, and user data before database operations
- **Cloud Image Storage** -- Cloudinary integration via Multer for image upload and storage
- **Geocoding** -- Mapbox Geocoding API converts location strings to GeoJSON coordinates stored in MongoDB
- **Session Management** -- Express-session with MongoStore for persistent, secure sessions with 7-day expiry

---

## Application Architecture (High Level)

```
Frontend (React + Vite)        Backend (Express.js)         Database (MongoDB Atlas)
========================       =====================        =======================
React 19 + React Router  ---> REST API Endpoints     ---> Mongoose ODM
Styled Components + Theme ---> Passport.js Auth       ---> Users Collection
Framer Motion Animations  ---> Joi Validation         ---> Listings Collection
Mapbox GL JS Maps         ---> Multer + Cloudinary    ---> Reviews Collection
Axios HTTP Client         ---> Express Session        ---> Sessions Collection
Context API (Auth/Theme)  ---> CORS Configuration
                               |
                               v
                          Cloudinary (Image CDN)
                          Mapbox API (Geocoding + Maps)
```

---

## Data Model Relationships

```
User (1) -----> (*) Listing     [User owns many Listings]
User (1) -----> (*) Review      [User authors many Reviews]
Listing (1) --> (*) Review      [Listing has many Reviews]
Listing (*) <-- (*) User        [Many Users can Like many Listings]
```

---

## Project Name Context

The project was initially named **Wanderlust** (visible in login pages and flash messages) and later branded as **BookYourStay** in the navbar. This reflects the iterative nature of real-world development where the branding evolved during the build process.
