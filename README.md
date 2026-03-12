# 🤖 Mr Cyborg PDF — Studio PDF Ultime

Site PDF complet alimenté par l'IA, déployable sur Vercel en 1 minute.

## ✨ Fonctionnalités

### 📝 Édition PDF
- **Ajouter du texte** — Position, taille, couleur personnalisables
- **Filigrane** — Texte diagonal avec opacité réglable
- **Rotation** — 90°, 180°, 270° par page ou globale
- **Numéros de page** — Formats multiples, positions multiples
- **Signature électronique** — Canvas de dessin + apposition sur le PDF
- **Rédaction** — Masquage de données sensibles

### 🌐 Traduction IA (Claude API)
- **15+ langues** : Allemand 🇩🇪, Anglais 🇬🇧, Espagnol 🇪🇸, Italien 🇮🇹, Portugais 🇧🇷, Néerlandais 🇳🇱, Russe 🇷🇺, Arabe 🇸🇦, Chinois 🇨🇳, Japonais 🇯🇵, Coréen 🇰🇷, Polonais 🇵🇱, Turc 🇹🇷, Hindi 🇮🇳, Suédois 🇸🇪
- **Résumé AI** — Analyse intelligente du contenu PDF

### 📁 Organisation
- **Fusionner** — Combinez plusieurs PDFs
- **Diviser** — Par page ou par plage
- **Compresser** — Réduction de taille

### 🔐 Sécurité
- **Chiffrement** — Protection par mot de passe
- **Signature** — Certificat électronique

## 🚀 Déploiement sur Vercel

### Option 1 — Vercel CLI (recommandé)
```bash
npm install -g vercel
cd mr-cyborg-pdf
vercel --prod
```

### Option 2 — GitHub + Vercel
1. Créez un repo GitHub et poussez les fichiers
2. Allez sur [vercel.com](https://vercel.com)
3. "Import Project" → sélectionnez votre repo
4. Framework preset: **Other** (Static Site)
5. Cliquez "Deploy"

### Option 3 — Drag & Drop
1. Allez sur [vercel.com/new](https://vercel.com/new)
2. Glissez le dossier `mr-cyborg-pdf` dans la zone de dépôt

## ⚙️ Configuration API Claude (pour traduction & résumé IA)

L'API Claude est appelée directement depuis le navigateur. Pour la production:

1. Créez un compte sur [console.anthropic.com](https://console.anthropic.com)
2. Générez une clé API
3. **Option sécurisée** : Créez une API Route Vercel pour proxy les appels:

```javascript
// api/translate.js
export default async function handler(req, res) {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify(req.body)
  });
  const data = await response.json();
  res.json(data);
}
```

4. Dans `vercel.json`, ajoutez dans les env variables: `ANTHROPIC_API_KEY`

## 🏗️ Architecture

```
mr-cyborg-pdf/
├── index.html      # Application complète (Single Page App)
├── vercel.json     # Configuration Vercel
└── README.md       # Ce fichier
```

**Stack technique:**
- **Frontend** : HTML5 + CSS3 + JavaScript vanille
- **PDF.js** (Mozilla) — Rendu et lecture de PDFs
- **pdf-lib** — Édition et création de PDFs
- **Claude API** — Traduction et résumé par IA
- **Vercel** — Hébergement CDN global

## 🎨 Design

Esthétique **Cyberpunk / Tech Sombre** :
- Police Orbitron (titres) + Space Mono (code) + Rajdhani (corps)
- Palette : Cyan #00f5ff, Magenta #ff00aa sur fond sombre #050810
- Animations CSS : grille, orbes lumineux, bordures animées
- Entièrement responsive

## 📝 License

MIT — Utilisez, modifiez, déployez librement.
