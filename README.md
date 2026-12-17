# BarelyBranded (BAA-202)

A free, public tool that lets anyone build their own brand style guide through a guided questionnaire, then download:

1. A brand guide for people (HTML, printable to PDF)
2. A plain-text brief for Claude, so it can rewrite documents in the brand's voice and layout
3. A logo file (if one was uploaded or a draft concept was made)

It is a single static file: `index.html`. No build step, no backend, no accounts. Progress is saved in the visitor's own browser (localStorage). Nothing is sent anywhere.

## Run locally
Double-click `index.html`, or serve the folder (`npx serve .`).

## Deploy (GitHub + Cloudflare Pages)
1. Create a GitHub repo and push this folder.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Select the repo. Framework preset: None. Build command: leave empty. Build output directory: `/`.
4. Deploy, then add a custom domain if wanted.

## Notes
- Origin: built in Claude Chat as an artifact, then converted to this standalone version. The hosted artifact version also had account saving and AI logo design; this version does not. Logo ideas here are template-based.
- A small shim near the top of the script (`window.claude = ...`) makes downloads work in a normal browser. Replace it with plain download code if you refactor.
- Fonts load from Google Fonts. The tool needs internet for fonts only.
- Not yet tested in a real browser: logo image upload and colour extraction, and real font rendering.
