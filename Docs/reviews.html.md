# reviews.html

This page shows community reviews and lets signed-in users write one.

To post a review, choose a bakery, choose one to five stars and enter 10 to 2000 characters. The browser sends the values to POST /api/reviews. The server checks them and saves the review in MongoDB.

Your own review has Edit and Delete buttons. Edit opens the current words and rating. Save changes sends PATCH. Delete asks you to confirm, then sends DELETE with an empty JSON object. The display changes after the server confirms success.

Loading and error messages tell you whether saved reviews could be fetched. A database error must not be mistaken for an empty list.

Three sample cards are also written directly into this HTML file. They are labelled Demo review. They can appear even if MongoDB has no saved reviews.

Try it: create a clearly labelled test review, edit it, refresh, then delete it and refresh again.
