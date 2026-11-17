# profile.html

This page shows information for the signed-in person.

GET /api/session returns the public account details and saved bakery IDs. The page shows the name, email, join date, saved places and that user's reviews.

Account details come from MongoDB. Favorite bakery IDs come from data/favorites.json. Reviews come from MongoDB. The browser puts these pieces together on this page.

Your own reviews have the same Edit and Delete controls as the Reviews and bakery pages. A guest sees a prompt to log in.

Logout sends POST /api/logout. The server forgets the session, clears its cookie and the browser returns to Login. Logging out does not delete the account, favorites or reviews.

Try it: save a place on Explore, visit My profile, then remove the favorite using its heart button.
