# Liste des frameworks et ressources

## Frameworks web pour BD interactives

### React - Bibliothèque UI

**🌟 Version actuelle :** 18.2.0 (décembre 2024)
**📚 Documentation :** reactjs.org

**📦 Packages essentiels :**
```bash
npm install react react-dom
npm install next  # Framework React
npm install framer-motion  # Animations
npm install @pixi/react  # PixiJS React
```

**🎯 Composants pour BD :**
```jsx
// Composant Panel interactif
import { useState } from 'react';
import { motion } from 'framer-motion';

const ComicPanel = ({ image, bubbles, onClick }) => {
    const [isHovered, setIsHovered] = useState(false);

    return (
        <motion.div
            className="comic-panel"
            whileHover={{ scale: 1.05 }}
            onHoverStart={() => setIsHovered(true)}
            onHoverEnd={() => setIsHovered(false)}
            onClick={onClick}
        >
            <img src={image} alt="Panel" />
            {isHovered && bubbles.map((bubble, index) => (
                <Bubble key={index} {...bubble} />
            ))}
        </motion.div>
    );
};
```

**📚 Tutoriels :**
- **Official Tutorial** : reactjs.org/tutorial
- **React Beta Docs** : beta.reactjs.org
- **freeCodeCamp** : youtube.com/c/Freecodecamp

### PixiJS - Moteur 2D WebGL

**🌟 Version actuelle :** 7.3.2 (novembre 2024)
**📚 Documentation :** pixijs.com

**📦 Installation :**
```bash
npm install pixi.js
npm install @pixi/react  # Wrapper React
```

**🎯 Application BD :**
```javascript
// Setup PixiJS pour BD
import * as PIXI from 'pixi.js';

const ComicApp = () => {
    const app = new PIXI.Application();

    useEffect(() => {
        // Configuration
        app.renderer.backgroundColor = 0x1099bb;
        app.renderer.resize(window.innerWidth, window.innerHeight);

        // Chargement assets
        PIXI.Loader.shared
            .add('panel1', 'images/panel1.jpg')
            .add('panel2', 'images/panel2.jpg')
            .load(setup);

        function setup() {
            const panel1 = new PIXI.Sprite(PIXI.Loader.shared.resources.panel1.texture);
            panel1.interactive = true;
            panel1.on('pointerdown', onPanelClick);
            app.stage.addChild(panel1);
        }
    }, []);

    return <div ref={app.view} />;
};
```

**📚 Ressources :**
- **Examples** : pixijs.com/examples
- **Community** : github.com/pixijs/pixi.js
- **Tutorials** : pixijs.io/guides

### Three.js - 3D Web

**🌟 Version actuelle :** r160 (novembre 2024)
**📚 Documentation :** threejs.org

**📦 Installation :**
```bash
npm install three
npm install @react-three/fiber  # React wrapper
npm install @react-three/drei    # Helpers
```

**🎯 BD 3D :**
```jsx
import { Canvas } from '@react-three/fiber';
import { OrbitControls, Text } from '@react-three/drei';

const VRComic = () => {
    return (
        <Canvas camera={{ position: [0, 0, 5] }}>
            <ambientLight />
            <pointLight position={[10, 10, 10]} />

            {/* Cases en 3D */}
            <ComicPanel3D position={[-2, 0, 0]} image="panel1.jpg" />
            <ComicPanel3D position={[0, 0, 0]} image="panel2.jpg" />
            <ComicPanel3D position={[2, 0, 0]} image="panel3.jpg" />

            <OrbitControls />
        </Canvas>
    );
};
```

**📚 Ressources :**
- **Three.js Journey** : threejs-journey.com
- **React Three Fiber** : docs.pmnd.rs/react-three-fiber
- **Examples** : threejs.org/examples

### Framer Motion - Animations React

**🌟 Version actuelle :** 10.16.4 (novembre 2024)
**📚 Documentation :** framer.com/motion

**📦 Installation :**
```bash
npm install framer-motion
```

**🎯 Animations BD :**
```jsx
// Transitions narratives
import { motion, AnimatePresence } from 'framer-motion';

const PanelTransition = ({ children, direction }) => {
    const variants = {
        enter: { x: direction > 0 ? 1000 : -1000, opacity: 0 },
        center: { zIndex: 1, x: 0, opacity: 1 },
        exit: { zIndex: 0, x: direction < 0 ? 1000 : -1000, opacity: 0 }
    };

    return (
        <AnimatePresence custom={direction}>
            <motion.div
                variants={variants}
                initial="enter"
                animate="center"
                exit="exit"
                transition={{ type: 'spring', stiffness: 300, damping: 30 }}
            >
                {children}
            </motion.div>
        </AnimatePresence>
    );
};
```

**📚 Ressources :**
- **Motion Examples** : framer.com/motion/examples
- **Advanced Animation** : youtube.com/c/Framer
- **Community** : github.com/framer/motion

## Frameworks narratifs

### Twine - Narration interactive

**🌟 Version actuelle :** 2.8.1 (mars 2024)
**📚 Site :** twinery.org

**📦 Installation :**
```bash
# Web (recommandé)
# Visitez twinery.org et utilisez l'éditeur web

# Desktop
# Téléchargez depuis github.com/klembot/twinejs
```

**🎯 Structure Twine :**
```
:: Start
Vous commencez votre aventure...

[[Aller à gauche|LeftPath]]
[[Aller à droite|RightPath]]

:: LeftPath
<<set $choice to "left">>
Vous trouvez un objet mystérieux...
<<if $choice is "left">>
    [[Continuer|ContinueLeft]]
<</if>>

:: ContinueLeft
Suite de l'histoire...
```

**📚 Ressources :**
- **Wiki** : twine2.neocities.org
- **Tutorials** : youtube.com/results?search_query=twine+tutorial
- **Community** : forums.twine.org

### Ren'Py - Roman visuel

**🌟 Version actuelle :** 8.2.0 (novembre 2024)
**📚 Site :** renpy.org

**📦 Installation :**
```bash
# Windows
# Téléchargez l'installer depuis renpy.org

# macOS/Linux
pip install renpy
```

**🎯 Script Ren'Py :**
```python
# game/script.rpy
define hero = Character("Alex", color="#ff6b6b")

label start:
    scene forest background
    show alex normal at left

    hero "Ceci est le début de l'histoire..."

    menu:
        "Explorer la forêt":
            jump explore_forest
        "Chercher un abri":
            jump find_shelter

label explore_forest:
    scene forest deep
    show treasure at center

    hero "Un trésor !"

    return
```

**📚 Ressources :**
- **Documentation** : renpy.org/doc
- **Cookbook** : renpy.org/wiki/renpy
- **Community** : lemmasoft.renai.us

## Plateformes de diffusion

### Webtoon Canvas

**🌟 Spécifications :**
- **Format** : Vertical, 800x1280px minimum
- **Fréquence** : 1-3 épisodes/semaine
- **Genres** : Romance, Fantasy, Action, Drama
- **Audience** : 85M+ utilisateurs

**📊 Optimisation :**
- **Cases** : Hauteur variable, largeur fixe
- **Scroll** : Lecture continue, naturelle
- **Mobile-first** : Interface tactile optimisée
- **SEO** : Mots-clés dans titre et description

**🎯 Upload process :**
1. **Images** : JPG/PNG, RGB, 72-150 DPI
2. **Métadonnées** : Titre, description, tags, thumbnail
3. **Schedule** : Calendrier publication
4. **Analytics** : Suivi performance

### Tapas - Plateforme américaine

**🌟 Caractéristiques :**
- **Formats** : Horizontal et vertical
- **Modèle** : Free + Premium
- **Community** : Focus créateurs indépendants
- **Licensing** : Adaptation TV/film

**📊 Creator tools :**
- **Studio** : Interface publication
- **Analytics** : Données détaillées
- **Revenue share** : Partage revenus
- **Support** : Équipe dédiée créateurs

**🎯 Stratégie :**
- **Mix formats** : Horizontal pour desktop, vertical pour mobile
- **Regular updates** : Cohérence publication
- **Engagement** : Interaction communauté
- **Cross-promotion** : Collaboration autres créateurs

### GlobalComix - Plateforme globale

**🌟 Fonctionnalités :**
- **Multi-langue** : Interface 12 langues
- **Traduction** : Automatique et professionnelle
- **Responsive** : Tous écrans automatiquement
- **API** : Intégration autres plateformes

**📊 Avantages :**
- **Portée mondiale** : Distribution internationale
- **Discovery** : Algorithmes personnalisés
- **Community** : Fonctionnalités sociales
- **Monétisation** : Abonnements, licensing

## Ressources d'apprentissage

### Cours en ligne

**🎓 Plateformes gratuites :**
- **freeCodeCamp** : Cours React, JavaScript complets
- **MDN Web Docs** : Documentation référence web
- **CSS-Tricks** : Tutoriels CSS avancés
- **Web.dev** : Performance et bonnes pratiques

**💰 Plateformes payantes :**
- **Frontend Masters** : Cours experts React/JS
- **egghead.io** : Cours courts spécialisés
- **Pluralsight** : Parcours complet développement
- **Udemy** : Cours BD numériques

### YouTube channels

**📺 Chaînes BD/Art :**
- **Proko** : Anatomie, dessin digital (1.7M abonnés)
- **Ctrl+Paint** : Peinture numérique gratuite (100K abonnés)
- **SuperRaeDizzle** : BD digitales, webcomics (200K abonnés)
- **Krita Official** : Tutoriels Krita (50K abonnés)

**📺 Chaînes développement :**
- **Traversy Media** : React, Next.js (2M abonnés)
- **freeCodeCamp** : Tutoriels complets (7M abonnés)
- **Fireship** : Concepts avancés (2.5M abonnés)
- **The Net Ninja** : Frameworks modernes (1M abonnés)

### Documentations officielles

**📚 Essentielles :**
- **React** : reactjs.org/docs
- **Next.js** : nextjs.org/docs
- **PixiJS** : pixijs.com/guides
- **Three.js** : threejs.org/docs
- **MDN** : developer.mozilla.org

**🔧 Tools spécifiques :**
- **Framer Motion** : framer.com/motion/introduction
- **Vercel** : vercel.com/docs
- **Netlify** : docs.netlify.com
- **Firebase** : firebase.google.com/docs

### Communautés

**🌐 Forums :**
- **Reddit** : r/reactjs, r/webdev, r/ComicBookCollabs
- **Stack Overflow** : Questions techniques
- **Dev.to** : Articles développement
- **Hacker News** : Discussions tech

**💬 Discord/Slack :**
- **React** : reactiflux.com (Discord officiel)
- **Next.js** : nextjs.org/chat (Discord)
- **Webtoon** : creators.webtoon.com (Forum)
- **Indie Comics** : Discord créateurs indépendants

## Outils de développement

### IDE et éditeurs

**🌟 Recommandés :**
- **VS Code** : Éditeur gratuit, extensions BD
- **WebStorm** : IDE complet (payant)
- **Sublime Text** : Léger, rapide
- **Atom** : Personnalisable (discontinué)

**📦 Extensions VS Code pour BD :**
```json
// extensions.json
{
    "recommendations": [
        "ms-vscode.vscode-typescript-next",
        "bradlc.vscode-tailwindcss",
        "esbenp.prettier-vscode",
        "ms-vscode.vscode-json",
        "formulahendry.auto-rename-tag",
        "christian-kohler.path-intellisense",
        "ms-vscode.vscode-css-peek",
        "zignd.html-css-class-completion"
    ]
}
```

### Version control

**🌟 Git workflows :**
```bash
# Setup repository
git init
git add .
git commit -m "Initial commit"

# Branches pour features
git checkout -b feature/comic-reader
git add src/components/ComicReader.jsx
git commit -m "Add interactive comic reader"
git push origin feature/comic-reader

# Merge to main
git checkout main
git merge feature/comic-reader
```

**📊 GitHub pour BD :**
- **Issues** : Suivi bugs et features
- **Projects** : Kanban production
- **Releases** : Versions de BD
- **Pages** : Hébergement gratuit

### Testing et debugging

**🔧 Outils debugging :**
- **React DevTools** : Extension navigateur
- **Redux DevTools** : État application
- **Chrome DevTools** : Console, network, performance
- **Lighthouse** : Audit performance

**📊 Tests unitaires :**
```bash
npm install --save-dev jest @testing-library/react
```

```jsx
// src/components/__tests__/ComicPanel.test.jsx
import { render, screen } from '@testing-library/react';
import ComicPanel from '../ComicPanel';

test('renders comic panel with image', () => {
    render(<ComicPanel image="test.jpg" />);
    const image = screen.getByRole('img');
    expect(image).toHaveAttribute('src', 'test.jpg');
});
```

## Ressources par domaine

### Design et UX

**🎨 Outils design :**
- **Figma** : Design interfaces (gratuit)
- **Adobe XD** : Prototypes interactifs
- **Sketch** : Design macOS (payant)
- **InVision** : Prototypes et collaboration

**📚 Principes UX :**
- **Mobile-first** : Design pour mobile d'abord
- **Accessibility** : WCAG 2.1 guidelines
- **Performance** : Core Web Vitals
- **Usability** : Tests utilisateurs

### Performance et optimisation

**🚀 Optimisations :**
- **Image optimization** : WebP, AVIF formats
- **Code splitting** : Dynamic imports
- **Caching** : Service workers
- **CDN** : Distribution globale

**📊 Métriques :**
- **LCP** : Largest Contentful Paint < 2.5s
- **FID** : First Input Delay < 100ms
- **CLS** : Cumulative Layout Shift < 0.1
- **TTI** : Time to Interactive < 3.8s

### Sécurité et déploiement

**🔒 Sécurité :**
- **HTTPS** : SSL obligatoire
- **CSP** : Content Security Policy
- **XSS protection** : Input sanitization
- **CORS** : Cross-Origin Resource Sharing

**📦 Déploiement :**
```yaml
# GitHub Actions workflow
name: Deploy to Vercel
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

## Roadmap d'apprentissage

**📈 Parcours recommandé :**

### Débutant (1-3 mois)
1. **HTML/CSS** : Bases du web
2. **JavaScript** : Logique programmation
3. **React basics** : Composants, state
4. **Krita/Clip Studio** : Dessin numérique

### Intermédiaire (3-6 mois)
1. **React advanced** : Hooks, context
2. **Next.js** : Framework full-stack
3. **Framer Motion** : Animations
4. **Webtoon format** : Publication

### Avancé (6-12 mois)
1. **PixiJS/Three.js** : Graphismes avancés
2. **Twine/Ren'Py** : Narration interactive
3. **Performance** : Optimisation
4. **Monétisation** : Business models

**💡 Conseils :**
- **Practice daily** : 1-2h de code/dessin quotidien
- **Build projects** : Portfolio personnel
- **Join community** : Discord, Reddit, meetups
- **Stay updated** : Newsletter tech, conférences

---

*Cette liste est mise à jour avec les dernières versions et ressources. Consultez les sites officiels pour les informations les plus récentes.*
