# package.json

This file lists the packages the project uses and the commands you can run.

Express handles requests to the server. The MongoDB native driver talks to Atlas. Both packages are used by server.js. Mongoose is not needed by this implementation.

Run npm start from the PINZOM folder. The script runs node --tls-max-v1.2 server.js because that command previously connected successfully on this laptop.

The private setting is true to help prevent accidental npm publishing.

Handlebars rendering is a pending evaluation requirement. Its unused package was removed during cleanup. It will need to be installed when that feature is implemented.
