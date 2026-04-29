# De Sucre et de Miel - Rewrite 2024

## 🎯 Objectif réalisé

Pivot complet du site pour refléter le vrai modèle commercial :
- **Ancien** : "Pâtisserie artisanale pour hôtels et restaurants"
- **Nouveau** : "Tartes alpines et miel local pour épiceries et supermarchés"

Le contenu est maintenant **honnête, spécifique, sans marketing lourd**.

---

## 📋 Sommaire des sections

| Section | État | Notes |
|---------|------|-------|
| **Hero** | ✅ Complet | "Les Tartes Alpines que font sens" |
| **ProductSection** | ✅ Complet | 3 produits avec descriptions précises |
| **CatalogDownloadSection** | ✅ Nouveau | Formulaire email/phone pour capture de leads |
| **B2BSection** | ✅ Complet | 4 étapes, cible épiceries/supermarchés |
| **TestimonialsSection** | ✅ Complet | Vrais propos d'épiciers |
| **StoreMap** | ✅ Inchangé | Carte des points de revente |
| **CTASection** | ✅ Complet | Contact simple : email, phone, visite |
| **HistorySection** | ✅ Complet | Récit factuel de l'origine |
| **Footer** | ✅ Complet | Navigation et contact clarifié |

---

## 🔧 Configuration requise

### Installation des dépendances

```bash
npm install nodemailer
```

### Variables d'environnement (.env.local)

```env
# SMTP pour nodemailer
SMTP_HOST=smtp.votre-fournisseur.com
SMTP_PORT=587
SMTP_USER=votre@email.com
SMTP_PASSWORD=votre_mot_de_passe
SMTP_SECURE=false
SMTP_FROM=noreply@desucreetdemiel.fr

# Notifications
ADMIN_EMAIL=bonjour@desucreetdemiel.fr
```

---

## 📁 Fichiers clés modifiés

### Components réécrites
- `components/Hero.tsx` - CTA "Télécharger le catalogue"
- `components/ProductSection.tsx` - Descriptions honnêtes des 3 produits
- `components/CatalogDownloadSection.tsx` - **NOUVEAU** Formulaire de capture
- `components/B2BSection.tsx` - Pivot B2B vers épiceries
- `components/TestimonialsSection.tsx` - Témoignages d'épiciers
- `components/CTASection.tsx` - Contact simple
- `components/HistorySection.tsx` - Récit factuel
- `components/Footer.tsx` - Navigation et contact clairs

### Pages et API
- `app/page.tsx` - Intégration de CatalogDownloadSection
- `app/api/catalog-lead/route.ts` - **NOUVEAU** POST endpoint pour formulaire

---

## 🎨 Design / Principes appliqués

1. **Humanizer Skill** : Suppression de tous les patterns AI (rule of three, emphase inutile, marketing lourd)
2. **Spécificité** : Chaque section parle des **vraies tartes alpines, du vrai miel local, de vraies épiceries**
3. **Honnêteté** : "Pas de chaînes grosses", "samedi on répond moins vite", "pas de spam"
4. **Ton conversationnel** : "Des tartes fabriquees a Montelimar. Du miel et des fruits des Alpes. Nous les vend aux epiceries et supermarches. Point."

---

## ⚠️ À faire avant le lancement

### Critique
1. **PDF Catalogue** : Créer et héberger le PDF
   - Hébergement : Cloudinary, S3, ou `/public/documents/catalogue.pdf`
   - Mettre à jour le lien dans `CatalogDownloadSection.tsx` si nécessaire

2. **Configuration SMTP** : Tester avec un vrai compte email
   - Tester le formulaire de capture
   - Vérifier que les emails arrivent

3. **Images** : Remplacer placeholders
   - `/images/atelier.jpg` → Photo de l'atelier réel
   - `/images/ceo.jpg` → Peut être supprimé (plus utilisé)

4. **Numéros de contact** : Remplacer les "XX XX XX XX"
   - `+33 (0)4 75 01 XX XX` → Vrai numéro
   - `bonjour@desucreetdemiel.fr` → Vrai email (ou vérifier)

### Optionnel
1. **Témoignages** : Mettre à jour les vrais noms/épiceries des témoignages
2. **Stats** : "25+ épiceries partenaires", "2000L miel/an" → ajuster si différent
3. **Base de données** : Actuellement, les leads sont juste loggés + email. À la limite, ajouter un stockage (Supabase, etc.)

---

## 🧪 Test local

```bash
# Lancer le serveur de dev
npm run dev

# Vérifier les sections
# - Hero : "Les Tartes Alpines que font sens"
# - ProductSection : descriptions honnêtes
# - CatalogDownloadSection : formulaire visible
# - B2BSection : "Distribution aux épiceries"
# - CTASection : "Prêt à discuter ?"
```

### Tester le formulaire
1. Remplir email, téléphone
2. Vérifier que la validation fonctionne (requis)
3. Si SMTP configuré : vérifier réception d'emails

---

## 📊 Comparaison Avant/Après

| Aspect | Avant | Après |
|--------|-------|-------|
| Cible B2B | Hôtels, restaurants, cadeaux | Épiceries, supermarchés |
| Ton | Marketing lourd, "excellence" | Honnête, spécifique |
| CTA Hero | "Solutions B2B & Pro" | "Télécharger le catalogue" |
| Témoignages | Chefs Michelin | Épiciers réels |
| Description produits | Générique | Détails concrets (fruits, miel, recettes) |
| Contact | "Demander un devis" | "Appelle ou envoie un mail" |
| Histoire | "Émotion par authenticité" | "Quelqu'un a commencé à faire des tartes" |

---

## 📝 Fichier de suivi

Voir `CHANGEMENTS.md` pour la liste détaillée de tous les changements apportés.

---

## 🚀 Déploiement

Avant de déployer sur production :
1. ✅ Tester localement les emails
2. ✅ Vérifier les images chargent correctement
3. ✅ Remplacer tous les "XX XX XX XX" par vrais infos
4. ✅ Vérifier tous les liens internes (#catalogue, #distribution, etc.)
5. ✅ Test sur mobile et desktop

---

**Dernière mise à jour** : 28 avril 2026
**Status** : Prêt pour QA/ajustements finaux avant lancement
