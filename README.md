# AI Automation Presentation

This is a static, image-based presentation player. Add each exported 16:9 slide as `slides/page-01.png` through `slides/page-05.png`. The first slide is already included.

## Local preview

```bash
cd ai-automation-presentation
npm run dev
```

Open the URL printed in the terminal. Use the left and right arrow keys or Space to navigate. Press `F` to enter or exit fullscreen.

## Publish to Cloudflare Pages

Replace `YOUR_GITHUB_USERNAME` with your GitHub username. The Cloudflare project name must be globally unique within your Cloudflare account.

```bash
cd ai-automation-presentation
git init
git add .
git commit -m "Create presentation player"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/ai-automation-presentation.git
git push -u origin main

npx wrangler login
npx wrangler pages project create ai-automation-presentation --production-branch main
npx wrangler pages deploy . --project-name ai-automation-presentation --branch main
```

For Git-connected automatic deployments instead, create a Pages project in the Cloudflare dashboard, connect this repository, set the build command to `exit 0`, and set the build output directory to `.`.
