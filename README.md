# Atlas for Rust

"Atlas for Rust" is a desktop Electron + Vue2 app for interacting with Rust game servers via the Rust+ companion protocol.

## Project summary

- Electron app with Vue 2 UI
- Backend uses Rust+ protobuf messages (`rustplus.proto`) and remote server management
- Map rendering via Leaflet
- Storage via `electron-store`
- Push notifications handled with `@liamcottle/push-receiver`, FCM + Expo integration

## Key features

- Server connect/pairing UI
- Server list and status
- Rust in-game item search and vending management
- Live player/location updates on map
- Notification handling for events
- Config persistence and safe cross-platform behavior

## Install dependencies

```sh
npm ci
```

> On first install, `electron-builder install-app-deps` runs via `postinstall`.

## Development

```sh
npm run serve          # run Vue web app
npm run electron:serve # run Electron app in development mode
```

## Build

```sh
npm run build          # Vue production build
npm run electron:build # Build production desktop application
```

## Project structure

- `src/`: Vue app and Electron startup
  - `App.vue`, `main.js`, `background.js`, `preload.js`
  - `components/`: Vue components including server flow and modals
  - `js/ipc`: electron IPC handlers for Rust companion + notifications
  - `js/datastore`: config + server store abstractions
  - `items.json`: Rust item metadata
- `public/`: assets, static files, and `rustplus.proto`
- `tools/RustAssetManager.js`: asset helper script

## Dependencies

- Vue 2, Vue Router style components
- TailwindCSS via `vue-cli-plugin-tailwind`
- Leaflet (`vue2-leaflet`) for map view
- `protobufjs`, `json-bigint` for Rust+ protocol messages

## Notes

- Electron `main` entrypoint: `src/background.js`
- Renderer entrypoint: `src/main.js`
- The app seems intended for Rust game server owners who use Rust+ mobile companion API

## Contributing

- Fork and create feature branches
- Keep Vue and Electron versions aligned with `package.json`

## License

MIT (confirm/add your project license file as needed)
