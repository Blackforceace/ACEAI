# ACE.AI — Beyond Zero Studios

This GitHub-ready front-end starter uses the two supplied official logos:
- `assets/aceai-logo.webp`
- `assets/beyond-zero-studios.webp`

## Included
- Cinematic access screen with the ACE.AI logo
- Beyond Zero Studios logo in the lower-right corner and footer
- Passcode entry (`123202`)
- Image and 15-second video mode selectors
- Detailed mode controls and demo name detection
- Character slot interface (up to 8)
- Saved scenes interface

## Publish with GitHub Pages
1. Create a GitHub repository, such as `ultraaceai`.
2. Upload the contents of this folder, keeping the `assets` folder intact.
3. Open repository **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Add `ultraaceai.com` as the custom domain in Pages and configure the DNS records at your domain registrar using GitHub's current instructions.

## Important
The passcode is checked in browser-side JavaScript and is not secure authentication. Do not use it to protect private content. Real access control needs a server-side authentication service.

This is a front-end prototype. Image/video generation, reference-image uploads, voice generation, persistent key characters, alias management, and saved scene storage still need backend services and AI APIs.
