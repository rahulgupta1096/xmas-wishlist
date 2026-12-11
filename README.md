# Family Christmas Wishlist

A small web app for the family to keep gift wishlists for the four kids (A, M, S, K).

- Add or remove a gift, with an optional purchase link and note, for any of the kids
- See every kid's list, or filter to one kid
- Claim a gift (it gets crossed off and shows who claimed it), or unclaim it

Everyone who opens the link sees the same list, and changes show up live.

## Setup

The shared list is stored in a free Firebase Firestore database.

1. Go to https://console.firebase.google.com and create a project (Google Analytics can be off).
2. In the project, open **Build → Firestore Database → Create database**. Pick a location and start in **production mode**.
3. On the Firestore **Rules** tab, paste the rules below and click **Publish**.
4. Go to **Project settings** (gear icon) → **Your apps** → the **</>** (Web) button. Register the app and copy the `firebaseConfig` values into `firebase-config.js`.
5. Turn on GitHub Pages: in the repo, go to **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` / root, and save.

### Firestore rules

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /gifts/{id} {
      allow read: if true;
      allow create: if request.resource.data.kid in ['A','M','S','K']
                    && request.resource.data.name is string
                    && request.resource.data.name.size() <= 120;
      allow update: if request.resource.data.diff(resource.data).affectedKeys()
                      .hasOnly(['claimedBy', 'claimedAt']);
      allow delete: if true;
    }
  }
}
```

Anyone with the link can view and edit the list, so share the link only with family.
