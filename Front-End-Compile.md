md# ChurchLink

A Vite + React application built with TypeScript and Tailwind CSS.

## Prerequisites

- Node.js (v16 or higher)
- npm (Node Package Manager)

## Installation


1. Install dependencies: from dir /frontend/web/churchlink


```bash
npm install
```

## Environment Setup

1. Copy the environment example file:
```bash
cp .env.example .env
```

2. Configure Firebase variables:
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Tai shared console details earlier
   - Link to project [project](https://console.firebase.google.com/project/ssbc-9ef2d/settings/general/web:NDkxODllZGItM2ZhMC00YTE2LWIwOTQtNGJiZTM0MzNjMzk2)
   - Find the Firebase configuration object (firebaseConfig)
   - Copy each value to its corresponding variable in your `.env` file:
     - `VITE_FIREBASE_API_KEY`
     - `VITE_FIREBASE_AUTH_DOMAIN`
     - `VITE_FIREBASE_PROJECT_ID`
     - `VITE_FIREBASE_STORAGE_BUCKET`
     - `VITE_FIREBASE_MESSAGING_SENDER_ID`
     - `VITE_FIREBASE_APP_ID`
     - `VITE_FIREBASE_MEASUREMENT_ID`

3. Note on VITE_ prefix:
   - All environment variables in this project must start with `VITE_`
   - This is a Vite-specific requirement - Vite only exposes environment variables prefixed with `VITE_` to your application code
   - This is a security measure to prevent accidentally exposing sensitive server-side variables to the client
   - This also means these variables are much less sensitive than the backend service account ones. They get compiled to client code anyways. 
   - Variables without the `VITE_` prefix will not be accessible in your code at all
   - Example:
     ```
     VITE_API_KEY=123    // ✅ Accessible in your code
     API_KEY=123         // ❌ Not accessible in your code
     ```

## Development

To start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173` by default.

## Build

To create a production build:
```bash
npm run build
```

## Technology Stack

- [Vite](https://vitejs.dev/) - Next Generation Frontend Tooling
- [React](https://reactjs.org/) - A JavaScript library for building user interfaces
- [TypeScript](https://www.typescriptlang.org/) - JavaScript with syntax for types
- [Tailwind CSS](https://tailwindcss.com/) - A utility-first CSS framework

## Important Notes

- Never commit your `.env` file to version control
- Always use `.env.example` as a template for required environment variables
- Make sure all Firebase configuration values are properly set before running the application

