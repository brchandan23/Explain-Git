# 5. How the Problems Were Solved

## Approach Taken to Troubleshoot and Overcome Each Challenge

---

### Solution 1: Cross-Origin Session Authentication (CORS + Cookies)

**Approach:** I configured three things simultaneously to make cross-origin sessions work:

1. **Backend CORS config** in `app.js`:
   ```js
   app.use(cors({
     origin: ["http://localhost:5173", "http://localhost:5175"],
     credentials: true,  // Allows cookies to be sent/received
     methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
     allowedHeaders: ['Content-Type', 'Authorization']
   }));
   ```

2. **Frontend Axios config** in `api/axios.js`:
   ```js
   const instance = axios.create({
     baseURL: 'http://localhost:8080',
     withCredentials: true  // Sends cookies with every request
   });
   ```

3. **Session cookie config** in `app.js`:
   ```js
   cookie: {
     httpOnly: true,
     sameSite: "lax"  // Allows cookies on same-site navigating requests
   }
   ```

**Key insight:** `credentials: true` on both sides (CORS config and Axios) is mandatory. Also, the CORS `origin` must be an explicit URL string (not `*`) when `credentials: true` is set -- the browser rejects wildcard origins with credentials.

---

### Solution 2: Image Upload with multipart/form-data

**Approach:** I restructured the frontend form submission to use the `FormData` API with carefully named fields:

```js
// Frontend - ListingForm.jsx
const data = new FormData();
for (const key in formData) {
  if (key === 'category') {
    formData[key].forEach((cat) => {
      data.append('listing[category][]', cat);  // Array notation
    });
  } else {
    data.append(`listing[${key}]`, formData[key]);  // Nested object notation
  }
}
if (image) {
  data.append('listing[image]', image);  // File field
}
```

On the backend, I ensured Multer runs before Joi validation in the middleware chain:
```js
router.post("/", isLoggedIn, upload.single("listing[image]"), validateListing, wrapAsync(listingController.createListing));
```

**Key insight:** The order of middleware matters. Multer must parse the multipart data before Joi can validate `req.body`. Also, Express's `express.urlencoded({ extended: true })` handles bracket notation (`listing[title]`) to reconstruct nested objects.

---

### Solution 3: Cascading Deletes Across Collections

**Approach:** I implemented Mongoose middleware hooks at the model level:

**Listing deletion cascading to Reviews:**
```js
// models/listing.js
listingSchema.post("findOneAndDelete", async (listing) => {
  if (listing) {
    await Review.deleteMany({ listing: listing._id });
    if (listing.reviews && listing.reviews.length > 0) {
      await Review.deleteMany({ _id: { $in: listing.reviews } });
    }
  }
});
```

**User deletion cascading to Listings and Reviews:**
```js
// models/user.js
userSchema.post("findOneAndDelete", async function (doc) {
  if (doc) {
    await Listing.deleteMany({ owner: doc._id });  // Triggers Listing hooks
    await Review.deleteMany({ author: doc._id });
  }
});
```

**Key insight:** I used `post` hooks on `findOneAndDelete` because the deleted document is passed as an argument, allowing me to access its `_id` and related data. For bulk operations, I used a `pre` hook on `deleteMany` to query the documents before they're deleted, extract their review IDs, and then delete those reviews.

---

### Solution 4: React State Synchronization After Mutations

**Approach:** I used two strategies depending on the context:

**Strategy A -- Optimistic Local State Update (Profile page):**
```js
const handleDeleteListing = async (listingId) => {
  await axios.delete(`/listings/${listingId}`);
  setData((prevData) => ({
    ...prevData,
    listings: prevData.listings.filter((l) => l._id !== listingId),
  }));
};
```

**Strategy B -- Refetch from Server (Listing detail page):**
```js
const handleReviewDeleted = () => {
  fetchListing();  // Re-fetches the entire listing with populated reviews
};
```

**Key insight:** Optimistic updates are faster (instant UI feedback) and work well when the mutation is simple (remove from array). Server refetch is used when the data has complex relationships (reviews affect listing data), ensuring the UI always matches the database state.

---

### Solution 5: Geocoding Integration and GeoJSON Storage

**Approach:** I moved geocoding entirely to the backend controller:

```js
// controllers/listings.js
let response = await geocodingClient
  .forwardGeocode({
    query: `${req.body.listing.location},${req.body.listing.country}`,
    limit: 1,
  })
  .send();

newListing.geometry = response.body.features[0].geometry;
```

I combined the location and country into the geocoding query for better accuracy. The `limit: 1` parameter ensures only the top result is returned. The GeoJSON geometry is stored directly on the listing document as:
```json
{ "type": "Point", "coordinates": [longitude, latitude] }
```

**Key insight:** By geocoding on the server, the Mapbox API token stays in the `.env` file and is never exposed to the client. The frontend only receives the pre-computed coordinates and uses a separate, public map token (`VITE_MAP_TOKEN`) for rendering the visual map.

---

### Solution 6: Infinite Scroll Implementation

**Approach:** I created a custom `useInfiniteScroll` hook with safeguards:

```js
// hooks/useInfiniteScroll.js
const loadingRef = useRef(false);  // Prevents concurrent fetches

const handleScroll = () => {
  const scrollPercentage = (scrollTop + clientHeight) / scrollHeight;
  if (scrollPercentage >= threshold && !loadingRef.current && hasMore) {
    setPage(prev => prev + 1);
  }
};
```

**Key safeguards:**
1. `loadingRef.current` -- A ref (not state) tracks whether a fetch is in progress. Refs update synchronously, preventing race conditions that `useState` would cause.
2. `hasMore` check -- Stops fetching when the server returns no more data.
3. Scroll threshold (80%) -- Triggers when the user has scrolled 80% of the page, giving time for data to load before they reach the bottom.
4. Page-based deduplication -- `setData(prev => pageNum === 1 ? result.data : [...prev, ...result.data])` appends new data to existing data for page > 1, and replaces for page 1 (reset).

---

### Solution 7: Dark Mode with Styled Components Theming

**Approach:** I synchronized two theme systems:

```js
// context/ThemeContext.jsx
useEffect(() => {
  const savedTheme = localStorage.getItem('theme');
  if (savedTheme) {
    setTheme(savedTheme);
  } else if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
    setTheme('dark');
  }
  setMounted(true);
}, []);

useEffect(() => {
  if (mounted) {
    document.documentElement.setAttribute('data-theme', theme);
  }
}, [theme, mounted]);
```

The `mounted` state prevents the flash-of-wrong-theme by returning `null` until localStorage has been read. Styled Components receives the theme via `<StyledThemeProvider theme={currentTheme}>`, while CSS-variable-based components read from `data-theme` on `<html>`.

---

### Solution 8: Authorization and Route Protection

**Approach:** Implemented defense-in-depth with protection at both layers:

**Frontend (ProtectedRoute):**
```js
if (!user) {
  return <Navigate to="/login" state={{ from: location }} replace />;
}
```

**Backend (isOwner middleware):**
```js
module.exports.isOwner = async (req, res, next) => {
  let listing = await Listing.findById(req.params.id);
  if (!listing.owner.equals(res.locals.currUser._id)) {
    return res.status(403).json({ message: "You are not the owner" });
  }
  next();
};
```

**Key insight:** Frontend guards improve UX (prevent users from seeing pages they can't use). Backend middleware is the actual security boundary (prevents unauthorized API operations regardless of how the request is made).

---

### Solution 9: Handling the Review-Listing Bidirectional Reference

**Approach:** Both sides are updated in the same controller function:

**Creating a review:**
```js
let newReview = new Review(req.body.review);
newReview.author = req.user._id;
newReview.listing = listing._id;    // Set listing reference on review
listing.reviews.push(newReview);     // Push review ID to listing's array
await newReview.save();
await listing.save();
```

**Deleting a review:**
```js
await Listing.findByIdAndUpdate(id, { $pull: { reviews: reviewId } });
await Review.findByIdAndDelete(reviewId);
```

**Key insight:** `$pull` is a MongoDB operator that removes a specific value from an array. This is more efficient than fetching the listing, filtering the array in JavaScript, and saving back.

---

### Solution 10: Responsive Grid Layout

**Approach:** I used explicit media query breakpoints instead of `auto-fill`:

```css
grid-template-columns: 1fr;                          /* Mobile: 1 col */
@media (min-width: 768px)  { grid-template-columns: repeat(2, 1fr); }
@media (min-width: 900px)  { grid-template-columns: repeat(3, 1fr); }
@media (min-width: 1200px) { grid-template-columns: repeat(4, 1fr); }
@media (min-width: 1400px) { grid-template-columns: repeat(5, 1fr); }
```

For the category filter, I used horizontal scrolling with hidden scrollbar:
```css
overflow-x: auto;
scrollbar-width: none;
scroll-snap-type: x mandatory;
scroll-snap-align: start;
```

I also added custom `useIsMobile` and `useIsTablet` hooks to conditionally render different numbers of skeleton loading cards.

---

### Solution 11: Preventing Duplicate Email Registration

**Approach:** Created custom middleware that queries the database before registration:

```js
module.exports.varifyEmail = async (req, res, next) => {
  let existingUser = await User.find({ email: req.body.email });
  if (existingUser.length == 0) {
    return next();  // No duplicate, proceed
  }
  return res.status(400).json({ message: "Account with that email already exists." });
};
```

For profile updates, I added `varifyUserEmail` which allows the current user's own email (skips the check if the found email belongs to the requesting user).

---

### Solution 12: mergeParams for Nested Routes

**Approach:** Added `{ mergeParams: true }` to the review router:

```js
const router = express.Router({ mergeParams: true });
```

This single option makes all parent route parameters available inside the child router. The review routes mounted at `/listings/:id/reviews` can now access `req.params.id` (the listing ID) alongside `req.params.reviewId`.
