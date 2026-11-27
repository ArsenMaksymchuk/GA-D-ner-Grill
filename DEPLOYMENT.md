# Deployment

## Vercel (drag & drop)
1. Go to vercel.com → Add New → Project.
2. Drag this folder in (or push it to a GitHub repo and import it).
3. Framework preset: **Other**. No build command, output directory: `.`
4. Deploy. The site is served from `index.html`.

## Vercel CLI
```bash
npm i -g vercel
cd ga-site
vercel --prod
```

## Netlify (alternative)
Drag the folder onto app.netlify.com/drop.

## Custom domain
In Vercel → Project → Settings → Domains, add e.g. `ga-donergrill.fr` and follow the DNS instructions.
