# 🎨 ZERO_EDIT

**Éditeur d'images web rétro avec générateur IA intégré**

Un éditeur d'images moderne, minimaliste et performant directement dans votre navigateur. Combinez édition classique (crop, redimensionnement, texte) avec la génération d'images par IA.

![ZeroEdit Screenshot](zeroedit.png)
![ZeroEdit Screenshot 2](zeroedit2.png)

## ✨ Caractéristiques

### Édition d'Images
- 🖼️ **Chargement d'images** — Supporte PNG, JPEG, WebP, GIF (avec animation)
- ✂️ **Recadrage** — Sélection précise avec poignées de redimensionnement
- 📐 **Redimensionnement** — Avec verrouillage du ratio d'aspect
- 📝 **Texte** — Ajout de texte avec contrôle de police, taille, couleur, alignement et style
- ↩️ **Undo/Redo** — Historique complet des modifications
- 💾 **Export** — PNG, JPEG, WebP avec contrôle de qualité

### Génération IA
- 🤖 **Génération d'images** — Via Pollinations.ai
- 📋 **Prompts avancés** — Support des anti-prompts (negative prompts)
- 🎛️ **Contrôles** — Modèles (FLUX, Turbo, Stable Diffusion), seed, résolution
- 🏷️ **Sans watermark** — Option pour les images cleans

### Interface
- 🌙 **Thème sombre** — Design moderne et rétro VS Code
- 📱 **Responsive** — Mobile-friendly avec sidebar adaptative
- ⌨️ **Raccourcis clavier** — V, C, R, T, G, Ctrl+O, Ctrl+S, Ctrl+Z, Ctrl+Y
- 📊 **Barre d'état** — Informations en temps réel (dimensions, zoom, curseur)

## 🚀 Utilisation

### En ligne
**https://richerrail.github.io/Zero_Edit/** ou ouvrir `ZeroEdit.html` dans un navigateur moderne.

### Localement
```bash
git clone https://github.com/Richerrail/Zero_Edit.git
cd Zero_Edit
# Ouvrir ZeroEdit.html dans votre navigateur
open ZeroEdit.html  # macOS
xdg-open ZeroEdit.html  # Linux
start ZeroEdit.html  # Windows
```

## 📖 Guide Rapide

### 1️⃣ Charger une image
- Clic sur **📁 Ouvrir** ou glisser-déposer une image
- Supporte : PNG, JPEG, WebP, GIF

### 2️⃣ Éditer
| Outil | Raccourci | Action |
|-------|-----------|--------|
| Sélection | `V` | Sélectionner une zone (drag & drop) |
| Recadrer | `C` | Recadrer selon la sélection |
| Redimensionner | `R` | Modifier les dimensions |
| Texte | `T` | Ajouter du texte personnalisé |

### 3️⃣ Générer avec IA
- Clic sur **🎨 Générer**
- Entrez un prompt (ex: "coucher de soleil sur une plage, style cinématique")
- Configurez : modèle, résolution, seed
- Générez et modifiez ensuite

### 4️⃣ Exporter
- Clic sur **💾 Exporter**
- Choisissez le format et la qualité
- L'image est téléchargée

## ⌨️ Raccourcis

```
V          → Outil Sélection
C          → Outil Recadrer
R          → Outil Redimensionner
T          → Outil Texte
G          → Générer une image
Ctrl+O     → Ouvrir une image
Ctrl+S     → Exporter
Ctrl+Z     → Annuler
Ctrl+Y     → Rétablir
Ctrl+L     → Toggle sidebar
Mouse Wheel → Zoom in/out
```

## 🤖 Génération IA

### Pollinations.ai (Gratuit ✓)
- ✓ **Aucune clé API requise**
- Limité à ~1 requête/15 secondes
- Watermark possible (optionnel)
- Modèles : FLUX, Turbo, Stable Diffusion

### Prompts Efficaces
**✓ Bon:**
- `"A serene mountain landscape at dawn, 8K quality, cinematic lighting"`
- `"Portrait of a character, anime style, detailed eyes, soft lighting"`

**✗ Faible:**
- `"pretty"`
- `"good image"`

## 💡 Conseils

- **Dimensions**: Les images jusqu'à 2048×2048 sont supportées
- **Qualité d'export**: 90% JPEG = bon compromis fichier/qualité
- **Seed**: Utilisez le même seed pour reproduire une génération
- **GIF**: Les GIF animés sont supportés en édition et export
- **Copier/Coller**: Utilisez votre presse-papiers pour charger des images

## 🛠️ Stack Technique

- **Frontend**: HTML5, CSS3, JavaScript Vanilla (zéro dépendance)
- **Canvas API**: Manipulation d'images pixel-perfect
- **Fetch API**: Communication avec Pollinations.ai
- **IndexedDB**: Stockage des préférences locales
- **GifUct.js**: Décodage GIF animé

## 📋 Compatibilité

| Navigateur | Support |
|-----------|---------|
| Chrome 90+ | ✅ Complet |
| Firefox 88+ | ✅ Complet |
| Safari 14+ | ✅ Complet |
| Edge 90+ | ✅ Complet |

## ⚙️ Configuration

Les préférences sont sauvegardées localement :
- `zeroedit_ai_provider` — Fournisseur IA
- `zeroedit_ai_apikey` — Clé API (optionnelle)
- `zeroedit_mcp_url` — URL MCP custom

## 🐛 Dépannage

**Q: L'image ne se charge pas**
- Vérifiez le format (PNG, JPEG, WebP, GIF)
- Essayez un fichier plus petit
- Videz le cache du navigateur

**Q: La génération IA est lente**
- Pollinations.ai peut être surchargé
- Attendez quelques secondes entre les générations
- Essayez une résolution plus petite (512×512)

**Q: L'export est flou**
- Augmentez la résolution dans "Redimensionner"
- Utilisez PNG pour la meilleure qualité
- Vérifiez le zoom (100% = 1:1)

## 📝 Licence

MIT License — Libre d'utilisation commerciale et personnelle

## 🌐 Ressources

- [Pollinations.ai API](https://pollinations.ai/)
- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [GifUct.js](https://www.npmjs.com/package/gifuct-js)

## 💬 Communauté

Des suggestions? Des bugs? Créez une [issue GitHub](https://github.com/Richerrail/Zero_Edit/issues)

---

**Fait avec ❤️ — 2026**


## Soutenez le projet

<p align="center">
  <a href="https://www.buymeacoffee.com/richerrailk" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee">
  </a>
</p>
