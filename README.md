# Toto Trade mini app (Vercel)

A static Telegram mini app. It has no build step. It talks to your server (Railway) over HTTPS.

```
public/index.html   the mini app (customers and the admin panel at #admin)
public/config.js    the server address (the only file you edit)
public/favicon.svg
vercel.json         serves the app at /toto and sets safe headers
```

## 1. Put it on Vercel
1. Create a GitHub repository and upload this folder (or run `npx vercel` inside it).
2. On vercel.com: **Add New > Project**, import the repository.
3. **Framework Preset: Other.** Leave Build Command empty. Output Directory: `public`.
4. Deploy. You get an address like `https://toto-miniapp.vercel.app`.
5. Open `https://toto-miniapp.vercel.app/toto` once. You should see the app (it needs Telegram to log in).

## 2. Tell the server where the page is
On Railway, set the frontend address your server uses to the Vercel address, with no slash at the end:

    https://toto-miniapp.vercel.app

(It is the value the server passes to Toto as `frontendUrl`.) Redeploy. The bot then opens
`https://toto-miniapp.vercel.app/toto?b=<bot id>` from its buttons.

## 3. Let the page call the server (CORS)
The server must allow the Vercel address as an allowed origin. If the app opens but shows
"Request failed" or a network error, this is almost always the cause. Add the Vercel address
(and your own domain, if you add one) to the allowed origins on the server.

## 4. Check
- In the bot, tap a button that opens the mini app. The home screen should load.
- In the app, open Services, then Profile. If the lists load, the server connection works.
- As owner, open the app and go to `#admin` for the admin panel.

## Changing the server later
Edit only `public/config.js`:

    window.TOTO_CONFIG = { API_URL: 'https://your-server.example.com', BOT_ID: '' };

Push the change and Vercel redeploys. Keep the bot token and database keys on the server, never in this project.

## A custom domain
In Vercel: Project > Settings > Domains. After adding it, update the frontend address on the server
to the new domain and add it to the allowed origins (step 3).
