# Route Posts — Social Media Web App

A responsive social media web app built with **React 19 + TypeScript**. Users can register, share posts with images, interact with each other's content, follow people, and get notified — all backed by the Route Academy REST API.

> Built as a project for the Route Academy Full Stack diploma.

**Live demo:** [social-app-tau-eosin.vercel.app](https://social-app-tau-eosin.vercel.app)

## Screenshots

| Feed | Community |
| :---: | :---: |
| ![Feed](docs/feed.png) | ![Community](docs/community.png) |

| My Posts | Saved Posts |
| :---: | :---: |
| ![My Posts](docs/my-posts.png) | ![Saved Posts](docs/saved-posts.png) |

| Profile | Notifications |
| :---: | :---: |
| ![Profile](docs/profile.png) | ![Notifications](docs/notifications.png) |

## Features

**Authentication**
- Register and login forms with schema validation (React Hook Form + Zod)
- Token-based auth with protected routes (signed-in only) and guest-only routes (login / register)
- Session survives page refresh

**Posts**
- Home feed with infinite scroll (more posts load automatically as you scroll)
- Create, edit and delete posts, with optional image upload
- Like, bookmark (Saved page) and share posts
- Emoji picker and image lightbox
- Post details page

**Comments**
- Comments and nested replies, with "load more" pagination

**Social**
- User profiles with their posts
- Follow suggestions and follow / unfollow
- Notifications page with infinite scroll and an unread badge in the navbar (refreshes every 30 seconds)
- Community page (all posts) and My Posts page

**Account**
- Change password from the settings page

**UI**
- Fully responsive layout (mobile, tablet, desktop)
- Loading states, toast notifications and error handling for every request

## Tech Stack

| Area | Tools |
| --- | --- |
| Framework | React 19, TypeScript, Vite |
| Routing | React Router (`createBrowserRouter`, nested layouts) |
| Server state | TanStack Query (queries, mutations, cache invalidation, infinite loading) |
| HTTP | Axios instance with a request interceptor that attaches the token |
| Forms and validation | React Hook Form, Zod |
| Styling and UI | Tailwind CSS 4, HeroUI |
| Extras | React Hot Toast, date-fns, emoji-picker-react, yet-another-react-lightbox |

## Getting Started

**Prerequisites:** Node.js 20 or newer.

```bash
# 1. Clone the repository
git clone https://github.com/Moustafa-Kamel/social-app.git
cd social-app

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

The app reads the API address from an environment variable. The repository already includes `.env.development` and `.env.production` with the public API URL:

```env
VITE_BASE_URL=https://route-posts.routemisr.com
```

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check with `tsc` and create a production build |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

The code is organized by feature, so everything related to one part of the app lives together.

```text
src/
├── app/
│   ├── providers/      # Auth context and React Query provider
│   └── router/         # Route definitions, ProtectedRoute, AuthProtected
├── features/
│   ├── auth/           # Login and register: forms, schemas, API calls
│   ├── posts/          # Feed, create post, post card, hooks
│   ├── comments/       # Comments and replies
│   ├── notifications/
│   ├── profile/
│   └── users/          # Follow suggestions, change password
├── pages/              # One component per route
├── Components/         # Shared layout (navbar, sidebar) and UI pieces
├── lib/axios.ts        # Axios instance and interceptor
└── utils/              # Helpers (error messages, time formatting, ...)
```

Each feature follows the same pattern: `*.api.ts` (requests) → `*.hooks.ts` (React Query) → `components/` (UI) → `*.types.ts` (TypeScript types).

## Deployment

Deployed on **Vercel**. Because this is a single-page app, `vercel.json` rewrites every path to `index.html` so that direct links and page refreshes work:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/" }]
}
```

## Roadmap

- Automatic logout when the session token expires (401 handling in the Axios interceptor)
- Route-level code splitting with `React.lazy` to reduce the initial bundle size
- Unit and integration tests

## API

This project uses the Route Academy Posts API: <https://route-posts.routemisr.com>

## Author

**Moustafa Kamel**
[LinkedIn](https://www.linkedin.com/in/moustafa-kamel-b9558a350/) · [GitHub](https://github.com/Moustafa-Kamel)
