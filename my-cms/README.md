# Pages CMS

See the [self-hosting guide](https://pagescms.org/docs/self-hosting/) for GitHub App, database and deployment setup.

The generated `.env.local` contains your local authentication secret. Run `npm install`, then run `npm run setup:github-app`, `npm run migrate -- --local` and `npm run dev`.

Run `npm run build` and `npm start` to serve a production build.
