Contributing to glub will help to keep the libraries up-to-date and expand the list of available libraries.

# Running glub locally

To run glub locally [Deno](https://deno.land/) is required, after it is installed the server can be started by running:

`deno run --config ./tsconfig.json --allow-net --allow-read server.ts`

It might be useful to also run locally the [glub website](https://github.com/drgy/glub-web), which can retrieve data from local server by updating `.env` to:

`VITE_GLUB_API="http://localhost:3333"`