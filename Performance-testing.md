# Setup

* nvm use 9
* npm i -g local-web-server
* npm run build:pp
* cd public/ && ws --https --compress


# Results

## Initial results

### Prod results

Initial score (before any performance optimizations) on production:
Performance Index 40
First Meaningful Paint 5340ms

Score with jpg/webp & multiple sizes on production:
Performance Index 64
First Meaningful Paint 5210ms
Most important opportunity: offscreen images, so focus on lazy loading 

Score with LazyCard v1 on production:
Performance Index 89
First Meaningful Paint 1670ms

### Local results

Old results (source https://github.com/mdvanes/mdworld-jackson/issues/13)

* App scores low on performance audit with Lighthouse. Score 42 with first meaningful paint after 4960 ms
* Without any post previews: Score 72 with first meaningful paint after 2180 ms
* Without any post previews, without mappings: Score 72 with first meaningful paint after 2190 ms
* With post previews, but all the same cover images: Score 48 with first meaningful paint after 4830 ms
* With post previews, but no cover images: Score 53 with first meaningful paint after 4580 ms
* Only normal post previews (not retro), but no cover images: Score 57 with first meaningful paint after 4590 ms
* Only normal post previews (not retro), only Card/CardText: Score 72 with first meaningful paint after 2240 ms
* Only normal post previews (not retro), minus Media: Score 54 with first meaningful paint after 4580 ms
* Only normal post previews (not retro), minus GatsbyLink: Score 58 with first meaningful paint after 4540 ms
* Only normal post previews (not retro), minus CardTitle (w avatar): Score 67 with first meaningful paint after 2450 ms

## After optimizations

Run locally without performance optimization (one resolution, full-size PNG, no lazy loading): *73 / FMP 4150ms*

Overview with only cover images, no text, Webp, one resolution, no lazy loading: *69 / FMP 4820ms* (property size images 3660ms, offscreen images 2060ms)

Overview normal with 2 sizes webp & jpg
Performance Index 67
FMP 4900ms


