# PINZOM explained in simple words

PINZOM helps people find dessert places and cafes, save favorites and share reviews.

Each Markdown file explains the source file with the same name. For example, server.js.md explains server.js. These guides contain no private settings or saved account records.

## How the project works

The browser shows HTML pages. CSS controls their appearance. script.js reacts to clicks and sends API requests. Node runs server.js on the laptop. Express handles those requests. MongoDB Atlas stores accounts and reviews.

When you post a review, the browser sends its words and stars to the server. The server checks your session and the input, saves the review in MongoDB, and sends a reply. The page shows the review after success.

## Where information lives

- Account details and salted password/recovery hashes are in pinzom.users in Atlas.
- Review records are in pinzom.reviews in Atlas.
- Favorite bakery IDs are in data/favorites.json on this laptop.
- Bakery names, addresses and example ratings are in bakery-catalog.js.
- Sessions are in server memory. An HttpOnly browser cookie refers to a session.
- .env holds private connection settings and is excluded from Git.

Accounts survive closing the browser because MongoDB stores them. Restarting the Node server clears its sessions, so you may need to log in again. The current backend never stores account or review records in local JSON.

## Start the app

Use the installed Node 24 runtime. From the PINZOM folder run npm start, then open http://127.0.0.1:3000. On a new machine, run npm ci first to install the locked dependencies.

The start command includes the TLS option previously verified on this laptop. Atlas TLS handshakes have still failed intermittently. If startup fails, check the PINZOM project's IP access list and cluster availability. Never share .env or your password.

## Evaluation words

Node runs JavaScript on the server. Express handles API routes. JSON is a text format for saved records. MongoDB stores documents in collections. Atlas hosts MongoDB online. CRUD means Create, Read, Update and Delete.

POST /api/reviews creates a review. GET /api/reviews reads reviews. PATCH /api/reviews/:id changes the owner's text and stars. DELETE /api/reviews/:id removes the owner's review. A missing or other user's review returns 404 for edits and deletion. Guests receive 401 for protected operations.

POST /api/favorites saves or removes favorite bakery IDs in local JSON. GET /api/session returns public account details and those saved IDs, demonstrating local save/fetch behavior.

## Verified and pending

Nine accounts were transferred successfully and are visible in Atlas. Updated server startup and the homepage, session and review read APIs passed live checks. Review CRUD and the Edit/Delete interface passed earlier live and browser tests. Account behavior also passed isolated synthetic checks. An independent comparison of every migrated password hash was attempted but failed to connect.

Handlebars rendering and external API fetch-and-display are still pending. The unused Handlebars package was removed during cleanup and must be added when that feature is built. Menus, friend activity and personalized recommendations are future features.

## Practice the demonstration

Start the server and log in. Open Explore, save a place and show it on My profile. Post a clearly labelled test review, edit it, refresh, delete it and refresh again. Log out and confirm ownership controls disappear. Show the Atlas collections and local favorites file while keeping credentials private.
