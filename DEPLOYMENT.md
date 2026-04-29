# Guide de Déploiement - De Sucre et de Miel

## Architecture du Projet

- **Framework**: Next.js 15+ avec App Router
- **Styling**: Tailwind CSS + CSS personnalisé
- **Animations**: Framer Motion
- **Carte**: Leaflet + React-Leaflet
- **Base de données**: Aucune (site statique)
- **Email**: À intégrer (SendGrid ou Nodemailer)

## Déploiement sur Vercel (Recommandé)

### 1. Préparation GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/votre-username/desucreetdemiel.git
git push -u origin main
```

### 2. Configuration Vercel
1. Allez sur https://vercel.com
2. Connectez votre compte GitHub
3. Cliquez "Import Project" et sélectionnez le repo
4. Configuration automatique (détecte Next.js)
5. Déployez avec un clic

### 3. Variables d'environnement
Ajouter dans Vercel Dashboard:
```
NEXT_PUBLIC_GOOGLE_ANALYTICS=YOUR_ID (optionnel)
```

## Déploiement sur Infomaniak

### 1. Installation locale d'Infomaniak
```bash
npm run build
# Le dossier `.next` contient la build
```

### 2. Upload via FTP
```bash
# Utilisez FileZilla ou en ligne de commande:
# Uploadez tout sauf node_modules et .next (sauf le contenu compilé)
```

### 3. Configuration Node.js sur Infomaniak
- Cochez "Node.js" dans le panel
- Version: 18+
- Script de démarrage: `npm run start`

## Post-Déploiement

### 1. Configuration du Domaine
```bash
# DNS Records:
A record: 123.45.67.89 (IP fournie par Vercel/Infomaniak)
CNAME: alias.vercel.com (pour Vercel)
```

### 2. Certificat SSL
- Vercel: Automatique (Let's Encrypt gratuit)
- Infomaniak: Panel d'administration

### 3. Email Integration
Intégrez SendGrid pour les formulaires:
```bash
npm install @sendgrid/mail
```

### 4. Analytics
```bash
npm install plausible
```

Ajouter à layout.tsx:
```tsx
<script defer data-domain="desucreetdemiel.fr" src="https://plausible.io/js/script.js"></script>
```

### 5. Vérification SEO
- Google Search Console: Ajoutez sitemap.xml
- Google Analytics: Tracking ID
- Meta tags: Vérifiés dans layout.tsx
- Schema.org: Ajouter Organisation JSON-LD

## Checklist Pré-Déploiement

- [ ] Vérifier les images (path `/public/images/`)
- [ ] Mettre à jour email de contact
- [ ] Vérifier les liens internes
- [ ] Tester les formulaires
- [ ] Vérifier mobile responsiveness
- [ ] Lighthouse score > 90
- [ ] Pas de console errors

## Monitoring Post-Déploiement

```bash
# Vérifier les Core Web Vitals
# PageSpeed Insights: https://pagespeed.web.dev

# Vérifier la disponibilité
# Uptime monitoring: https://www.uptime.com

# Vérifier le SEO
# Screaming Frog SEO Spider
```

## Maintenance

### Backups Réguliers
```bash
git push origin main  # Tous les changements
```

### Updates Dépendances
```bash
npm outdated        # Vérifier les updates
npm update          # Mettre à jour
npm audit fix       # Corriger les vulnérabilités
```

### Performance
- Vérifier Lighthouse mensuellement
- Optimiser les images
- Vérifier Core Web Vitals

## Support

- Vercel Support: https://vercel.com/support
- Infomaniak Support: Numéro fourni avec l'hébergement
