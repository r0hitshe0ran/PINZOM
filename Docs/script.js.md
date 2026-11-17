# script.js

This file makes the website react when someone clicks, types or submits a form.

It runs in the browser. It sends requests to the server, which handles saved accounts and reviews.

## Asking the server for something

api() calls a PINZOM API route and reads its JSON reply. With no body it uses GET. With a body it normally uses POST. Review editing chooses PATCH, and deletion chooses DELETE.

The browser attaches its same-origin session cookie automatically. This JavaScript does not need the Atlas password or connection string. If the server reports a problem, api() throws an error so the page can explain it.

sessionReady loads the signed-in account. setCurrentUser changes the header link between Log in and My profile. showToast displays short success messages.

## Finding and saving places

buildBakeryCard makes a card from bakery-catalog.js. applyFilters hides cards that do not match the selected category or search words. Typing in search changes the visible list immediately.

Clicking a heart calls POST /api/favorites. The server saves that user's bakery IDs in local JSON. The reply tells the browser which hearts to fill. My profile can show the saved places.

## Forms

The RULES object contains simple checks for names, email addresses, passwords, review text and star selection. Shared listeners call the correct handler for each form.

handleSignup sends the account details and shows the recovery code. handleLogin sends the identifier and password, then opens Profile or the earlier review flow. handleForgot sends the email, recovery code and new password.

Browser checks help people correct mistakes. The server checks again because requests can also be sent without the page.

## Reading reviews

reviewsReady waits for session details and asks GET /api/reviews for the saved reviews. Loading text shows that a request is in progress. A failed request displays an error so it cannot silently look like an empty database.

savedReviews is a temporary list in the current page's memory. Refreshing the page fetches it again from MongoDB through the server.

buildReviewCard shows the writer, date, stars, bakery link and text. The bakery and profile pages also build review cards for their own views.

## Writing and changing reviews

handleReview sends the selected bakery, text and rating. After success it adds the saved review to the page.

addReviewControls adds Edit and Delete only when the review's userId matches the signed-in account ID. The same helper is used on Reviews, bakery details and Profile.

Edit opens a text box and star buttons with the existing values. Save checks the input, disables the editor and sends PATCH. The visible review changes after a successful response. If saving fails, the previous text stays visible and the editor can be retried.

Delete opens a confirmation question. Cancel keeps the review. Confirm sends DELETE with an empty JSON object. The card is removed after success. Errors keep the card visible.

refreshReviewCounts updates counts and empty messages. Backend ownership checks protect reviews as well as the visible controls.

## Other page behavior

Bakery details reads the selected ID from the URL and fills the page. Profile shows account details, favorites and the current user's reviews. Categories changes its selected image and Explore link.

Use my location asks the browser for permission and calculates direct distances from the catalog coordinates. The Google Maps action opens a directions link. Neither action is an implemented external-data fetch for the evaluation.

The home page uses requestAnimationFrame to move dessert picture layers while scrolling. The menu opens on small screens and Escape closes it.

Try the complete flow: log in, find a bakery, save it, post a test review, edit it, refresh, delete it, refresh again and log out.
