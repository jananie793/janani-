# Janani — Graphic Design Portfolio

## Preview locally
Open `index.html` in a browser. Keep the `images` folder beside it; do not move or rename individual image files unless you also update their paths in the `CATS` array in the script.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `graphic-design-portfolio`).
2. Upload `index.html` and the complete `images` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish and open the URL shown on the Pages screen.

## Publish with Vercel
1. Push this project to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the Framework Preset as **Other**.
4. Leave Build Command and Output Directory empty/default (static site).
5. Click **Deploy**. Vercel serves `index.html` from the project root.

## Before publishing
- Verify the About Me text and the name “Janani”.
- Verify the email, WhatsApp number, Instagram handle and LinkedIn URL in the `CONTACT` object in `index.html`. These were preserved from the submitted HTML and have not been independently verified.
- The WhatsApp link now adds India’s `91` country code when the saved number is exactly 10 digits. If this portfolio uses a number from another country, update the WhatsApp link logic and number accordingly.
- Test every image and contact link on desktop and mobile.
