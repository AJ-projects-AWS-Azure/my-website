# Integrated Technology Solutions Website

Editable source project for the responsive technology services website.

## Project structure

```text
technology-services-website-v2-source/
├── index.html
├── assets/
│   ├── hero-integrated-technology.webp
│   ├── devops-cloud-infinity.webp
│   └── ai-cloud-infrastructure.webp
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── .vscode/
│   └── extensions.json
├── .gitignore
└── README.md
```

## Open and edit in Visual Studio Code

1. Download and extract this project ZIP.
2. Open Visual Studio Code.
3. Select **File → Open Folder**.
4. Choose the extracted `technology-services-website-v2-source` folder.
5. Edit:
   - `index.html` for page content and layout.
   - `css/styles.css` for colors, sizing, responsive layout, and animations.
   - `js/main.js` for interactive behavior.
   - `assets/` for images.

## Preview the website

**Recommended:** Install the VS Code extension **Live Server** (the project recommends it).

1. Open `index.html` in VS Code.
2. Right-click inside the editor.
3. Select **Open with Live Server**.

Alternatively, use Python from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

You can also double-click `index.html`, although a local server is preferable while editing.

## Upload to a GitHub repository

Create an empty repository on GitHub. Open the VS Code terminal (**Terminal → New Terminal**) in the project folder and run:

```bash
git init
git add .
git commit -m "Add technology services website source"
git branch -M main
git remote add origin https://github.com/
git push -u origin main
```

Replace the remote URL with your actual GitHub repository URL.

## Publish with GitHub Pages

1. Push the project to GitHub.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`.
5. Save.

## Before publishing

Search `index.html` for `YOUR-LANDING-PAGE-URL` and replace it with the URL of your existing landing page. Also review the business name and contact information.

## Dependencies

No Node.js, npm packages, framework, build step, or backend is required. This is a static HTML, CSS, and JavaScript website.
