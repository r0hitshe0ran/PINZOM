# bakery.html

This page shows one bakery or cafe.

The same HTML file works for many places. The ID in the URL tells script.js which catalog entry to use. JavaScript fills in the name, address, description and available image.

You can open directions, visit a website when one is available, save the place or write a review. The Write a review link carries the selected bakery into the review form.

Saved reviews come from GET /api/reviews. The page shows the reviews for this place. Your own saved reviews have Edit and Delete buttons. Other people's reviews do not show those controls.

Try it: open a place from Explore, post a test review, then return here. Edit the review and refresh to check the result.

A place with an unknown ID shows Bakery not found. This page currently uses browser JavaScript to fill its details. Handlebars rendering is still pending.
