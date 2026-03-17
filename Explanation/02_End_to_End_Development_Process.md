# 2. End-to-End Development Process

## How I Built This Project Step-by-Step from Scratch

---

### Phase 1: Planning & Requirement Analysis

Before writing any code, I mapped out the core features I wanted to implement:

1. **Identified the core entities:** Users, Listings, and Reviews
2. **Defined the relationships:** A user can own multiple listings, a user can author multiple reviews, a listing can have multiple reviews, and users can like listings
3. **Sketched out the page flow:** Homepage (all listings) -> Listing detail page -> Create/Edit listing -> Login/Signup -> User profile -> Admin dashboard
4. **Chose the tech stack:** Decided on MERN stack because it allows full JavaScript development across the entire stack, and I was comfortable with each technology
5. **Planned the database schema:** Designed the MongoDB document structure with references (ObjectIds) between collections instead of embedding, to keep documents lean and allow independent querying

---

### Phase 2: Backend Foundation (Express + MongoDB)

I started with the backend because the API needed to be ready before the frontend could consume it.

**Step 1: Project Initialization**
- Ran `npm init` to create the project
- Installed core dependencies: `express`, `mongoose`, `dotenv`, `cors`, `express-session`
- Set up the basic Express server in `app.js` with middleware configuration
- Connected to MongoDB Atlas using Mongoose

**Step 2: Database Models**
- Created the **Listing model** (`models/listing.js`) with fields: title, description, image (url + filename), price, location, country, reviews (array of ObjectIds), owner (ObjectId), geometry (GeoJSON Point for map coordinates), category (array of strings), and likes (array of User ObjectIds)
- Created the **Review model** (`models/review.js`) with fields: comment, rating (1-5), createAt (timestamp), author (ObjectId), and listing (ObjectId back-reference)
- Created the **User model** (`models/user.js`) with fields: email, fName, lName, image, role (guest/host/admin), status (active/banned), and integrated `passport-local-mongoose` plugin which auto-handles username, hashed password, and salt

**Step 3: Authentication System**
- Integrated Passport.js with the Local Strategy for username/password authentication
- Configured session management with `express-session` and `connect-mongo` (MongoStore) so sessions persist across server restarts
- Set session cookies with 7-day expiry, httpOnly flag, and sameSite "lax" for security
- Built signup, login, logout endpoints with proper error handling

**Step 4: RESTful API Routes**
- Structured routes using Express Router for separation of concerns:
  - `/listings` -- CRUD operations for listings
  - `/listings/:id/reviews` -- Create and delete reviews
  - `/` -- User authentication routes (signup, login, logout, me)
  - `/profile` -- Profile data and management
  - `/api/admin` -- Admin statistics and user management
- Applied `mergeParams: true` on the review router so it can access the listing `:id` from the parent route

**Step 5: Middleware Layer**
- Built `isLoggedIn` middleware using Passport's `req.isAuthenticated()` to protect routes
- Built `isOwner` middleware to verify the current user owns a listing before allowing edit/delete
- Built `isReviewAuthor` middleware to verify the current user authored a review before allowing deletion
- Built `isProfileOwner` middleware to verify users can only modify their own profiles
- Built `verifyAdmin` middleware to restrict admin routes to users with `role: 'admin'`
- Built `varifyEmail` and `varifyUserEmail` middleware to prevent duplicate email registrations
- Built Joi-based validation middleware (`validateListing`, `validateReview`, `validateUser`) for server-side input validation

**Step 6: Image Upload Pipeline**
- Configured Cloudinary as the cloud image storage provider
- Set up `multer-storage-cloudinary` so uploaded images go directly to Cloudinary instead of the local filesystem
- Integrated the upload middleware into the listing create and listing update routes via `upload.single("listing[image]")`

**Step 7: Geocoding Integration**
- Integrated Mapbox Geocoding SDK (`@mapbox/mapbox-sdk/services/geocoding`)
- When a listing is created or updated, the location and country are forward-geocoded into GeoJSON coordinates
- Stored the geometry as `{ type: "Point", coordinates: [lng, lat] }` in the listing document for map rendering

**Step 8: Cascading Delete Middleware**
- Added Mongoose post-hook on `Listing.findOneAndDelete` to automatically delete all associated reviews when a listing is deleted
- Added Mongoose pre-hook on `Listing.deleteMany` to bulk-delete reviews when multiple listings are removed
- Added Mongoose post-hook on `User.findOneAndDelete` to delete all listings and reviews owned by a user when that user is deleted

**Step 9: Error Handling**
- Created a custom `ExpressError` class extending the native `Error` class with `statusCode` and `message`
- Created a `wrapAsync` utility function that wraps async route handlers and catches Promise rejections, forwarding them to Express error handlers
- Added a catch-all 404 handler for undefined routes
- Added a global error handler that returns JSON error responses

**Step 10: Seed Data**
- Created `init/data.js` with 30 sample listings covering properties worldwide (Malibu, Tokyo, Bali, Dubai, etc.) with real Unsplash image URLs and GeoJSON coordinates
- Created `init/index.js` as a database seeding script to populate the database for development and demo purposes

---

### Phase 3: Frontend Development (React + Vite)

Once the API was functional, I built the frontend.

**Step 1: React Project Setup**
- Initialized the frontend using Vite with the React template for fast development builds
- Configured the project structure: `pages/`, `components/`, `providers/`, `hooks/`, `styles/`, `api/`
- Set up React Router v7 with `BrowserRouter` for client-side routing
- Created the Axios instance (`api/axios.js`) with `baseURL` pointing to the backend and `withCredentials: true` for cookie-based session sharing

**Step 2: Authentication Context**
- Built `AuthProvider` using React Context API to manage global auth state
- On app mount, it calls `GET /me` to check if there's an existing session (persists login across page refreshes)
- Exposed `login`, `signup`, `logout` functions and `user`/`loading` state to the entire app

**Step 3: Theme System**
- Created a comprehensive design token system in `styles/theme.js` with Light and Dark themes
- Defined color palettes, typography scales, spacing, border radii, shadows (layered depth system), gradients, motion tokens, and z-index hierarchy
- Built `ThemeProvider` using `styled-components`'s `ThemeProvider` combined with React Context
- Implemented dark mode toggle with `localStorage` persistence and OS preference detection via `window.matchMedia`
- Injected `GlobalStyles` for CSS variable support

**Step 4: Component Architecture (Atomic Design)**
- **Atoms:** Reusable primitive components -- `Button`, `Input`, `Card`, `Typography` (H1, H2, H3, Text), `Skeleton`
- **Molecules:** Composed components -- `Navbar`, `ListingCard`, `ListingCardSkeleton`, `CategoryFilter`, `Footer`, `RatingSummary`, `MasonryImageGrid`
- **Pages:** Full page components -- `AllListings`, `ListingDetail`, `NewListing`, `EditListing`, `LoginPage`, `SignupPage`, `Profile`, `AdminDashboard`
- **Layout:** `Layout` component wraps pages with `Navbar` and `Footer`

**Step 5: Listing Pages**
- **AllListings:** Responsive grid (1-5 columns), category filter bar with 8 categories (Beach, Mountain, Pool, City, Forest, Camping, Arctic, Castle), search via URL params, infinite scroll via custom hook, skeleton loading states
- **ListingDetail:** Hero image section, floating like/share buttons, 2-column layout (main content + sticky booking card), Mapbox map integration, review list + review form, owner action buttons (edit/delete visible only to owner), sticky header appearing on scroll
- **NewListing / EditListing:** Multi-section form with image upload + preview, category chip selection, location/country inputs, price input, and form submission via `multipart/form-data`

**Step 6: Authentication Pages**
- **LoginPage:** Split-panel design (gradient left panel with "Wanderlust" branding + white right panel with form), animated floating circles, password show/toggle, error handling with toast notifications, redirect to previous page after login
- **SignupPage:** Similar split-panel but reversed, with progress dots tracking form completion across 5 fields, first/last name row grid

**Step 7: Profile Page**
- Hero header with user initials avatar, stats cards (listings count, reviews count, average rating)
- Tabbed interface switching between "My Listings" and "My Reviews"
- Each listing card shows image, title, price, with Edit and Delete action buttons
- Each review card shows the listing title, comment, rating badge, and Delete button

**Step 8: Admin Dashboard**
- Protected by `AdminRoute` component (checks `user.role === 'admin'`)
- KPI cards showing Total Users, Active Listings, Bookings, Revenue
- Charts section with Line chart (user trends) and Bar chart (revenue analytics) using Recharts
- User management DataTable with search, pagination, and status badges

**Step 9: Custom Hooks**
- `useInfiniteScroll` -- Manages paginated data fetching triggered by scroll position (scroll threshold at 80%), with loading/error states and reset capability
- `useMediaQuery` -- Wraps `window.matchMedia` for reactive responsive breakpoint detection, with preset hooks `useIsMobile`, `useIsTablet`, `useIsDesktop`

**Step 10: Route Protection**
- `ProtectedRoute` -- Redirects unauthenticated users to `/login` while saving the intended destination in location state
- `AdminRoute` -- Redirects unauthenticated users to `/login` and non-admin users to `/`

---

### Phase 4: Integration & Testing

- Connected frontend API calls to backend endpoints, handled CORS configuration (allowed origins: localhost:5173 and 5175)
- Tested all CRUD flows: create listing -> view -> edit -> delete
- Tested authentication flow: signup -> login -> session persistence -> logout
- Tested review flow: create review -> display in listing -> delete review
- Tested authorization: non-owner cannot edit/delete others' listings, non-author cannot delete others' reviews
- Tested cascading deletes: deleting a user removes their listings and reviews
- Tested responsive design across mobile, tablet, and desktop viewports
- Tested dark mode toggle and persistence

---

### Phase 5: Production Configuration

- Added `concurrently` to root `package.json` for simultaneous backend/frontend development
- Configured the backend to serve the frontend's built static files in production mode
- Added scripts: `install:all`, `build:frontend`, `dev` (runs both servers concurrently)
- Configured environment variables for MongoDB Atlas URL, Cloudinary credentials, Mapbox token, and session secret
