# Portfolio — Aristide Ngoma (Data Analyst Junior)

## Lancer en local
```
npm install
npm run dev
```

## Générer la version de production
```
npm run build
```
Le résultat sera dans le dossier `dist/`, prêt à héberger sur n'importe quelle plateforme statique.

## Déploiement recommandé : Vercel
1. Crée un compte sur https://vercel.com (connexion possible avec GitHub)
2. Pousse ce projet sur un dépôt GitHub (voir ci-dessous)
3. Sur Vercel : "Add New Project" → sélectionne le dépôt → Vercel détecte automatiquement Vite → clique "Deploy"
4. Le site est en ligne en ~1 minute, avec une URL du type `ton-projet.vercel.app`

## Pousser ce projet sur GitHub
```
git init
git add .
git commit -m "Portfolio initial"
git branch -M main
git remote add origin https://github.com/Fischer9624/portfolio.git
git push -u origin main
```
(crée d'abord un nouveau dépôt vide nommé "portfolio" sur https://github.com/new)

## Alternative : Netlify
1. https://app.netlify.com → "Add new site" → "Import an existing project"
2. Connecte ton dépôt GitHub
3. Build command : `npm run build` — Publish directory : `dist`
