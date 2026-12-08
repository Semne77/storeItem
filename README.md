# storeItem

An iPhone app for keeping a separate shopping list for each store you visit. I built this app because I got tired of forgetting to buy important ingredients for meal prep, and other note-taking apps, like Apple Notes, make you tap a couple of extra times before you can start typing. In storeItem, you can type right away. Write items in a quick note, send them to a store, and open that store's list when you get there.

I built it end to end: the mobile app, the REST API behind it, and the deployment.

> **Status:** Beta testing through Apple's TestFlight. App Store release planned.

## Screenshots

<p>
  <img src="screenshots/note.png" alt="Quick note screen" width="200">
  <img src="screenshots/stores.png" alt="Stores screen" width="200">
  <img src="screenshots/store-list.png" alt="Shopping list for one store" width="200">
  <img src="screenshots/profile.png" alt="Profile screen" width="200">
</p>

## Features

- Sign up and log in, with a **Stay logged in** option
- Type a quick note, one item per line, and send the whole list to a store
- Add, search and delete stores
- Search a store's list, tick items off, remove one or clear them all
- Change name, email or password, or delete the account and all its data

## Repositories

| Part | Repository | Built with |
| --- | --- | --- |
| Mobile app (frontend) | [storeItem-mobile](https://github.com/Semne77/storeItem-mobile) | React Native, Expo, TypeScript |
| API (backend) | [storeItem-backend](https://github.com/Semne77/storeItem-backend) | Go, Gin, SQLite, Docker |

Each repository has its own README with setup instructions and details.

## How it fits together

```
iPhone app                    Go API (Docker, on Railway)
React Native + Expo   ──────▶  Gin routes and JWT auth
                      HTTPS            │
Login token kept in                    ▼
the iOS Keychain               SQLite on a persistent volume
```

## Highlights

- **Authentication:** passwords are hashed with bcrypt, and the API issues JWTs that the app stores in the Keychain. An expired token sends the user back to the login screen.
- **Data safety:** multi-step changes such as deleting a store or an account run in database transactions.
- **Deployment:** a multi-stage Docker build runs database migrations on startup, with the database kept on a volume so it survives redeploys.
- **Release:** iOS builds are made and submitted to TestFlight with EAS.
- **Design:** screens are built from Figma designs.
