# Chapitre 6 : Créer une planche numérique complète

## Composition, cases, bulles et lettrage

La création d'une planche de BD numérique combine tous les principes artistiques vus précédemment avec les outils techniques du digital. C'est l'art de transformer une idée narrative en image lisible et impactante.

### Principes de composition numérique

**🎯 Règles de composition adaptées au numérique :**

#### Lecture et flux visuel
```
┌─────────┐ ┌─────────┐
│ Case 1  │→│ Case 2  │ Lecture Z
│ Entrée  │ │ Dével.  │ Occid.
└─────────┘ └─────────┘
┌─────────┐ ┌─────────┐
│ Case 3  │→│ Case 4  │
│ Pivot   │ │ Sortie  │
└─────────┘ └─────────┘
```

**📊 Formats et proportions :**

| Format | Dimensions | Usage | Résolution |
|--------|------------|-------|------------|
| **A4 classique** | 21x29.7cm | Album papier | 300 DPI |
| **Webtoon** | 800x1280px | Lecture mobile | 72 DPI |
| **Webcomic** | 1200x800px | Navigation web | 96 DPI |
| **Comic US** | 6.6x10.2" | Format comic | 300 DPI |
| **Manga** | 12.8x18.2cm | Tankobon | 400 DPI |

**💡 Conseil** : Travaillez toujours en haute résolution (300-400 DPI) et redimensionnez à l'export selon la destination.

#### Grille et guides
**🎨 Systèmes de grille :**
- **Grille 2x3** : 6 cases régulières, rythme classique
- **Grille 3x3** : 9 cases, flexibilité maximale
- **Grille libre** : Composition organique, cases variées
- **Grille manga** : 4-6 rangées, lecture verticale

**📊 Assistants de perspective numérique :**
- **1 point** : Routes, couloirs, profondeur simple
- **2 points** : Bâtiments, intérieurs, vue d'angle
- **3 points** : Immeubles, vue aérienne, dramaturgie
- **Fish-eye** : Effet grand angle, distorsion expressive

**⚠️ Attention** : Utilisez les guides de perspective avec modération. Ils aident la construction mais peuvent rigidifier le trait.

### Techniques de cases numériques

**🎯 Types de cases et leur création :**

#### Cases régulières
1. **Sélection rectangulaire** : Outil Rectangle (M)
2. **Contour** : Trait de 1-2 pixels, couleur contrastée
3. **Fond** : Blanc ou transparent selon le style
4. **Bordures** : Arrondis optionnels pour la douceur

#### Cases organiques
1. **Sélection libre** : Lasso polygonal ou magnétique
2. **Déformation** : Warp ou Liquify pour ajustements
3. **Masques** : Calques de fusion pour effets
4. **Contours personnalisés** : Pinceaux décoratifs

**💡 Bonnes pratiques** : Maintenez une épaisseur de trait cohérente (0.5-1pt) pour la lisibilité.

#### Cases spéciales
- **Cases sans bordure** : Effet de liberté, modernité
- **Cases arrondies** : Souvenirs, flashbacks, douceur
- **Cases obliques** : Dynamisme, tension, action
- **Cases superposées** : Montage, simultanéité

**📊 Exemple de composition complexe :**

```
┌─────────────┬─────────────┐
│   Case      │    Case     │
│ panoramique │   ronde     │
├─────────────┼─────────────┤
│    Case     │   Cases     │
│ verticale   │ 2x2 super- │
│             │ posées      │
└─────────────┴─────────────┘
```

### Système de bulles et lettrage

**🎯 Création de bulles numériques :**

#### Bulles de dialogue
1. **Forme de base** : Outil Ellipse avec 2-3 pixels de contour
2. **Queue** : Triangle orienté vers le locuteur
3. **Remplissage** : Blanc ou teinte claire
4. **Contour** : Noir ou couleur d'accent

#### Bulles spécialisées
- **Pensées** : Forme nuageuse (nuage de points)
- **Cris** : Forme pointue avec contours irréguliers
- **Chuchotements** : Pointillés fins
- **Narration** : Rectangle avec fond teinté

**📊 Police de caractères recommandées :**

| Usage | Police | Taille | Style |
|-------|--------|--------|-------|
| **Dialogue** | Comic Sans, Blambot | 10-12pt | Normal |
| **Emphase** | Bold, Gras | +2pt | Gras |
| **Chuchotement** | Italique | -1pt | Italique |
| **Cris** | Uppercase | 14-16pt | Gras |
| **Narration** | Serif classique | 9-11pt | Normal |

**💡 Conseil** : Testez la lisibilité à 100% et 50% de zoom. Les bulles doivent rester claires même à petite taille.

#### Lettrage professionnel
1. **Kerning** : Espacement entre lettres (-10 à +5)
2. **Leading** : Interligne (120-140% de la taille)
3. **Tracking** : Espacement global des mots
4. **Ligatures** : Connexions automatiques (fi, fl)
5. **Césures** : Coupure des mots longs

**⚠️ Attention** : Évitez les polices trop fantaisistes. La lisibilité prime sur l'esthétique.

### Placement et hiérarchie des bulles

**🎨 Règles de placement :**
1. **Ordre de lecture** : Haut-gauche vers bas-droite
2. **Proximité** : Bulle proche du locuteur
3. **Hiérarchie** : Bulles principales plus grandes
4. **Équilibre** : Répartition harmonieuse sur la page
5. **Circulation** : Éviter les chevauchements de queues

**📊 Hiérarchie typographique :**
```
Titre de chapitre : 24-36pt BOLD
Nom du personnage : 14-16pt Gras
Dialogue principal : 11-12pt Normal
Dialogue secondaire : 9-10pt Normal
Narration : 8-9pt Italique
```

## Gestion de la couleur et des trames

### Palette et harmonie chromatique

**🌈 Théorie de la couleur numérique :**

#### Modes colorimétriques
- **RVB** : Rouge-Vert-Bleu (écrans, web) - 0-255
- **CMJN** : Cyan-Magenta-Jaune-Noir (impression) - 0-100%
- **LAB** : Luminance + Chrominance (universel) - L:0-100, A/B:-128/+127

**📊 Cercles chromatiques fonctionnels :**

```
Monochromatique : Une teinte + variations
Analogue : 3 teintes adjacentes
Complémentaire : 2 teintes opposées
Triadique : 3 teintes équidistantes
Tétradique : 4 teintes en rectangle
```

**💡 Bonnes pratiques** : Limitez votre palette à 5-7 couleurs principales + 2-3 couleurs d'accent.

#### Création de palettes cohérentes
1. **Couleur dominante** : 60% de l'image (ambiance générale)
2. **Couleur secondaire** : 30% (personnages, objets)
3. **Couleur d'accent** : 10% (détails, points focaux)

**🎨 Outils de palette :**
- **Pipette** : Échantillonnage des couleurs
- **Nuancier** : Bibliothèque de couleurs
- **Harmonies** : Génération automatique de palettes
- **Dégradés** : Transitions douces

### Techniques de colorisation

**🎯 Méthodes de mise en couleur :**

#### Coloration par aplats
1. **Sélection** : Lasso polygonal pour zones
2. **Remplissage** : Pot de peinture ou Cmd+F
3. **Contours** : Trait d'encrage préservé
4. **Ombres** : Calque multiplié (Multiply)

#### Coloration par calques
- **Calque base** : Couleur locale des objets
- **Calque ombres** : Mode Multiply, 30-50% opacité
- **Calque lumières** : Mode Superposition, 20-40% opacité
- **Calque ambiant** : Mode Lumière douce, 10-20% opacité

**📊 Modes de fusion essentiels :**

| Mode | Effet | Usage |
|------|-------|-------|
| **Normal** | Standard | Couches de base |
| **Multiply** | Sombre | Ombres, transparence |
| **Screen** | Éclaire | Lumières, reflets |
| **Overlay** | Contraste | Volume, textures |
| **Soft Light** | Doux | Ambiance, corrections |

**💡 Conseil** : Travaillez avec des calques séparés pour chaque élément (personnages, décors, effets).

### Trames et textures

**🎨 Système de trames numériques :**

#### Trames traditionnelles (manga)
- **Point** : Distance, brouillard, ambiances
- **Ligne** : Vitesse, vent, énergie
- **Croix** : Ombre, volume, matière
- **Ton** : Ambiance, concentration

#### Textures numériques
1. **Bibliothèques** : Brushes prédéfinis
2. **Génération** : Filtres et patterns
3. **Personnalisation** : Création de brushes uniques
4. **Application** : Masques et modes de fusion

**📊 Densité de trames :**
- **5%** : Lumière diffuse, fond
- **20%** : Ombres légères, modelé
- **50%** : Ombres moyennes, contraste
- **80%** : Ombres profondes, noir
- **95%** : Noir pur, silhouettes

**⚠️ Attention** : Adaptez la densité des trames à la résolution d'affichage. Trop fin pour le web, trop grossier pour l'impression.

## Exportation pour impression ou publication web

### Préparation à l'export

**🎯 Checklist pré-export :**

#### Vérifications techniques
- [ ] Résolution appropriée (300 DPI impression, 72-96 DPI web)
- [ ] Format de couleur correct (CMJN impression, RVB web)
- [ ] Taille finale respectée
- [ ] Polices intégrées ou converties en courbes
- [ ] Calques fusionnés si nécessaire

#### Vérifications artistiques
- [ ] Contraste et lisibilité des bulles
- [ ] Cohérence de la colorimétrie
- [ ] Alignement des éléments
- [ ] Absence d'erreurs (traits parasites, pixels morts)
- [ ] Test d'impression ou d'affichage

**💡 Bonnes pratiques** : Créez un calque "Export" avec tous les éléments visibles et fusionnez-le avant l'export final.

### Formats d'export

**📊 Guide des formats :**

#### Pour l'impression
- **PDF** : Format universel, qualité préservée, compression
- **TIFF** : Qualité maximale, fichiers lourds
- **PSD** : Conservation des calques, format natif
- **JPEG** : Consultation, compression avec perte

#### Pour le web
- **PNG** : Transparence, qualité, taille moyenne
- **JPEG** : Petits fichiers, compression réglable
- **WebP** : Format moderne, compression optimisée
- **GIF** : Animations simples, palette limitée

#### Pour le webtoon/mobile
- **LongPNG** : Format vertical continu
- **JPEG2000** : Haute compression, qualité
- **HEIC** : Format Apple, très compressé

**⚠️ Attention** : Testez l'affichage sur différents appareils (smartphone, tablette, desktop) avant publication.

### Optimisation et compression

**🎯 Techniques d'optimisation :**

#### Compression intelligente
1. **JPEG** : Qualité 80-90% pour un bon compromis
2. **PNG** : Compression adaptative pour illustrations
3. **WebP** : Meilleure compression que JPEG/PNG

#### Redimensionnement adaptatif
- **Responsive** : Versions multiples selon la taille d'écran
- **Lazy loading** : Chargement progressif
- **CDN** : Distribution géographique des fichiers

**📊 Tailles recommandées :**
- **Miniature** : 300x400px (couverture)
- **Aperçu** : 800x1200px (lecture mobile)
- **HD** : 1200x1800px (lecture desktop)
- **Original** : 2400x3600px (archive)

**💡 Conseil** : Utilisez des outils comme ImageOptim, TinyPNG ou Squoosh pour l'optimisation automatique.

## Synthèse du chapitre

**✓ Points clés à retenir :**

1. **Composition adaptée** : Formats et grilles selon le support
2. **Cases fonctionnelles** : Lisibilité et impact visuel
3. **Bulles professionnelles** : Lettrage et placement cohérent
4. **Couleur narrative** : Palette et techniques au service de l'histoire
5. **Export optimisé** : Format et qualité selon la destination

**📚 Réflexion pour le prochain chapitre :**

Créer des planches statiques est une chose, mais le numérique offre des possibilités interactives infinies. Comment transformer une BD classique en expérience web interactive ? C'est ce que nous explorerons avec les webcomics et BD interactives.

**🎯 Exercice pratique :**
Créez une planche complète de 3-4 cases avec :
1. Composition selon une grille choisie
2. Bulles variées (dialogue, pensée, cri)
3. Palette de 5 couleurs maximum
4. Export en 3 formats différents (print, web, mobile)
5. Test de lisibilité sur différents supports

**🔗 Ressources supplémentaires :**
- **Blambot Fonts** : Polices spécialisées BD
- **Adobe Color** : Création de palettes
- **TinyPNG** : Optimisation d'images
- **Comic Book Layout** : Tutoriels de composition
- **Webtoon Canvas** : Guide des formats webtoon

---

**Évaluation du chapitre :**
- Quels sont les formats de cases les plus courants ?
- Comment créer une bulle de pensée vs dialogue ?
- Quelle est la différence entre RVB et CMJN ?
- Comment optimiser une image pour le web ?
