# forgot-password.html

This page lets you choose a new password using your recovery code.

Enter the account email, the recovery code shown at signup, and a new password. script.js sends them to POST /api/reset-password.

The server reads the account from MongoDB and checks the recovery code against its saved hash. If it matches, the server saves a new password hash in MongoDB and ends that account's current server sessions.

The page then offers a link to log in again. The old password should fail and the new password should work.

This project uses a recovery code. It does not send a password-reset email. Use a synthetic account to demonstrate this in the evaluation.
