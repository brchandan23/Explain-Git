# 3. Technology Stack Justification

## Every Technology Used and Why It Was Chosen

---

## Backend Technologies

### Node.js (Runtime)
**What:** JavaScript runtime built on Chrome's V8 engine.
**Why chosen:** Node.js enables full-stack JavaScript development, meaning I could use the same language on both frontend and backend. Its non-blocking, event-driven I/O model is ideal for handling multiple concurrent HTTP requests (like when many users browse listings simultaneously). The npm ecosystem gave me access to thousands of battle-tested packages.
**Why not alternatives:**
- *Python (Django/Flask):* Would require switching languages between frontend and backend, adding cognitive overhead. Django is heavier with its batteries-included approach when I wanted more control.
- *Java (Spring Boot):* Overkill for this project scale, slower development cycle, more boilerplate code.

### Express.js (Web Framework)
**What:** Minimalist web framework for Node.js.
**Why chosen:** Express is the most widely used Node.js web framework. It provides routing, middleware support, and HTTP utility methods without imposing an opinionated structure. I could organize my code exactly how I wanted -- separate routers, controllers, models, and middleware. Its middleware pipeline pattern made it easy to add authentication, validation, CORS, and error handling as composable layers.
**Why not alternatives:**
- *Fastify:* Faster benchmarks but smaller ecosystem and community. Express has more middleware packages and community support.
- *NestJS:* Too opinionated and heavy for this project. NestJS uses TypeScript by default and follows Angular-like patterns with decorators, which was unnecessary complexity for a project of this scale.
- *Koa:* Smaller community, fewer middleware packages, and requires more manual setup for basic features that Express handles out of the box.

### MongoDB + Mongoose (Database + ODM)
**What:** NoSQL document database with Mongoose as the Object Data Modeling library.
**Why chosen:** MongoDB's document model is a natural fit for listings data -- each listing is essentially a self-contained document with varying fields (some listings have categories, some don't). The schema-less nature allowed me to iterate quickly during development without migration headaches. Mongoose added:
- Schema validation at the application layer
- Middleware hooks (pre/post save, delete) which I used for cascading deletes
- Population (joining) of referenced documents
- Type casting and default values

MongoDB Atlas provided a free hosted database with built-in backups and monitoring.

**Why not alternatives:**
- *PostgreSQL:* Relational databases require rigid schemas and migrations for every change. The listing-review-user relationships in this project don't require complex JOINs or transactions that PostgreSQL excels at. MongoDB's flexibility was more productive.
- *MySQL:* Same relational limitations. Also, storing GeoJSON data for map coordinates is more natural in MongoDB with built-in geospatial queries.

### Passport.js + passport-local-mongoose (Authentication)
**What:** Authentication middleware for Node.js with a Local Strategy plugin for Mongoose.
**Why chosen:** Passport.js is the de-facto standard for Node.js authentication. The `passport-local-mongoose` plugin auto-handles:
- Password hashing and salting (uses PBKDF2 by default)
- Username uniqueness validation
- `authenticate()`, `register()`, `changePassword()` convenience methods
- Serialization/deserialization for session management

This saved me from manually implementing bcrypt hashing, writing registration logic, and handling session serialization -- all of which are common sources of security vulnerabilities when done incorrectly.

**Why not alternatives:**
- *JWT (JSON Web Tokens):* Stateless tokens are good for microservices but add complexity for a monolithic app. JWTs can't be easily invalidated (revoked), require token refresh logic, and need secure storage on the client. Session-based auth with MongoStore was simpler and more secure for this use case.
- *Auth0/Firebase Auth:* Would add an external dependency and cost. I wanted to understand and implement auth from scratch for learning purposes.

### express-session + connect-mongo (Session Management)
**What:** Server-side session middleware with MongoDB-backed session storage.
**Why chosen:** Sessions are stored in MongoDB so they persist across server restarts. The `connect-mongo` store handles session expiry, encryption (via `crypto.secret`), and automatic cleanup. Session cookies are configured with:
- 7-day expiry (`maxAge: 7 * 24 * 60 * 60 * 1000`)
- `httpOnly: true` (prevents XSS access to session cookie)
- `sameSite: "lax"` (CSRF protection)

### Joi (Data Validation)
**What:** Schema-based validation library for JavaScript.
**Why chosen:** Joi provides expressive, chainable validation with clear error messages. I used it to validate:
- Listing data (title required, price must be non-negative number, etc.)
- Review data (rating must be 1-5, comment required)
- User data (email must be valid format, password minimum 8 characters)

Server-side validation is critical because client-side validation can be bypassed. Joi runs in middleware before the data reaches the database.

**Why not alternatives:**
- *Yup:* Similar API but Joi has better Express middleware integration and is the industry standard for server-side Node.js validation.
- *express-validator:* Tightly coupled to Express request objects. Joi schemas are framework-agnostic and reusable.

### Multer + multer-storage-cloudinary + Cloudinary (Image Upload)
**What:** Multer parses multipart form data; multer-storage-cloudinary sends files directly to Cloudinary.
**Why chosen:**
- **Multer** is the standard Express middleware for handling file uploads (`multipart/form-data`)
- **Cloudinary** provides a free-tier CDN for image storage with automatic resizing, format optimization, and transformation URLs
- **multer-storage-cloudinary** bridges the two, so uploaded files go directly to Cloudinary without touching the server filesystem

This architecture means the backend never stores images locally -- they go directly to a CDN, keeping the server stateless and deployment-friendly.

**Why not alternatives:**
- *AWS S3:* More complex setup, requires IAM configuration, and the free tier is limited. Cloudinary's API is simpler and Developer-friendly.
- *Local filesystem storage:* Not viable for production -- files are lost on server redeploy, and serving static files from the app server doesn't scale.

### @mapbox/mapbox-sdk (Geocoding)
**What:** Server-side Mapbox SDK for forward geocoding.
**Why chosen:** When a user enters a location like "Goa, India", the backend uses Mapbox's geocoding API to convert it to GeoJSON coordinates (`[longitude, latitude]`). These coordinates are stored in the listing document and used by the frontend map. Mapbox offers 100,000 free geocoding requests per month.

### CORS (Cross-Origin Resource Sharing)
**What:** Express middleware for handling cross-origin requests.
**Why chosen:** Since the frontend (React on port 5173) and backend (Express on port 8080) run on different origins during development, CORS headers must be set. I configured it to:
- Allow specific origins (localhost:5173 and 5175)
- Allow credentials (cookies for session authentication)
- Allow specific HTTP methods and headers

---

## Frontend Technologies

### React 19 (UI Library)
**What:** Component-based JavaScript library for building user interfaces.
**Why chosen:** React's component model allowed me to break the UI into reusable pieces (ListingCard, ReviewForm, Navbar, etc.). Key React features I leveraged:
- **Context API** for global state (Auth, Theme) without external state management
- **Hooks** (useState, useEffect, useContext, useCallback, useRef) for clean stateful logic
- **Conditional rendering** for loading/error/empty states

**Why not alternatives:**
- *Angular:* More opinionated, steeper learning curve, heavier bundle size. Overkill for a project this size.
- *Vue.js:* Good alternative but React has a larger ecosystem and more job market demand.
- *Vanilla JS:* Would require building a component system, router, state management from scratch -- not practical.

### Vite (Build Tool)
**What:** Next-generation frontend build tool.
**Why chosen:** Vite offers near-instant dev server startup (using native ES modules) and fast HMR (Hot Module Replacement). Compared to Create React App (webpack-based), Vite is dramatically faster during development. The build output is optimized with tree-shaking and code splitting.

### React Router v7 (Client-Side Routing)
**What:** Declarative routing for React applications.
**Why chosen:** Provides `<Routes>`, `<Route>`, `<Link>`, `useNavigate`, `useParams`, `useSearchParams` for declarative, URL-driven navigation. I used:
- Nested routes for layout composition
- `useLocation` state for preserving redirect destinations after login
- Search params for category/search filtering on the listings page

### Styled Components (CSS-in-JS)
**What:** CSS-in-JS library using tagged template literals.
**Why chosen:** Styled Components allowed me to:
- Scope styles to components (no class name conflicts)
- Access theme tokens via `${({ theme }) => theme.colors.primary}`
- Create dynamic styles based on props (e.g., `$active`, `$scrolled`)
- Co-locate styles with component logic for easier maintenance

**Why not alternatives:**
- *Tailwind CSS:* Utility-first approach clutters JSX with class names and makes dynamic theming harder.
- *CSS Modules:* Good for scoping but lacks dynamic theming and prop-based styling.
- *SASS:* No access to JS variables or component props. Harder to implement a theme toggle.

### Framer Motion (Animation Library)
**What:** Production-ready motion library for React.
**Why chosen:** Framer Motion provides declarative animations via `initial`, `animate`, `exit`, and `transition` props. I used it for:
- Page entrance animations
- Card stagger animations (each card fades in with increasing delay)
- Skeleton loading shimmer effects
- Button hover/tap micro-interactions (`whileHover`, `whileTap`)
- `AnimatePresence` for exit animations (tab switching on profile, sticky header show/hide)

### Axios (HTTP Client)
**What:** Promise-based HTTP client for browser and Node.js.
**Why chosen:** Axios provides a cleaner API than `fetch()` with:
- Automatic JSON parsing
- `withCredentials` config for cookie-based auth
- Interceptors for global error handling
- Cleaner error response access (`error.response.data.message`)

### react-map-gl + mapbox-gl (Map Integration)
**What:** React wrapper for Mapbox GL JS.
**Why chosen:** Mapbox provides beautiful, customizable vector maps. `react-map-gl` wraps it in React components (`<Map>`, `<Marker>`, `<Popup>`) for declarative usage. I used it on the listing detail page to show the property's exact location with a draggable, zoomable interactive map.

### Recharts (Chart Library)
**What:** Composable charting library built on React components and D3.
**Why chosen:** Used in the admin dashboard for Line charts (user trends) and Bar charts (revenue analytics). Recharts provides responsive containers, tooltips, and clean API compared to alternatives like Chart.js or D3 directly.

### react-hot-toast (Toast Notifications)
**What:** Lightweight notification library.
**Why chosen:** Provides non-intrusive success/error feedback on actions like login, signup, listing deletion. Minimal setup - just add `<Toaster />` once and call `toast.success()` or `toast.error()` anywhere.

### react-icons (Icon Library)
**What:** Popular icon packs as React components.
**Why chosen:** Provides thousands of icons from Font Awesome, Material Design, etc. as tree-shakeable React components. Used throughout the app for stars, hearts, maps, search, user icons, etc.

---

## DevOps & Infrastructure

### MongoDB Atlas (Hosted Database)
Free-tier hosted MongoDB with automatic backups, monitoring, and global cluster deployment.

### Cloudinary (Image CDN)
Free-tier cloud image storage with automatic format optimization and global CDN delivery.

### Mapbox (Maps + Geocoding)
Free-tier interactive maps with 100K geocoding requests/month and beautiful vector tile styling.

### Concurrently (Dev Tool)
Runs backend (nodemon) and frontend (vite) dev servers simultaneously with a single `npm run dev` command.

### Nodemon (Dev Tool)
Auto-restarts the Node.js server on file changes during development.
