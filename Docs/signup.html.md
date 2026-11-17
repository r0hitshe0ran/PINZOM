# signup.html

This page creates an account.

The form asks for your name, email, password and agreement to the terms. script.js checks the form, then sends it to POST /api/signup.

The server checks the input again. It makes salted hashes of the password and a new recovery code. A hash is a value used to check your secret later without saving the original text.

New accounts are saved in MongoDB, in pinzom.users. The server signs you in and the page shows a recovery code. Save that code if you want to use password recovery later.

An email already in the database is rejected. Keep real passwords and recovery codes private.

Existing accounts are available in pinzom.users in Atlas.
