The main backend will receive all the requests from the client and send the requests to the correct containers.
Each request forwarded to the container with three headers:

1. `X_NITT_APP_USERNAME` => string having the username of the user.
2. `X_NITT_APP_NAME` => string having the display name of the user.
3. `X_NITT_APP_IS_ADMIN` => "true" or "false"

The main service listens on different ports - one for each microservice, and one for itself.
The main service has the 'navboard' view, which has URLs for each service. The URLs will differ in the ports.

Based on the port at which the request is incoming, the main service can proxy pass to the appropriate service.

![Architecture](https://docs.google.com/drawings/d/e/2PACX-1vQFhfJQL8vxTCQmRpw_gZf_JgGlwzVfe9qY2QgKJn4q001KZv602z4MSIu4EvjA6ZU1LKKkgzvkgi2D/pub?w=960&h=720)