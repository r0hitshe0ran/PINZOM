# bakery-catalog.js

This is the shared list of bakeries and cafes.

Each place has an ID, name, category, description and location details. Some places also have a photo, website or example rating. An ID is a short value that lets the app tell two records apart.

Explore uses this list to make its cards. Categories counts places in each group. The review form uses it to show bakery choices. The server checks this same list before accepting a review.

findCatalogBakery looks for a place by its ID or name. Both the browser and server can use this file.

Example: a link ending in bakery.html?id=fifth-avenue-cafe-bakery tells the details page which place to show.

These places and example ratings are written into the project. They are not fetched from an outside service. Ratings do not automatically become an average of user reviews.
