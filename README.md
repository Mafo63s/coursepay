# Coursepay

Coursepay is a Vue and Express application for booking after-school classes and activities. It uses MongoDB Atlas when configured and keeps a local JSON fallback for development.

## Run locally

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env.local` and set `MONGODB_URI` to your MongoDB Atlas connection string. The application uses the `coursepay` database by default; set `MONGODB_DB_NAME` to override it.
3. Start the server with `npm run dev` (or `npm start`).

The server listens on port `3000` by default and respects the `PORT` environment variable used by Render.

## Deploy to Render

This repository includes a Render Blueprint in `render.yaml`. Create a new Blueprint from the repository, then set `MONGODB_URI` and `GEMINI_API_KEY` when prompted. These secrets are kept in the ignored local `.env.local` file and are not committed. Add the Render service's outbound IPs to your Atlas Network Access list, or configure the appropriate Atlas access policy for your deployment.

## Postman

Import `postman/Coursepay.postman_collection.json` into Postman. Set the collection variable `baseUrl` to your local server or deployed Render service URL (for example, `https://your-service.onrender.com`) and run the requests.

The lesson and homepage images are bundled locally. Their Pexels sources and license are listed in [public/images/COURSEPAY_IMAGE_CREDITS.md](public/images/COURSEPAY_IMAGE_CREDITS.md).


links
https://educlub-after-school-activities-lessons-1.onrender.com
https://educlub-after-school-activities-lessons-1.onrender.com/lessons

https://github.com/Mafo63s/coursepay
https://github.com/Mafo63s/coursepay/tree/main/src

