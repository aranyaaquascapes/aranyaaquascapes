# Aranya Aqua Scapes — website

A fast, single-page aquarium shop with:

- Animated hero (swimming fish, rising bubbles — tap the hero to make bubbles)
- Category tiles + tabs, search and sort
- Product cards with stock badges, discount %, quick-view popup
- Cart drawer → order sent on **WhatsApp** with item list and total
- Services, contact and WhatsApp enquiry form
- **Admin panel** (footer → "Admin login", or open `yoursite/#admin`):
  - Add / edit / delete products: photo, name, category, price, MRP, stock, unit, badge, description
  - When logged in, every product on the shop page shows an **✎ Edit** button, so you can edit straight from the front end
  - Quick stock −1 / +1, low-stock and stock-value summary
  - Store settings: WhatsApp number, phone, email, address, hours, Instagram, Maps link, home headline
  - Backup / restore catalogue as JSON
- **Back to main page** button (floating, and in the admin bar)

Files: `index.html` (the whole app) and `logo.png`.

---

## 1. Put it online free with GitHub Pages (no terminal needed)

1. Sign in at github.com → **New repository** → name it e.g. `aranya-aqua-scapes` → Public → Create.
2. Click **Add file → Upload files**, drag in `index.html`, `logo.png` and this `README.md` → **Commit changes**.
3. Go to **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. After about a minute your site is live at
   `https://<your-github-username>.github.io/aranya-aqua-scapes/`

At this point the site runs in **demo mode**: the admin password is `aranya123`
and edits are saved only in the browser you edit from. Do step 2 so edits show for every customer.

## 2. Make admin edits live for everyone (Firebase, free Spark plan)

GitHub Pages only serves files, so product data is kept in Firebase Firestore (free tier is plenty for a shop catalogue).

1. Go to console.firebase.google.com → **Add project** (e.g. `aranya-aqua`). Google Analytics is optional.
2. **Build → Firestore Database → Create database** → choose a region near you (e.g. `asia-south1` Mumbai) → *Start in production mode*.
3. **Firestore → Rules** tab → replace everything with the rules below → **Publish**.
   Replace the email with your own admin email.

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read: if true;
         allow write: if request.auth != null
                      && request.auth.token.email == "youradmin@gmail.com";
       }
     }
   }
   ```

4. **Build → Authentication → Get started → Email/Password → Enable**.
   Then **Users → Add user** with the same admin email and a strong password.
5. **Authentication → Settings → Authorized domains → Add domain**: `<your-github-username>.github.io`
6. **Project settings (gear) → General → Your apps → Web (`</>`)** → register app → copy the `firebaseConfig` object.
7. On GitHub open `index.html` → pencil (Edit) → find

   ```js
   const FIREBASE_CONFIG = null;
   ```

   and replace `null` with your config, for example:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "aranya-aqua.firebaseapp.com",
     projectId: "aranya-aqua",
     appId: "1:1234567890:web:abcdef"
   };
   ```

   → **Commit changes**. (The Firebase web config is meant to be public; the Firestore rules are what protect your data.)
8. Open `yoursite/#admin`, log in with the admin email and password.
   The catalogue starts empty: go to **Backup → Reset to sample catalogue** to load the sample items, then edit them,
   or add your own products. Fill **Store settings** (WhatsApp number with country code, e.g. `919876543210`).

Every change you save appears instantly for all visitors.

### About photos
Photos are resized to max 900 px and compressed to about 250 KB in the browser, then stored inside the product record.
No paid storage bucket is needed. Firestore's free tier gives 1 GiB storage and 50,000 reads a day.

## 3. Optional
- **Custom domain** (e.g. `aranyaaquascapes.in`): GitHub → Settings → Pages → Custom domain, then add that domain in Firebase Authorized domains too.
- **Change services text or categories**: edit the `CATS` list or the services array in `index.html`.
- **Demo password**: change `DEMO_PASSWORD` in `index.html` (only used before Firebase is connected).
