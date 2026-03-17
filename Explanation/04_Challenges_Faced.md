# 4. Challenges Faced During Development

## Realistic Technical Problems Encountered While Building the Project

---

### Challenge 1: Cross-Origin Session Authentication (CORS + Cookies)

**Problem:** During development, the React frontend runs on `http://localhost:5173` and the Express backend runs on `http://localhost:8080`. When I first set up Passport authentication, login would succeed but the session cookie wasn't being sent with subsequent API requests. The `/me` endpoint kept returning `null` for the user, even though the login response was successful. The frontend and backend treated each request as unauthenticated.

**Root Cause:** By default, browsers don't send cookies across different origins. The `axios` requests weren't including the session cookie, and even when configured to do so, the browser's CORS policy was blocking the cookie from being set because the backend wasn't explicitly allowing credentials from the frontend's origin.

---

### Challenge 2: Image Upload with multipart/form-data

**Problem:** When I first built the listing creation form, I was sending the form data as JSON (`Content-Type: application/json`). The image file wasn't being received by the backend -- `req.file` was always `undefined`, and the Multer middleware wasn't processing the upload. Even after switching to `FormData`, the backend's Joi validation was failing because the request body structure changed when using `multipart/form-data`.

**Root Cause:** Multer only processes `multipart/form-data` requests. When using `FormData` in the frontend, the field names needed to match exactly what the backend expected (e.g., `listing[title]`, `listing[image]`). The nested object keys in the form data didn't automatically parse into the expected `req.body.listing` structure.

---

### Challenge 3: Cascading Deletes Across Collections

**Problem:** When a user deleted their account, their listings remained in the database as orphaned documents with no valid owner. Similarly, when a listing was deleted, its reviews stayed in the Reviews collection, taking up space and potentially causing errors when trying to populate the author field.

**Root Cause:** MongoDB doesn't have built-in cascading delete behavior like relational databases with foreign key constraints. Mongoose references (`Schema.Types.ObjectId` with `ref`) are just stored IDs -- deleting a referenced document doesn't automatically clean up the referring documents.

---

### Challenge 4: React State Synchronization After Mutations

**Problem:** After deleting a listing from the profile page, the listing would still appear in the UI until the page was manually refreshed. Similarly, after submitting a review on the listing detail page, the new review wouldn't appear in the review list. The UI and server state were out of sync.

**Root Cause:** React renders based on component state, not the database. After a successful delete/create API call, the component state still held the old data. Without re-fetching or manually updating the local state, the UI showed stale information.

---

### Challenge 5: Geocoding Integration and GeoJSON Storage

**Problem:** When creating a listing, the user enters a location like "Bali, Indonesia." I needed to convert this text into geographic coordinates for the Mapbox map to display. Initially, I tried calling the Mapbox Geocoding API from the frontend, but this exposed my API token in the browser's network tab. Also, some location strings returned multiple results or no results, causing the map to show the wrong location or crash entirely.

**Root Cause:** Geocoding needed to happen server-side to protect the API key. The API response structure needed careful parsing -- the coordinates are deeply nested in `response.body.features[0].geometry`, and I had to handle cases where no features were returned.

---

### Challenge 6: Infinite Scroll Implementation

**Problem:** Initially, the homepage loaded all listings at once, which caused slow initial page loads when the database had many entries. I needed to implement pagination, but traditional page-number pagination didn't match the expected Airbnb-like UX. Infinite scroll had its own challenges -- sometimes data would be fetched multiple times for the same page, or the scroll event would fire too frequently, triggering redundant API calls.

**Root Cause:** The scroll event fires continuously as the user scrolls, and without proper debouncing/guards, each scroll event could trigger a new API call. Also, React's re-render cycle meant the fetch function reference kept changing, causing the `useEffect` dependencies to re-trigger unnecessarily.

---

### Challenge 7: Dark Mode with Styled Components Theming

**Problem:** Implementing dark mode was more complex than just toggling a CSS class. Some components used CSS variables (via `index.css`), some used Styled Components theme tokens, and some had hardcoded colors. After toggling the theme, certain components wouldn't update their colors. Also, on first load, there was a flash of the wrong theme before the saved preference was loaded from `localStorage`.

**Root Cause:** The theme system had two parallel implementations -- CSS variables (`data-theme` attribute) and Styled Components theme object. Both needed to be synchronized. The flash-of-wrong-theme happened because `localStorage.getItem()` runs synchronously but React's state initialization happens asynchronously.

---

### Challenge 8: Authorization and Route Protection

**Problem:** Implementing proper authorization required protecting routes on both the frontend and backend. Early on, I had only frontend protection (redirecting unauthorized users), but discovered that direct API calls (e.g., via Postman or browser dev tools) could bypass frontend guards and still delete other users' listings.

**Root Cause:** Frontend route protection only prevents navigation -- it doesn't secure the API. Backend middleware was essential to check `req.user._id` against the resource owner's ID before allowing mutations.

---

### Challenge 9: Handling the Review-Listing Bidirectional Reference

**Problem:** The Review model has a `listing` field (referencing which listing it belongs to), and the Listing model has a `reviews` array (of Review ObjectIds). When creating a review, I had to update both: save the new review document AND push its ID into the listing's reviews array. When deleting a review, I had to both delete the review document AND pull its ID from the listing's reviews array. Forgetting either side caused data inconsistency.

**Root Cause:** MongoDB doesn't enforce referential integrity. Maintaining bidirectional references is a manual process that requires atomic-like coordination between two collection operations.

---

### Challenge 10: Responsive Grid Layout Across Devices

**Problem:** Achieving the Airbnb-style responsive grid that shows 1 column on mobile, 2-3 on tablet, and 4-5 on desktop required careful CSS Grid configuration. Images needed to maintain a 1:1 aspect ratio while the grid auto-adjusted. On some screen sizes, cards would stretch or compress in unexpected ways, and the category filter bar would overflow on mobile without any scroll indication.

**Root Cause:** CSS Grid's `repeat(auto-fill, minmax())` doesn't always produce the exact number of columns needed at specific breakpoints. I needed explicit media queries to control the exact column count at each breakpoint, and the category filter needed horizontal scroll with hidden scrollbar and scroll-snap for a native feel.

---

### Challenge 11: Preventing Duplicate Email Registration

**Problem:** Users could create multiple accounts with the same email address, which would cause confusion when trying to identify accounts. The Mongoose schema had `required: true` on the email field but no uniqueness constraint.

**Root Cause:** Mongoose's `required` only ensures the field is present, not unique. Unlike `passport-local-mongoose` which enforces username uniqueness, email uniqueness had to be checked manually.

---

### Challenge 12: mergeParams for Nested Routes

**Problem:** The review router was mounted at `/listings/:id/reviews`, but inside the review controller, `req.params.id` was `undefined`. The listing ID from the parent route wasn't accessible in the child router.

**Root Cause:** Express routers create isolated param scopes by default. The `{ mergeParams: true }` option needed to be passed to `express.Router()` to inherit parent route parameters.
