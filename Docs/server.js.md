# server.js


This is the program running on your laptop that handles requests from the website.

## The words you need

Node.js runs JavaScript outside the browser. Express helps the Node program handle requests. An API route is an address for asking the server to do a job. MongoDB saves records. Atlas hosts MongoDB online.

## Where information is saved now

Accounts are stored in the users collection of the pinzom database. Reviews are stored in its reviews collection. Favorite bakery IDs are stored in data/favorites.json for the local JSON part of the evaluation.

Only favorite bakery IDs are saved locally. Accounts and reviews are fetched from MongoDB.

## Starting the program

start() reads local favorites, loads private settings from .env, connects to Atlas and creates unique indexes. Indexes help prevent duplicate user IDs and emails. It then listens on 127.0.0.1, using port 3000 unless PORT changes it.

Run npm start. Restart the Node process after changing server code.

## Creating an account

signup() checks the name, email, password and terms. hashSecret() creates salted password and recovery-code hashes. The original password is not saved. The account is inserted into MongoDB. A duplicate email receives HTTP 409.

The response contains public account details and a new recovery code. publicUser() selects safe account fields so password hashes stay on the server.

## Signing in and staying signed in

login() finds an account in MongoDB and checks its password with verifySecret(). startSession() creates a temporary session kept in server memory. The browser receives an HttpOnly session cookie.

currentUser() uses the session to look up the latest account in MongoDB and adds its locally saved favorite IDs. requireUser() rejects a request when no signed-in account is available.

An account survives closing the browser because MongoDB keeps it. The cookie can also keep you signed in while the server session is valid. Restarting the server clears these in-memory sessions.

## Changing a password

resetPassword() checks the email and recovery code, saves the new password hash in MongoDB and ends the account's sessions. The old JSON account file is never updated.

## Saving a favorite

favorite() checks the signed-in account and bakery ID. It adds or removes that bakery ID in favorites.json and returns the updated public account view. The local file contains user IDs and bakery IDs, with no passwords or recovery hashes.

writeData() writes a temporary file and renames it after the write succeeds. updateData() queues changes within this server process so simultaneous favorite clicks do not overwrite each other. loadData() reads the saved array at startup.

## Review CRUD

CRUD means Create, Read, Update and Delete.

- POST /api/reviews creates a review and returns 201.
- GET /api/reviews reads saved reviews and returns 200.
- PATCH /api/reviews/:id changes the owner's text and rating and returns 200.
- DELETE /api/reviews/:id removes the owner's review and returns 200.

Create needs bakeryId, text and rating. Update needs text and rating. Delete requires an empty JSON object. Body-bearing requests use Content-Type application/json.

Text must contain 10 to 2000 characters and rating must be an integer from 1 to 5. A guest receives 401. Updating or deleting a missing review or someone else's review receives 404. The server enforces ownership even if someone bypasses the buttons.

## Other routes

- GET /api/session returns the signed-in public account or null.
- POST /api/signup creates an account.
- POST /api/login starts a session.
- POST /api/logout ends a session.
- POST /api/reset-password changes a password with a recovery code.
- POST /api/favorites saves or removes a bakery ID locally.

servePage() sends allowed HTML, CSS, JavaScript and image files. Private data and .env are outside that list. readBody() checks and parses small JSON request bodies. sendJson() sends the server's response.

## Current limits

Handlebars page rendering and an external data feature are still pending. Startup and read-only APIs passed live checks. Atlas TLS connections have failed intermittently. Local favorites use a single-process write queue.
