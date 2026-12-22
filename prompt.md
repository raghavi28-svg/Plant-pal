/plan
Goal: Build and verify the full-stack "PlantPal – Plant Care Assistant & Online Plant Store" web app in this workspace using HTML, CSS, JavaScript, and Firebase (Firebase Authentication + Cloud Firestore; optional Firebase Hosting).

Scope & architecture:
- Structure files cleanly (e.g., index.html, styles.css, js/firebase-config.js, js/auth.js, js/catalog.js, js/care.js, js/dashboard.js, firestore.rules, and optional firebase.json).
- Seed an Indoor and Outdoor plant catalog (in Firestore on first load or via a seed helper/JSON) with names, botanical names, descriptions, prices, images, light levels, watering intervals, maintenance levels, soil, fertilizer, and care tips.
- Auth (Firebase Auth): Email/password login and registration (plus optional Google sign-in), auth state listener, and account menu showing the signed-in user.
- Storefront & shopping: Indoor, Outdoor, All, and Wishlist tabs; Add to Cart, Buy Now, cart drawer with quantity/remove controls, and Firestore orders collection per user. Buying/ordering auto-adds purchased plants to the user's care collection.
- Smart Plant Recommendation: Client-side scorer filtering/ranking by location (indoor/outdoor), sunlight, watering frequency, and maintenance preferences.
- Plant Care Assistant: Modal or drawer displaying watering schedule, sunlight, soil mix, fertilizer, and care tips for each plant.
- Plant Comparison: Compare up to 3 plants side-by-side on price, category, sunlight, watering cadence, maintenance, and soil.
- Dashboard & Growth Tracker: Per-user Firestore subcollections or scoped documents for owned plants, "Mark Watered Today" reminders, growth logs (height in cm, leaf count, notes, timestamps), and order history.

Security & Firebase rules:
- Use Firebase Web SDK v10+ modular imports.
- Read Firebase config from a dedicated config module / environment replacement—never hardcode secret keys or private credentials.
- Write strict Firestore security rules so `plants` is publicly readable (or admin-writable only) and `users/{userId}/...` (collection, growthLogs, wishlist, orders) is readable/writable only by `request.auth.uid == userId`.
- Do not modify files outside the workspace.

Verification:
- Run a local static server (or Firebase Emulator if installed) and check for syntax/runtime errors.
- Use /browser to verify auth modal, catalog filtering, comparison table, cart/Buy Now, recommender, and locked vs. signed-in dashboard states at desktop and mobile widths.
- Summarize any manual Firebase Console steps needed (enabling Email/Password auth, pasting project config, deploying firestore.rules).