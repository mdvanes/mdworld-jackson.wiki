# Setup

* nvm use 9
* npm i -g local-web-server
* npm run build:pp
* cd public/ && ws --https --compress


# Results

See old results here: https://github.com/mdvanes/mdworld-jackson/issues/13

Run locally without performance optimization (one resolution, full-size PNG, no lazy loading): 73 / FMP 4150ms

Overview with only cover images, no text, Webp, one resolution, no lazy loading: 69 / FMP 4820ms (property size images 3660ms, offscreen images 2060ms)