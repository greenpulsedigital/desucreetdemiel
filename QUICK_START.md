# Quick Start - De Sucre et de Miel

## Installation Locale

```bash
# 1. Cloner le repo
git clone https://github.com/ton-username/desucreetdemiel.git
cd desucreetdemiel

# 2. Installer les dépendances
npm install

# 3. Lancer en développement
npm run dev

# Le site est accessible à http://localhost:3000
```

## Structure du Projet

```
desucreetdemiel/
├── app/
│   ├── (pages principales)
│   ├── api/contact/route.ts      (Formulaire API)
│   ├── blog/page.tsx              (Page blog)
│   ├── contact/page.tsx           (Page contact)
│   ├── sitemap.ts                 (SEO)
│   └── layout.tsx                 (Métadonnées globales)
├── components/
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── ProductSection.tsx
│   ├── B2BSection.tsx
│   ├── TestimonialsSection.tsx
│   ├── StoreMap.tsx
│   ├── CTASection.tsx
│   ├── HistorySection.tsx
│   ├── Footer.tsx
│   └── LeafletMap.tsx
├── lib/
│   ├── resellers.ts               (Données points de vente)
│   └── utils.ts
├── public/
│   ├── images/                    (Images du site)
│   ├── favicon.ico
│   └── robots.txt
└── package.json
```

## Customisation

### 1. Changer les Couleurs
Fichier: `app/globals.css`
```css
:root {
  --color-ink: #1A1A1A;
  --color-cream: #F5F0E8;
  --color-gold: #B5892D;
  --color-honey: #D4A574;
  --color-warm: #8B7355;
}
```

### 2. Mettre à Jour les Données de Points de Vente
Fichier: `lib/resellers.ts`
- Modifier les coordonnées GPS
- Ajouter/supprimer des points
- Mettre à jour les horaires saisonniers

### 3. Ajouter du Contenu Blog
```bash
# Les articles sont dans app/blog/page.tsx
# Ajouter des entrées à l'array `articles`
```

### 4. Intégrer SendGrid pour l'Email
```bash
npm install @sendgrid/mail

# Dans app/api/contact/route.ts, remplacer le placeholder:
```

```typescript
import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY!);

const msg = {
  to: process.env.CONTACT_EMAIL!,
  from: process.env.SENDGRID_FROM_EMAIL!,
  subject: `Nouveau message: ${subject}`,
  html: `...`,
};

await sgMail.send(msg);
```

## Variables d'Environnement (.env.local)

```bash
SENDGRID_API_KEY=votre_clé_api
CONTACT_EMAIL=contact@desucreetdemiel.fr
SENDGRID_FROM_EMAIL=noreply@desucreetdemiel.fr
NEXT_PUBLIC_GOOGLE_ANALYTICS=votre_id
```

## Commandes Utiles

```bash
npm run dev          # Démarrer le serveur de développement
npm run build        # Build de production
npm run start        # Démarrer le serveur de prod
npm run lint         # Vérifier le code
npm audit            # Vérifier les dépendances
```

## Performance

- Images optimisées avec Next.js Image
- Lazy loading automatique
- Code splitting par page
- Animations optimisées (Framer Motion)
- Fonts auto-hostées (Google Fonts)

Lighthouse Score Cible: **90+**

## SEO

- ✅ Métadonnées dynamiques
- ✅ Sitemap XML
- ✅ Robots.txt
- ✅ Structured Data (JSON-LD)
- ✅ Open Graph tags

## Dépannage

### Build fails
```bash
rm -rf .next node_modules package-lock.json
npm install
npm run build
```

### Port 3000 déjà utilisé
```bash
npm run dev -- -p 3001
```

### Les images ne s'affichent pas
- Vérifier le chemin: `/public/images/...`
- Vérifier que les images existent
- Utiliser le composant Image de Next.js

## Support

- Vercel Docs: https://vercel.com/docs
- Next.js Docs: https://nextjs.org/docs
- Tailwind Docs: https://tailwindcss.com/docs
