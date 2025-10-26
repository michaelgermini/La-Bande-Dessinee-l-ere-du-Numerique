# Chapitre 9 : Frameworks web pour BD interactives

## Structurer une BD avec React

React excelle dans la création d'interfaces complexes et modulaires. Pour une BD interactive, nous allons structurer le projet comme une application narrative avec des composants réutilisables.

### Architecture de projet React

**📁 Structure recommandée :**

```
src/
├── components/
│   ├── ComicPanel/
│   ├── Bubble/
│   ├── Character/
│   ├── Navigation/
│   └── ProgressBar/
├── hooks/
│   ├── useComicState.js
│   ├── useKeyboard.js
│   └── useProgress.js
├── data/
│   ├── comicData.js
│   └── chapters.js
├── styles/
│   ├── main.css
│   └── animations.css
└── App.js
```

**🎯 Composants fondamentaux :**

#### ComicPanel Component
```jsx
// src/components/ComicPanel/ComicPanel.jsx
import React from 'react';
import Bubble from '../Bubble/Bubble';
import './ComicPanel.css';

const ComicPanel = ({
    image,
    bubbles = [],
    onClick,
    className = '',
    interactive = true
}) => {
    return (
        <div
            className={`comic-panel ${className}`}
            onClick={interactive ? onClick : undefined}
            style={{ backgroundImage: `url(${image})` }}
        >
            {bubbles.map((bubble, index) => (
                <Bubble
                    key={index}
                    text={bubble.text}
                    position={bubble.position}
                    type={bubble.type}
                />
            ))}
        </div>
    );
};

export default ComicPanel;
```

#### Bubble Component
```jsx
// src/components/Bubble/Bubble.jsx
import React from 'react';
import './Bubble.css';

const Bubble = ({ text, position, type = 'dialogue' }) => {
    const bubbleClass = `bubble bubble-${type}`;

    return (
        <div
            className={bubbleClass}
            style={{
                left: position.x,
                top: position.y
            }}
        >
            <span className="bubble-text">{text}</span>
            <div className="bubble-tail"></div>
        </div>
    );
};

export default Bubble;
```

**💡 Bonnes pratiques** : Créez des composants atomiques (réutilisables) et composez-les pour des structures complexes.

### Gestion d'état avec hooks

**🎯 Hook personnalisé pour l'état de la BD :**

```jsx
// src/hooks/useComicState.js
import { useState, useCallback } from 'react';

const useComicState = (initialChapter = 0) => {
    const [currentChapter, setCurrentChapter] = useState(initialChapter);
    const [currentPanel, setCurrentPanel] = useState(0);
    const [isAnimating, setIsAnimating] = useState(false);
    const [userChoices, setUserChoices] = useState({});

    const nextPanel = useCallback(() => {
        if (isAnimating) return;

        setIsAnimating(true);
        setTimeout(() => {
            setCurrentPanel(prev => prev + 1);
            setIsAnimating(false);
        }, 300);
    }, [isAnimating]);

    const previousPanel = useCallback(() => {
        if (isAnimating || currentPanel === 0) return;

        setIsAnimating(true);
        setTimeout(() => {
            setCurrentPanel(prev => prev - 1);
            setIsAnimating(false);
        }, 300);
    }, [isAnimating, currentPanel]);

    const jumpToChapter = useCallback((chapterIndex) => {
        setCurrentChapter(chapterIndex);
        setCurrentPanel(0);
    }, []);

    const makeChoice = useCallback((choiceId, value) => {
        setUserChoices(prev => ({
            ...prev,
            [choiceId]: value
        }));
    }, []);

    return {
        currentChapter,
        currentPanel,
        isAnimating,
        userChoices,
        nextPanel,
        previousPanel,
        jumpToChapter,
        makeChoice
    };
};
```

**📊 Données de la BD :**

```jsx
// src/data/comicData.js
export const comicData = {
    title: "Aventure Interactive",
    chapters: [
        {
            id: 1,
            title: "Le Départ",
            panels: [
                {
                    id: 1,
                    image: "/images/panel1.jpg",
                    bubbles: [
                        {
                            text: "Il était une fois...",
                            position: { x: "20%", y: "10%" },
                            type: "narration"
                        }
                    ],
                    duration: 3000
                },
                {
                    id: 2,
                    image: "/images/panel2.jpg",
                    bubbles: [
                        {
                            text: "Où vais-je ?",
                            position: { x: "30%", y: "15%" },
                            type: "thought"
                        },
                        {
                            text: "Vers l'aventure !",
                            position: { x: "70%", y: "20%" },
                            type: "dialogue"
                        }
                    ],
                    choices: [
                        {
                            id: "path",
                            text: "Prendre le chemin de gauche",
                            consequence: { chapter: 2, panel: 1 }
                        },
                        {
                            id: "path",
                            text: "Prendre le chemin de droite",
                            consequence: { chapter: 3, panel: 1 }
                        }
                    ]
                }
            ]
        }
    ]
};
```

## Animer avec Framer Motion

Framer Motion apporte des animations fluides et expressives à React. Parfait pour les transitions narratives et les effets visuels.

### Animations de base

**🎬 Transitions entre panels :**

```jsx
// src/components/ComicPanel/ComicPanel.jsx
import { motion, AnimatePresence } from 'framer-motion';
import Bubble from '../Bubble/Bubble';

const panelVariants = {
    enter: {
        opacity: 0,
        scale: 0.8,
        y: 50
    },
    center: {
        opacity: 1,
        scale: 1,
        y: 0
    },
    exit: {
        opacity: 0,
        scale: 1.1,
        y: -50
    }
};

const ComicPanel = ({ image, bubbles, onClick, isVisible }) => {
    return (
        <AnimatePresence>
            {isVisible && (
                <motion.div
                    className="comic-panel"
                    variants={panelVariants}
                    initial="enter"
                    animate="center"
                    exit="exit"
                    transition={{
                        duration: 0.5,
                        ease: "easeInOut"
                    }}
                    onClick={onClick}
                >
                    <motion.img
                        src={image}
                        alt="Case"
                        initial={{ scale: 1.05 }}
                        animate={{ scale: 1 }}
                        transition={{ duration: 0.8 }}
                    />

                    {bubbles.map((bubble, index) => (
                        <motion.div
                            key={index}
                            initial={{ opacity: 0, y: 20 }}
                            animate={{ opacity: 1, y: 0 }}
                            transition={{
                                delay: index * 0.2,
                                duration: 0.5
                            }}
                        >
                            <Bubble {...bubble} />
                        </motion.div>
                    ))}
                </motion.div>
            )}
        </AnimatePresence>
    );
};
```

### Animations de bulles

**💬 Bulles animées :**

```jsx
// src/components/Bubble/AnimatedBubble.jsx
import { motion } from 'framer-motion';
import Bubble from './Bubble';

const AnimatedBubble = ({ text, position, type, delay = 0 }) => {
    const bubbleVariants = {
        hidden: {
            opacity: 0,
            scale: 0.3,
            y: 30
        },
        visible: {
            opacity: 1,
            scale: 1,
            y: 0,
            transition: {
                type: "spring",
                stiffness: 100,
                damping: 15,
                delay: delay
            }
        }
    };

    const tailVariants = {
        hidden: { scale: 0 },
        visible: {
            scale: 1,
            transition: {
                delay: delay + 0.3,
                duration: 0.2
            }
        }
    };

    return (
        <motion.div
            variants={bubbleVariants}
            initial="hidden"
            animate="visible"
            style={{
                position: 'absolute',
                left: position.x,
                top: position.y
            }}
        >
            <Bubble text={text} type={type} />
            <motion.div
                className="bubble-tail"
                variants={tailVariants}
                style={{
                    position: 'absolute',
                    bottom: '-10px',
                    left: '50%',
                    transform: 'translateX(-50%)'
                }}
            />
        </motion.div>
    );
};
```

**📊 Types d'animations narratives :**

| Animation | Usage | Exemple |
|-----------|-------|---------|
| **Fade** | Transitions douces | Changement de scène |
| **Slide** | Mouvement directionnel | Entrée de personnage |
| **Scale** | Mise en valeur | Révélation importante |
| **Rotate** | Dynamisme | Action tournante |
| **Spring** | Naturel | Mouvements organiques |

**💡 Conseil** : Utilisez des transitions de 300-500ms pour les panels, 100-200ms pour les éléments.

### Interactions gestuelles

**👆 Animations tactiles :**

```jsx
// src/hooks/useGestures.js
import { useEffect } from 'react';

export const useGestures = (elementRef, onSwipeLeft, onSwipeRight) => {
    useEffect(() => {
        const element = elementRef.current;
        if (!element) return;

        let startX, startY, currentX, currentY;

        const handleTouchStart = (e) => {
            startX = e.touches[0].clientX;
            startY = e.touches[0].clientY;
        };

        const handleTouchMove = (e) => {
            currentX = e.touches[0].clientX;
            currentY = e.touches[0].clientY;
        };

        const handleTouchEnd = () => {
            const diffX = currentX - startX;
            const diffY = currentY - startY;

            if (Math.abs(diffX) > Math.abs(diffY)) {
                if (Math.abs(diffX) > 50) {
                    if (diffX > 0) {
                        onSwipeRight?.();
                    } else {
                        onSwipeLeft?.();
                    }
                }
            }
        };

        element.addEventListener('touchstart', handleTouchStart);
        element.addEventListener('touchmove', handleTouchMove);
        element.addEventListener('touchend', handleTouchEnd);

        return () => {
            element.removeEventListener('touchstart', handleTouchStart);
            element.removeEventListener('touchmove', handleTouchMove);
            element.removeEventListener('touchend', handleTouchEnd);
        };
    }, [elementRef, onSwipeLeft, onSwipeRight]);
};
```

## Créer des effets dynamiques avec PixiJS

PixiJS excelle dans les effets visuels avancés et les animations performantes. Idéal pour les BD avec beaucoup d'action ou d'effets spéciaux.

### Intégration React + PixiJS

**🎮 Setup React-Pixi :**

```jsx
// src/components/PixiComic/PixiComic.jsx
import React, { useEffect, useRef } from 'react';
import * as PIXI from 'pixi.js';
import { Stage, Container, Sprite, Text } from '@pixi/react';

const PixiComic = ({ panels, currentPanel, onPanelChange }) => {
    const appRef = useRef();

    useEffect(() => {
        if (appRef.current) {
            // Configuration PixiJS
            const app = appRef.current;

            // Effets de particules
            const particleContainer = new PIXI.Container();
            app.stage.addChild(particleContainer);

            // Animation de transition
            app.ticker.add((delta) => {
                // Animation logic
            });
        }
    }, [currentPanel]);

    return (
        <Stage width={800} height={600} ref={appRef}>
            <Container>
                {panels.map((panel, index) => (
                    <Sprite
                        key={index}
                        image={panel.image}
                        x={panel.x}
                        y={panel.y}
                        alpha={index === currentPanel ? 1 : 0}
                        interactive={true}
                        pointerdown={() => onPanelChange(index)}
                    />
                ))}
            </Container>
        </Stage>
    );
};
```

### Système de particules

**✨ Effets de particules :**

```jsx
// src/components/ParticleSystem/ParticleSystem.jsx
import { useMemo } from 'react';
import * as PIXI from 'pixi.js';

const ParticleSystem = ({ type, position, intensity = 1 }) => {
    const particleConfig = useMemo(() => {
        switch (type) {
            case 'explosion':
                return {
                    count: 50 * intensity,
                    speed: { min: 2, max: 8 },
                    life: { min: 0.5, max: 1.5 },
                    colors: ['#ff4444', '#ff8844', '#ffaa44']
                };
            case 'magic':
                return {
                    count: 20 * intensity,
                    speed: { min: 1, max: 3 },
                    life: { min: 1, max: 3 },
                    colors: ['#4444ff', '#8844ff', '#aa44ff']
                };
            case 'rain':
                return {
                    count: 100 * intensity,
                    speed: { min: 5, max: 10 },
                    life: { min: 2, max: 4 },
                    colors: ['#4444aa', '#6666aa']
                };
            default:
                return { count: 10, speed: { min: 1, max: 3 }, life: { min: 1, max: 2 } };
        }
    }, [type, intensity]);

    // Création des particules avec PIXI
    const particles = useMemo(() => {
        return Array.from({ length: particleConfig.count }, (_, i) => ({
            id: i,
            x: position.x + (Math.random() - 0.5) * 20,
            y: position.y + (Math.random() - 0.5) * 20,
            vx: (Math.random() - 0.5) * particleConfig.speed.max,
            vy: (Math.random() - 0.5) * particleConfig.speed.max,
            life: Math.random() * (particleConfig.life.max - particleConfig.life.min) + particleConfig.life.min,
            color: particleConfig.colors[Math.floor(Math.random() * particleConfig.colors.length)]
        }));
    }, [particleConfig, position]);

    return (
        <div className="particle-container">
            {particles.map(particle => (
                <div
                    key={particle.id}
                    className="particle"
                    style={{
                        left: particle.x,
                        top: particle.y,
                        backgroundColor: particle.color,
                        animationDuration: `${particle.life}s`
                    }}
                />
            ))}
        </div>
    );
};
```

**📊 Types d'effets avancés :**

| Effet | Usage | Paramètres |
|-------|-------|------------|
| **Particules** | Explosion, magie, pluie | Couleur, vitesse, durée |
| **Shaders** | Filtres visuels | Luminosité, contraste, blur |
| **Masks** | Révélations | Forme, animation |
| **Filters** | Ambiance | Bloom, distortion, color grading |

**💡 Bonnes pratiques** : Limitez les particules à 200-300 pour maintenir 60 FPS.

### Filtres et shaders

**🎨 Effets visuels avancés :**

```jsx
// src/components/PanelFilters/PanelFilters.jsx
import { useMemo } from 'react';
import * as PIXI from 'pixi.js';

const PanelFilters = ({ children, filterType, intensity = 1 }) => {
    const filter = useMemo(() => {
        switch (filterType) {
            case 'bloom':
                return new PIXI.filters.AdvancedBloomFilter({
                    threshold: 0.1,
                    bloomScale: intensity,
                    brightness: intensity,
                    blur: 3
                });
            case 'blur':
                return new PIXI.filters.BlurFilter(intensity * 5);
            case 'distortion':
                return new PIXI.filters.BulgePinchFilter({
                    radius: 100,
                    strength: intensity * 0.5
                });
            case 'vintage':
                return new PIXI.filters.ColorMatrixFilter();
            default:
                return null;
        }
    }, [filterType, intensity]);

    return (
        <PIXI.Container filters={filter ? [filter] : []}>
            {children}
        </PIXI.Container>
    );
};
```

## Intégrer sons, défilement et transitions

### Système audio intégré

**🎵 Gestion audio avec React :**

```jsx
// src/hooks/useAudio.js
import { useState, useRef, useCallback } from 'react';

export const useAudio = () => {
    const [isPlaying, setIsPlaying] = useState(false);
    const [volume, setVolume] = useState(0.5);
    const audioRef = useRef(new Audio());

    const playSound = useCallback((soundPath, options = {}) => {
        const audio = new Audio(soundPath);
        audio.volume = volume * (options.volume || 1);
        audio.loop = options.loop || false;

        if (options.fadeIn) {
            audio.volume = 0;
            audio.play().then(() => {
                // Fade in effect
                let currentVolume = 0;
                const fadeInterval = setInterval(() => {
                    currentVolume += 0.1;
                    audio.volume = Math.min(currentVolume * volume, volume);
                    if (currentVolume >= 1) clearInterval(fadeInterval);
                }, 100);
            });
        } else {
            audio.play();
        }

        return audio;
    }, [volume]);

    const playBackgroundMusic = useCallback((musicPath) => {
        audioRef.current.src = musicPath;
        audioRef.current.loop = true;
        audioRef.current.volume = volume * 0.3; // Background volume
        audioRef.current.play();
        setIsPlaying(true);
    }, [volume]);

    const stopMusic = useCallback(() => {
        audioRef.current.pause();
        audioRef.current.currentTime = 0;
        setIsPlaying(false);
    }, []);

    return {
        isPlaying,
        volume,
        setVolume,
        playSound,
        playBackgroundMusic,
        stopMusic
    };
};
```

**📊 Sons narratifs :**
- **Ambiance** : Musique de fond adaptative
- **Actions** : Effets sonores synchronisés
- **Dialogues** : Voix off optionnelles
- **Transitions** : Sons de page, révélations

### Défilement narratif (scroll)

**📜 Navigation par scroll :**

```jsx
// src/components/ScrollComic/ScrollComic.jsx
import { useEffect, useRef, useState } from 'react';
import { motion, useScroll, useTransform } from 'framer-motion';

const ScrollComic = ({ panels }) => {
    const containerRef = useRef();
    const { scrollYProgress } = useScroll({
        container: containerRef
    });

    const [currentPanel, setCurrentPanel] = useState(0);

    useEffect(() => {
        const unsubscribe = scrollYProgress.onChange((value) => {
            const panelIndex = Math.floor(value * panels.length);
            setCurrentPanel(Math.min(panelIndex, panels.length - 1));
        });

        return unsubscribe;
    }, [scrollYProgress, panels.length]);

    return (
        <div ref={containerRef} className="scroll-comic">
            <motion.div
                style={{
                    y: useTransform(scrollYProgress, [0, 1], ['0%', '-50%'])
                }}
            >
                {panels.map((panel, index) => (
                    <motion.div
                        key={index}
                        className="panel-container"
                        style={{
                            opacity: useTransform(
                                scrollYProgress,
                                [index / panels.length, (index + 1) / panels.length],
                                [0, 1]
                            )
                        }}
                    >
                        <ComicPanel {...panel} />
                    </motion.div>
                ))}
            </motion.div>
        </div>
    );
};
```

**💡 Techniques de scroll :**
- **Parallax** : Différentes vitesses de défilement
- **Sticky panels** : Cases qui restent visibles
- **Trigger zones** : Activation d'animations
- **Progress bar** : Indicateur de lecture

### Transitions avancées

**🎭 Systèmes de transition :**

```jsx
// src/components/TransitionSystem/TransitionSystem.jsx
import { AnimatePresence, motion } from 'framer-motion';

const transitionVariants = {
    fade: {
        initial: { opacity: 0 },
        animate: { opacity: 1 },
        exit: { opacity: 0 }
    },
    slide: {
        initial: { x: '100%' },
        animate: { x: 0 },
        exit: { x: '-100%' }
    },
    zoom: {
        initial: { scale: 0.8, opacity: 0 },
        animate: { scale: 1, opacity: 1 },
        exit: { scale: 1.2, opacity: 0 }
    },
    rotate: {
        initial: { rotateY: 90, opacity: 0 },
        animate: { rotateY: 0, opacity: 1 },
        exit: { rotateY: -90, opacity: 0 }
    }
};

const TransitionSystem = ({
    children,
    transitionType = 'fade',
    duration = 0.5
}) => {
    return (
        <AnimatePresence mode="wait">
            <motion.div
                key={children.key}
                variants={transitionVariants[transitionType]}
                initial="initial"
                animate="animate"
                exit="exit"
                transition={{ duration }}
            >
                {children}
            </motion.div>
        </AnimatePresence>
    );
};
```

**📊 Transitions contextuelles :**
- **Fade** : Changements subtils, flashbacks
- **Slide** : Progression narrative, mouvement
- **Zoom** : Révélations, détails importants
- **Rotate** : Changements de perspective

## Synthèse du chapitre

**✓ Points clés à retenir :**

1. **Architecture React** : Composants modulaires et hooks d'état
2. **Framer Motion** : Animations fluides et expressives
3. **PixiJS** : Performance 2D et effets visuels avancés
4. **Audio intégré** : Ambiance et effets sonores synchronisés
5. **Transitions narratives** : Scroll et effets de mise en scène

**📚 Réflexion pour le prochain chapitre :**

Créer des interfaces interactives est une chose, mais exploiter la narration non linéaire et les moteurs de jeu ouvre de nouveaux horizons. Comment créer des BD avec embranchements narratifs avec Twine ? Comment développer des romans visuels avec Ren'Py ? Comment créer des BD hybrides avec Unity et Godot ? C'est ce que nous explorerons au chapitre suivant.

**🎯 Exercice pratique :**
1. Créez un composant ComicPanel avec React
2. Ajoutez une animation d'entrée avec Framer Motion
3. Intégrez un effet de particules simple
4. Testez les transitions entre panels
5. Ajoutez un son au clic sur une bulle

**🔗 Ressources supplémentaires :**
- **Framer Motion Docs** : www.framer.com/motion
- **React-Pixi** : react-pixi.org
- **PixiJS Filters** : filters.pixijs.download
- **Web Audio API** : developer.mozilla.org
- **Framer Motion Examples** : www.framer.com/motion/examples

---

**Évaluation du chapitre :**
- Comment structurer une BD avec React ?
- Quels types d'animations Framer Motion offre-t-il ?
- Comment créer des effets de particules avec PixiJS ?
- Quelles sont les bonnes pratiques pour l'intégration audio ?
