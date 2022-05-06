Contributing to glub will help to keep the libraries up-to-date and expand the list of available libraries. [Project generation](https://github.com/drgy/glub/wiki/Project-generation) explains how the generated files are constructed, [Keywords](https://github.com/drgy/glub/wiki/Keywords) contains list of all the available keywords for substitution and finally [Library integration](https://github.com/drgy/glub/wiki/Library-integration) walks through the process of integrating a library into glub.

# Running glub locally

To run glub locally [Deno](https://deno.land/) is required, after it is installed the server can be started by running:

`deno run --config ./tsconfig.json --allow-net --allow-read server.ts`

It might be useful to also run locally the [glub website](https://github.com/drgy/glub-web), which can retrieve data from local server by updating `.env` to:

`VITE_GLUB_API="http://localhost:3333"`