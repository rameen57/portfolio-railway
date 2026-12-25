# Rameen's Portfolio (Railway-ready)

A single-file, comic-panel style portfolio website for **Rameen Babar**. It presents an animated robot/agent simulation, an overview of coursework, internships and the final year project, certificates, and project cards that link to GitHub repositories.

The whole site lives in `public/index.html` (HTML, CSS, inline JavaScript and embedded images). The only external dependency is Google Fonts (Bangers and Space Grotesk), so the site runs as a static page with no backend, database, API key or build step.

## What is included

- Hero area with an animated robot/agent simulation drawn on a canvas, plus a Pause control
- **About me** section with a LinkedIn link
- **Certificates** section
- Course and internship view selector covering:
  - Agent-based modeling
  - Big data analytics
  - Final year project
  - Machine learning
  - Computer vision
  - Computer communication networks
  - Parallel and distributed computing
  - Knowledge representation and reasoning
  - Natural language processing
  - Arfa Kareem projects
  - CodeAlpha internship (India)
  - Digital Tribe internship (UAE)
- Project cards linking to GitHub repositories
- Light and dark color scheme support through `prefers-color-scheme`

## Repository contents

```
public/index.html    complete static portfolio site (HTML + CSS + JS + embedded images)
package.json         start script using the serve static server
package-lock.json    locked dependency versions
.gitignore           ignores node_modules and .env
README.md
```

## Requirements

- Node.js 18 or newer and npm (for the bundled `serve` static server)
- Visual Studio Code (recommended)
- A modern web browser
- Internet access for Google Fonts (fallback fonts are used if offline)

## How to run in VS Code

1. Clone and open the project:

   ```bash
   git clone https://github.com/rameen57/portfolio-railway.git
   cd portfolio-railway
   code .
   ```

2. Open the integrated terminal (**Terminal > New Terminal**, or ``Ctrl + ` ``).

3. Install the dependency (`serve`). `npm install` is needed only the first time:

   ```bash
   npm install
   ```

   You can also use `npm ci` to install the exact versions from `package-lock.json`.

4. Start the local server:

   ```bash
   npm start
   ```

5. Open <http://localhost:3000> in your browser. Keep the terminal open while viewing the site; press `Ctrl + C` to stop the server.

6. To edit the site, change `public/index.html` and refresh the browser. There is no build step.

If Windows PowerShell blocks npm scripts, run `npm.cmd install` and `npm.cmd start` instead, or use Command Prompt.

## Notes

- `npm start` runs `serve public -l tcp://0.0.0.0:${PORT:-3000}`. On Windows, Node may print a `DeprecationWarning` about the `${PORT:-3000}` URL while still serving the site at <http://localhost:3000>.
- The page is a single self-contained HTML file, so no framework installation, compilation or backend is required.
- The Google Fonts stylesheet comes from `fonts.googleapis.com`; without internet access the page falls back to `Impact` and `sans-serif`.

## Deploy on Railway

This repository is ready for a Railway static deployment:

1. In Railway, create a new project and deploy from the GitHub repository `rameen57/portfolio-railway`.
2. Railway detects the Node.js project from `package.json` and runs the `npm start` script, which serves `public/` on `0.0.0.0` using Railway's `PORT` environment variable when present.
3. No build command or extra environment variables are required.
4. Generate a public domain in the Railway service settings to access the deployed portfolio.
