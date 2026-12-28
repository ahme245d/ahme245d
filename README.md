# Ahmed Mohamed

Junior front-end developer working in React and TypeScript. Based in Egypt, open to remote roles.

I build front-end apps that hold up against real data: loading and error states a user actually sees, form validation that catches mistakes before the API does, and code I can explain line by line.

## Projects

### AeroCast · Weather and air-quality dashboard

[Live app](https://ahme245d.github.io/aerocast/) · [Repository](https://github.com/ahme245d/aerocast)

A weather dashboard in React 18 and TypeScript, typed end to end: API payloads are normalised into domain types in one place, so components never handle a raw response. Search any city through a debounced autocomplete, then read current conditions, the next 24 hours, a seven-day forecast, and a European AQI breakdown with pollutant levels and a US AQI second scale. Data comes from the Open-Meteo API through TanStack Query, so caching, retries and cancellation come from the query layer rather than hand-written effects. Saved cities, units and theme persist between visits, and the open city lives in the URL so every view is linkable. Every push runs lint, typecheck, tests and a build in GitHub Actions, and `main` deploys to Pages.

### Momentum · Offline-first habit and focus tracker

[Live app](https://ahme245d.github.io/momentum/) · [Repository](https://github.com/ahme245d/momentum)

A PWA that keeps working with the network off. Habits are scheduled per weekday, check-ins live in IndexedDB behind a unique compound index so a day cannot be logged twice, and the focus timer counts down from an absolute deadline so it stays correct in a background tab. Writes are optimistic: the store updates, the write runs, and a failed write rolls the snapshot back instead of telling the user it saved. The service worker is generated at build time from the real file list and precaches the app shell, so a reload with no connection still boots. Unit tests with Vitest, end-to-end tests with Playwright.

### ecommerss · React e-commerce storefront

[Repository](https://github.com/ahme245d/ecommerss)

A storefront built on a REST API. Product listing with pagination, category browsing, cart state in React Context, and a checkout form validated with Formik and Yup. Routing with React Router, data fetching with axios, styling with Tailwind CSS, deployed to GitHub Pages.

## Tools I use

- **Language:** TypeScript (strict), JavaScript (ES2022), HTML, CSS
- **Framework:** React 18, React Router, Context API, TanStack Query
- **Data:** REST APIs, IndexedDB, localStorage, service workers
- **Styling:** Tailwind CSS, CSS Modules
- **Forms:** Formik, Yup
- **Testing:** Vitest, React Testing Library, Playwright
- **Build and tooling:** Vite, ESLint, Git, GitHub Actions, GitHub Pages

## What I'm working on

- Accessibility: keyboard paths and screen-reader announcements in the apps above.
- Larger React codebases: where state boundaries sit, and when a store stops being enough.
- Backend basics, so the APIs I build against are ones I could also write.
