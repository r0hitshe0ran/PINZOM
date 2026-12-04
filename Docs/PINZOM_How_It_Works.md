# How PINZOM works

| Screen | What to show |
| --- | --- |
| Discover and How It Works | Introduce the product and the discovery flow |
| Categories and Explore | Filter the catalog, search and open a bakery |
| Bakery Details | Read details and reviews, open directions or save a bakery |
| Sign Up, Log In and Reset Password | Demonstrate forms and the account states |
| Reviews | Choose a bakery, set a rating and submit feedback |
| Profile | Revisit saved bakeries and manage reviews |

## Data flow

The Reviews page sends the bakery, rating and review text through the browser script to `POST /api/reviews`. The server checks the user session and validates the request, then stores the review in MongoDB. Views fetch the updated review list. Review edits and removals use `PATCH` and `DELETE` on `/api/reviews/:id`, with a check that the signed-in account owns the review.

Favorites use `POST /api/favorites`. The server toggles the selected bakery ID in its local favorites store and returns updated account state. This state drives the favorite button and the profile.

## Source files

`bakery-catalog.js` defines bakery listings. `script.js` connects the UI to events, the catalog and API. `style.css` supplies shared styles. `server.js` handles backend routes. Existing per-file notes in the repository's `Docs` folder describe the snapshot they accompanied. The current main branch uses MongoDB for accounts and reviews.
