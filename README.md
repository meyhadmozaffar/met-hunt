# Met Scavenger Hunt

Team scavenger hunts at The Met. Players sign in with Google or an email link,
join a team, and their profile keeps every hunt they've played.

- `public/index.html`: the app (served by Firebase Hosting)
- `firestore.rules`: database security rules
- `.github/workflows/deploy.yml`: deploys both to Firebase Hosting on every push to `main`
- `site/`: published to GitHub Pages by `.github/workflows/pages.yml`
  - `site/bucky/`: Bucky's Birthday Tour, its own app at https://meyhadmozaffar.github.io/met-hunt/bucky/
    (guests sign in anonymously; open it once with `#host` to create the shared hunt)

The web API key is not stored in this repository. The deploy workflow adds it
from the `FIREBASE_WEB_API_KEY` secret.
