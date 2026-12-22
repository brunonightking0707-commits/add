# Deploy publicly with GitHub + Netlify (no Supabase)

This is a static website. Anyone with the public Netlify URL can visit it. No Supabase, Firebase, database, API key, backend server, npm install, or build command is required.

## 1. Upload to GitHub

1. Extract this ZIP.
2. Create a new empty GitHub repository.
3. Upload the **contents** of this folder directly into the repository root.
4. Commit the files.

The root should contain `index.html`, `app.js`, `styles.css`, `data.json`, `assets/`, `netlify.toml`, and this guide.

## 2. Import into Netlify

1. Sign in at https://app.netlify.com/.
2. Choose **Add new project** → **Import an existing project**.
3. Connect GitHub and select your repository.
4. Confirm the settings:
   - Build command: leave empty
   - Publish directory: `.`
5. Click **Deploy**.

Netlify will give you a public `*.netlify.app` URL. Share that URL with anyone; they can open the tournament website. Every push to the connected Git branch triggers a redeploy.

## 3. Important: how updates work without a backend

- Everyone can browse the deployed website.
- Admin changes are saved only in the browser where the admin makes them. They are not automatically visible to other visitors or devices.
- To publish a tournament update for everyone without a database, edit `data.json` in the GitHub repository and commit/push. Netlify will redeploy the updated site.
- Do not treat the browser-only Admin screen as a shared or secure admin system.

## 4. Test locally (optional)

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.
