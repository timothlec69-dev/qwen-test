# 🎮 Les 4tastrophes v10.4.0 - Mobile Enhanced

## 📱 Améliorations Mobile Apportées

Ce fichier **les4tastrophes_v10.4.0_mobile.html** est une version optimisée pour mobile du jeu original v10.3.3, avec des contrôles tactiles améliorés.

---

## ✨ Modifications Effectuées

### 1. **Joystick Tactile Renforcé**
- **Position** : Déplacé à `(100, H-100)` pour un meilleur accès
- **Rayon** : Augmenté de `50` à `55` pixels
- **Zone de base** : Rayon extérieur augmenté (`jr + 8` au lieu de `jr + 6`)
- **Thumb (doigt)** : Rayon augmenté de `20` à `24` pixels
- **Visibilité** : Opacité augmentée de `0.45` à `0.55`

### 2. **Boutons d'Action Agrandis**
| Bouton | Position X | Position Y | Rayon | Zone tactile |
|--------|------------|------------|-------|--------------|
| ATK (Attaque) | W-80 | H-70 | 42px | ×2.0 |
| SAUT (Jump) | W-85 | H-145 | 36px | ×2.0 |
| SPEC (Spécial) | W-150 | H-120 | 36px | ×2.0 |
| BLOC (Blocage) | W-150 | H-70 | 36px | ×2.0 |

**Améliorations :**
- Tous les boutons ont un rayon augmenté (36-42px au lieu de 30-36px)
- Zone de détection doublée (×2.0 au lieu de ×1.8)
- Texte plus grand : `15px` pour les gros boutons, `12px` pour les petits
- Effet de pulse amélioré : `1.05` quand actif, `0.9` quand inactif
- Ombre néon renforcée : `22px` de blur quand actif
- Bordure plus épaisse : `3px` actif, `2px` inactif

### 3. **Deadzone du Joystick**
- Augmentée de `10` à `15` pixels pour éviter les mouvements accidentels

### 4. **Version Mise à Jour**
- Titre changé : `v10.4.0 - Mobile Enhanced`

---

## 🎯 Comment Jouer sur Mobile

### Contrôles Tactiles :

#### 🕹️ Joystick (Gauche)
- **Zone gauche de l'écran** : Glissez pour déplacer votre personnage
- Le joystick suit votre doigt dans un rayon limité
- Relâchez pour revenir au centre

#### 🔘 Boutons (Droite)
- **ATK** (Rouge, en bas à droite) : Attaque normale
- **SAUT** (Bleu, au-dessus d'ATK) : Sauter
- **SPEC** (Jaune, à gauche de SAUT) : Attaque spéciale
- **BLOC** (Violet, au-dessus d'ATK) : Bloquer les attaques

### Combos Spéciaux :
- **Attaque + Bas** : Attaque spéciale (maintenir ATK + glisser vers le bas)
- **Saut + Saut** : Double saut (si disponible pour le personnage)

---

## 📋 Fichiers Créés/Modifiés

| Fichier | Description |
|---------|-------------|
| `les4tastrophes_v10.4.0_mobile.html` | Version mobile optimisée |
| `MOBILE_README.md` | Ce fichier de documentation |

---

## 🚀 Utilisation

1. Ouvrez `les4tastrophes_v10.4.0_mobile.html` dans un navigateur mobile
2. Le jeu détecte automatiquement si vous êtes sur mobile/tablette
3. Les contrôles tactiles apparaissent pendant le combat
4. Sur desktop, les contrôles tactiles sont masqués (clavier/souris restent actifs)

---

## 🔧 Paramètres Techniques Modifiés

```javascript
// Configuration TC (Touch Controls)
var TC = {
  JOYSTICK_X: 100,           // was 90
  JOYSTICK_Y: H-100,         // was H-90
  JOYSTICK_RADIUS: 55,       // was 50
  
  BTN_ATK_R: 42,             // was 36
  BTN_JUMP_R: 36,            // was 30
  BTN_SPEC_R: 36,            // was 30
  BTN_BLOCK_R: 36,           // was 30
  
  // Zones de détection : ×2.0 (was ×1.8)
};
```

---

## 💡 Conseils pour Mobile

- **Mode Paysage** : Jouez en mode paysage pour une meilleure expérience
- **Ne pas zoomer** : Le viewport est configuré pour empêcher le zoom
- **Multi-touch** : Le jeu supporte plusieurs doigts simultanément
- **Pause** : Si besoin, quittez l'onglet pour mettre en pause

---

## 📝 Notes

- Les contrôles clavier/souris restent fonctionnels sur desktop
- La détection mobile utilise `ontouchstart` et `navigator.maxTouchPoints`
- Compatible iOS Safari, Android Chrome, Firefox Mobile
- Aucun téléchargement d'application requis - fonctionne directement dans le navigateur

---

**Créé avec ❤️ pour une meilleure expérience mobile !**
