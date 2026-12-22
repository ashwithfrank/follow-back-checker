# Follow-back checker

See which Instagram accounts you follow that don’t follow you back. No login, no password, no upload.

**Live site:** https://ashwithfrank.github.io/follow-back-checker/

## Use it
1. In Instagram’s Accounts Center, open **Your information and permissions** and export your information.
2. Select **Followers and following**, **All time**, **JSON**.
3. Load the ZIP on the site. You can also load the individual files or paste two username lists.

## Features
- Reads ZIP, JSON and HTML exports
- Search and copy results, open each profile
- Single file, works offline, top bar with a light/dark toggle

## Privacy
Everything runs in your browser. The page’s Content-Security-Policy blocks it from loading or sending data in the background. Never commit your export to Git.

## Run locally
Download the repo and open `index.html`.

## Host on GitHub Pages
1. Create a public repo named `follow-back-checker`.
2. Push these files:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial release"
   git remote add origin https://github.com/ashwithfrank/follow-back-checker.git
   git push -u origin main
   ```
3. In **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

## Limits
Instagram can change its export format. Deactivated or renamed accounts may affect results. Not affiliated with Instagram or Meta.

## Credits
Includes [JSZip](https://github.com/Stuk/jszip) 3.10.1, used under its MIT license (see `THIRD_PARTY_LICENSES.md`).

## License
MIT
