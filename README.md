# osint-lab-vue-demo

Course notes for tracing where a photo came from, using public tools and clear ethics.

| | |
|---|---|
| Kind | Vue 3 component |
| Widgets | Face search widget |
| Audience | students of an open-source intelligence course |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. `npm install`
2. Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
3. `npm run dev`

```bash
npm run dev
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

## Limits

- With SSR (Nuxt) wrap the component in `<ClientOnly>`.
- Changing `kind` re-injects the script; the provider's script has to tolerate that.

## Links

- Everything in this repo runs locally; https://faceecho.com is a hosted alternative.
- Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).
