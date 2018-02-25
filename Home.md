The main backend will receive all the requests from the client and send the requests to the correct containers.
Each request forwarded to the container with three headers:

1. `X_NITT_APP_USERNAME` => string having the username of the user.
2. `X_NITT_APP_NAME` => string having the display name of the user.
3. `X_NITT_APP_IS_ADMIN` => "true" or "false"

For example, if the main backend receives a request like `GET /events`, it will pass it on to the "events" container, on the relevant port along with these three headers. The URL's path will not be changed, and therefore the container will handle the prefixes themselves (`/events` instead of `/` in the events service case, or `/notifications`).

Admin urls will have to be of this format: `/events/admin*` or `/notifications/admin*`. The * is there in order to support multiple admin views if required by the relevant app.