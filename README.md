# Upwork OAuth Callback Site

This is a minimal static site to use as an OAuth Redirect URI for Upwork.

## Deploy on GitHub Pages
1. Create a new **public repo** on GitHub (e.g., `upwork-callback`).
2. Upload `index.html` and `README.md` into the main branch.
3. Go to **Settings → Pages**, set Source to `main` branch, `/ (root)`.
4. After saving, your site will be live at:

   ```
   https://<your-username>.github.io/upwork-callback/
   ```

5. Use that URL in your `.env` as:
   ```
   UPWORK_REDIRECT_URI=https://<your-username>.github.io/upwork-callback/
   ```

When Upwork redirects back, the page shows `?code` and `?state` in a textbox so you can copy it.
