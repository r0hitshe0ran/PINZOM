# PINZOM project report

## Problem and proposed solution

Students arriving at a new campus may know very little about nearby bakeries, and recommendations are often scattered across conversations. PINZOM focuses discovery on cakes, pastries, donuts and cookies. A visitor can browse categories, search for a bakery, review its listing and open directions. Signed-in users can save bakeries and write or manage their reviews.

## Implementation

| Layer | Responsibilities |
| --- | --- |
| HTML and CSS | Ten pages, shared navigation, responsive layouts, cards and forms |
| Browser JavaScript | Search and category filtering, DOM rendering, form validation, session-aware controls and API requests |
| Catalog | Bakery data and images used in Explore and Bakery Details |
| Node.js and Express | Static assets, accounts, sessions, reviews and favorites |
| MongoDB Atlas | Accounts and reviews on the current main branch |
| Local JSON | Favorites in the configured server data directory |

The work progresses from HTML/CSS and Figma to JavaScript interactions and persistence. The Notion plan also mentions friend activity, notifications and personalized recommendations as ideas. The current implementation centers on browsing, accounts, community reviews and favorites.

## Demonstration

Start on Discover, choose a dessert, search Explore, inspect a bakery and open its directions. Sign in with a test account, save a bakery, publish a review and confirm the review appears. Check the saved bakery on Profile, then edit or remove the review.

[Live site](https://pinzom.vercel.app/) · [Project plan](https://turquoise-galley-d50.notion.site/) · [Design documentation](PINZOM_Design.md)
