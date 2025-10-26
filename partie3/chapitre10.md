# Chapitre 10 : Frameworks pour la narration et l'interactivité

## Twine et la narration non linéaire

Twine est l'outil par excellence pour créer des histoires interactives non linéaires. Sa simplicité cache une puissance narrative impressionnante, parfaite pour les BD avec embranchements.

### Introduction à Twine

**🌟 Philosophie de Twine :**
- **Gratuit et open-source** : Accessible à tous
- **Interface visuelle** : Programmation par blocs
- **Texte centré** : Focus sur l'histoire, pas les graphismes
- **Export multiplateforme** : HTML, mobile, desktop

**📊 Types de projets Twine :**
- **Histoires à embranchements** : Choix multiples, fins variées
- **Romans visuels** : Texte + images, dialogues
- **Jeux narratifs** : Puzzles, exploration
- **BD interactives** : Cases conditionnelles, narration visuelle

**💡 Installation :**
```bash
# Via navigateur (recommandé)
https://twinery.org/

# Ou via Node.js
npm install -g tweego
```

### Structure narrative dans Twine

**🎯 Concepts fondamentaux :**

#### Passages (cases)
```
:: Start
Vous êtes dans une forêt sombre.
[[Continuez le chemin]]
[[Explorez les buissons]]

:: Chemin
Vous trouvez un sentier...
[[Suivre le sentier]]
[[Retourner en arrière]]

:: Buissons
Vous découvrez une clairière...
```

#### Variables et conditions
```
:: Inventaire
<<set $pieces to 0>>
<<set $clef to false>>

:: Conditionnel
<<if $pieces >= 10>>
    Vous avez assez d'argent !
<<else>>
    Il vous manque des pièces.
<</if>>
```

**📊 Syntaxe Twine :**

| Élément | Syntaxe | Usage |
|---------|---------|-------|
| **Lien** | `[[Texte\|Destination]]` | Navigation |
| **Variable** | `<<set $var to value>>` | Stockage |
| **Condition** | `<<if condition>>...<<else>>...<</if>>` | Logique |
| **Affichage** | `$variable` | Insertion |
| **Actions** | `<<actions>>` | Macros |

#### Styles et mise en forme
```css
/* Dans Story Styles */
.passage {
    font-family: 'Comic Sans', cursive;
    max-width: 600px;
    line-height: 1.6;
}

.link {
    color: #ff6b6b;
    text-decoration: none;
}

.link:hover {
    text-decoration: underline;
}
```

**💡 Bonnes pratiques** : Utilisez des noms de variables descriptifs ($playerName, $currentScene) et commentez votre code.

### Intégration d'images et médias

**🎨 Assets visuels dans Twine :**

#### Images de fond
```
:: Scene1
<img src="forest.jpg" alt="Forêt" style="width: 100%">
Vous entrez dans une forêt mystérieuse...
```

#### Cases de BD intégrées
```
:: Panel1
<div class="comic-panel">
    <img src="panel1.jpg" alt="Case 1">
    <div class="bubble">Que vois-je là ?</div>
</div>
```

#### Sons et musique
```html
<audio id="background-music" loop>
    <source src="forest-ambiance.mp3" type="audio/mpeg">
</audio>

<<audio background music volume 0.3>>
```

**📊 Formats supportés :**
- **Images** : JPG, PNG, GIF, WebP
- **Audio** : MP3, WAV, OGG
- **Vidéo** : MP4, WebM (limité)

### Exemples avancés

**🎮 BD interactive avec Twine :**

```twine
:: Introduction
<<set $chapter to 1>>
<<set $playerChoice to "">>
<img src="cover.jpg" alt="Couverture">

**Aventure Interactive**
Par [Votre nom]

Une histoire où **vos choix** déterminent la suite...

[[Commencer l'aventure]]

:: Choix1
<<if $chapter is 1>>
    Vous arrivez à un carrefour.
    <div class="comic-strip">
        <img src="carrefour.jpg">
        <div class="choice-bubble">Par où allez-vous ?</div>
    </div>

    [[Prendre à gauche|Gauche]]
    [[Prendre à droite|Droite]]
    [[Continuer tout droit|ToutDroit]]

<<else>>
    [[Retour au début|Introduction]]
<</if>>

:: Gauche
<<set $playerChoice to "gauche">>
<<set $chapter to 2>>
Vous prenez le chemin de gauche et découvrez...

[Description narrative avec image correspondante]

<<if $playerChoice is "gauche">>
    [[Suite alternative|Ending1]]
<</if>>
```

**💡 Technique narrative :** Utilisez les variables pour créer des fins multiples basées sur l'historique des choix.

## Ren'Py et le roman visuel

Ren'Py transforme les romans visuels en expériences narratives riches. Parfait pour les BD avec dialogues étendus et développement de personnages.

### Introduction à Ren'Py

**🌟 Caractéristiques :**
- **Spécialisé roman visuel** : Interface optimisée pour le genre
- **Script simple** : Langage Python-like accessible
- **Multiplateforme** : Windows, Mac, Linux, Mobile
- **Gratuit** : Open-source avec SDK complet

**📊 Comparaison avec Twine :**

| Aspect | Twine | Ren'Py |
|--------|-------|--------|
| **Interface** | Web/visuel | Script/éditeur |
| **Graphismes** | Basique | Avancé |
| **Dialogues** | Simple | Complexe |
| **Animation** | Limité | Étendu |
| **Distribution** | Facile | SDK requis |

### Structure d'un projet Ren'Py

**📁 Arborescence typique :**

```
game/
├── script.rpy          # Script principal
├── gui/               # Interface utilisateur
├── images/            # Assets visuels
│   ├── backgrounds/   # Arrières-plans
│   ├── characters/    # Personnages
│   └── panels/        # Cases BD
├── audio/             # Sons et musiques
├── fonts/             # Polices
└── python/            # Scripts Python
```

**🎯 Script de base Ren'Py :**

```python
# game/script.rpy
define hero = Character("Alex", color="#ff6b6b")
define sidekick = Character("Sam", color="#4ecdc4")

label start:
    scene forest background
    show alex normal at left
    show sam happy at right

    hero "Regarde Sam, une aventure nous attend !"

    menu:
        "Explorer la forêt":
            jump explore_forest
        "Chercher un abri":
            jump find_shelter

label explore_forest:
    scene forest deep
    show treasure chest at center

    hero "Incroyable ! Un trésor !"

    return
```

### Intégration de cases de BD

**🎨 Systèmes visuels avancés :**

#### Cases dynamiques
```python
# Affichage conditionnel de cases
label show_panel:
    if current_chapter == 1:
        show panel1 at comic_panel
    elif current_chapter == 2:
        show panel2 at comic_panel

    pause 2.0  # Affichage temporaire
    hide comic_panel

    return
```

#### Transitions entre cases
```python
# Transitions fluides
show panel1 at comic_panel with dissolve
pause 1.0
show panel2 at comic_panel with slideleft
```

**📊 Positions des éléments :**

| Position | Code | Usage |
|----------|------|-------|
| **Center** | `at center` | Cases principales |
| **Left/Right** | `at left`, `at right` | Dialogues, personnages |
| **Comic Panel** | `at comic_panel` | Zone dédiée BD |

### Animation et effets

**🎬 Animations Ren'Py :**

```python
# Animation de personnage
show alex normal at left
show alex happy at left with dissolve
pause 0.5
show alex normal at center with move

# Animation de cases
show panel1 at comic_panel
show panel1 at comic_panel with zoomin
pause 1.0
show panel2 at comic_panel with slideup
```

#### Effets visuels
```python
# Effets sur les cases
show panel1 at comic_panel with flash
show panel2 at comic_panel with shake
show panel3 at comic_panel with pixellate
```

**💡 Bonnes pratiques** : Limitez les animations à 0.5-1 seconde pour maintenir le rythme narratif.

### Interface et navigation

**🎮 Menus et navigation :**

```python
# Menu de chapitre
menu chapter_menu:
    "Chapitre 1 - Le Début":
        jump chapter1
    "Chapitre 2 - Le Milieu":
        jump chapter2
    "Chapitre 3 - La Fin":
        jump chapter3

# Navigation avec images
show chapter1_thumb at left
show chapter2_thumb at center
show chapter3_thumb at right

"Choisissez votre chapitre :"
```

**📊 Interface personnalisée :**
- **Options** : options.rpy pour la configuration
- **Screens** : screens.rpy pour les interfaces
- **Styles** : Style des boutons, textes, images

## Unity et Godot pour les BD hybrides

Les moteurs de jeu apportent une dimension gameplay aux BD, créant des expériences hybrides entre narration et interaction.

### Unity pour BD interactive

**🌟 Avantages Unity :**
- **Écosystème mature** : Asset Store, documentation
- **Performance** : Optimisé pour tous supports
- **C#** : Langage puissant et typé
- **2D/3D** : Support complet des deux dimensions

**📊 Pipeline BD Unity :**

#### Setup du projet
```csharp
// Assets/Scripts/ComicManager.cs
using UnityEngine;
using UnityEngine.UI;

public class ComicManager : MonoBehaviour
{
    public GameObject[] panels;
    private int currentPanel = 0;

    void Start()
    {
        ShowPanel(0);
    }

    public void NextPanel()
    {
        if (currentPanel < panels.Length - 1)
        {
            currentPanel++;
            ShowPanel(currentPanel);
        }
    }

    private void ShowPanel(int index)
    {
        for (int i = 0; i < panels.Length; i++)
        {
            panels[i].SetActive(i == index);
        }
    }
}
```

#### Intégration d'images
```
Assets/
├── Sprites/
│   ├── Backgrounds/
│   ├── Characters/
│   └── Panels/
├── Audio/
│   ├── Music/
│   └── SFX/
├── Prefabs/
│   └── ComicPanel.prefab
└── Scenes/
    └── ComicScene.unity
```

**🎯 Composants UI pour BD :**

```csharp
// Assets/Scripts/DialogueSystem.cs
using UnityEngine;
using TMPro;

public class DialogueSystem : MonoBehaviour
{
    public TextMeshProUGUI dialogueText;
    public Image characterPortrait;

    public void ShowDialogue(string text, Sprite portrait)
    {
        dialogueText.text = text;
        characterPortrait.sprite = portrait;

        // Animation d'apparition
        StartCoroutine(TypeText(text));
    }

    private IEnumerator TypeText(string text)
    {
        dialogueText.text = "";
        foreach (char letter in text)
        {
            dialogueText.text += letter;
            yield return new WaitForSeconds(0.05f);
        }
    }
}
```

### Godot pour BD indépendantes

**🌟 Forces de Godot :**
- **Open-source** : Gratuit, pas de royalties
- **Léger** : Performance optimisée
- **GDScript** : Langage simple et expressif
- **Export facile** : Multiplateforme en un clic

**📁 Structure Godot pour BD :**

```
ComicProject/
├── scenes/
│   ├── ComicScene.tscn
│   ├── Panel.tscn
│   └── DialogueBox.tscn
├── scripts/
│   ├── ComicManager.gd
│   └── DialogueSystem.gd
├── assets/
│   ├── images/
│   ├── audio/
│   └── fonts/
├── ui/
│   └── themes/
└── export_presets.cfg
```

**🎯 Script Godot exemple :**

```gdscript
# scripts/ComicManager.gd
extends Node2D

export var panels: Array = []
var current_panel: int = 0

func _ready():
    show_panel(0)

func next_panel():
    if current_panel < panels.size() - 1:
        current_panel += 1
        show_panel(current_panel)

func show_panel(index: int):
    for i in range(panels.size()):
        panels[i].visible = (i == index)

# Animation de transition
func _on_panel_transition():
    $AnimationPlayer.play("panel_fade")
```

#### Interface visuelle Godot
```gdscript
# Interface avec Control nodes
Panel Container (cases)
├── TextureRect (image de fond)
├── Label (dialogue)
├── Button (navigation)
└── AnimationPlayer (effets)
```

**💡 Avantage Godot** : Interface de développement plus accessible que Unity pour les non-programmeurs.

### Comparaison des moteurs

**📊 Unity vs Godot pour BD :**

| Critère | Unity | Godot |
|---------|-------|-------|
| **Prix** | Gratuit + Asset Store payant | 100% Gratuit |
| **Langage** | C# (complexe) | GDScript (simple) |
| **2D** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **3D** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Mobile** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Web** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Communauté** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Apprentissage** | Moyenne | Facile |

**🎯 Recommandations :**
- **Unity** : Projets complexes, 3D, performance critique
- **Godot** : Projets indépendants, apprentissage, 2D pur

## Synthèse du chapitre

**✓ Points clés à retenir :**

1. **Twine** : Narration non linéaire, simplicité, texte centré
2. **Ren'Py** : Romans visuels, dialogues riches, animations
3. **Unity** : BD hybrides, gameplay, performance
4. **Godot** : Alternative open-source, 2D optimisé, accessibilité

**📚 Réflexion pour le prochain chapitre :**

Maîtriser ces frameworks ouvre des horizons narratifs infinis, mais comment créer sa propre plateforme de diffusion ? Comment héberger, monétiser et promouvoir ses BD numériques ? C'est ce que nous verrons au chapitre suivant.

**🎯 Exercice pratique :**
1. Créez une histoire simple avec Twine (3-5 passages)
2. Ajoutez une variable et une condition
3. Exportez en HTML et testez
4. Comparez avec un script Ren'Py basique
5. Testez l'interface de Godot avec une scène BD

**🔗 Ressources supplémentaires :**
- **Twine Documentation** : twinery.org/wiki
- **Ren'Py Documentation** : renpy.org/doc
- **Unity Learn** : learn.unity.com
- **Godot Docs** : docs.godotengine.org
- **Interactive Fiction** : ifdb.tads.org

---

**Évaluation du chapitre :**
- Quelle est la différence entre Twine et Ren'Py ?
- Comment créer une variable dans Twine ?
- Quels sont les avantages de Unity pour les BD ?
- Quand choisir Godot plutôt que Unity ?
