# login.html

This page signs an existing account in.

Enter your email or full name and your password. The browser sends them to POST /api/login.

The server finds the account in MongoDB. It checks the supplied password against the saved salted hash. If the check passes, it creates a session.

A session lets later requests show that you are signed in. The browser stores an HttpOnly cookie for this purpose. JavaScript cannot read that cookie. Passwords are not placed in it.

After login, the page opens My profile. If you came from a review form, it can return you to that bakery's review flow.

Closing the browser does not delete the account in MongoDB. Restarting the Node server clears the in-memory sessions, so you may need to sign in again.
