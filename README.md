# Ignite HackSprint 2K26

Static site for Ignite HackSprint 2K26. The site has no build step or server-side dependencies.

## Deploy to Cloudflare Pages

### Direct Upload

1. In the Cloudflare dashboard, open **Workers & Pages** and create a Pages application using **Direct Upload**.
2. Upload the contents of this folder. Keep `index.html` and `ignite_hacksprint_2k26_logo_transparent.png` together at the deployment root.

### Connect a Git repository

Create a Pages project connected to this repository and use these build settings:

- **Framework preset:** None
- **Build command:** leave empty
- **Build output directory:** `.`

Deployments serve `index.html` from the project root. No dependency installation or build command is required.
