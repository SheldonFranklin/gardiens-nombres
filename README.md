# Les Gardiens des Nombres

Jeu de maths de CE1 : on attrape et on fait évoluer des créatures en réussissant des calculs.
Fonctionne sur téléphone et tablette, s'installe sur l'écran d'accueil et marche hors ligne.

## Synchronisation entre appareils (code famille)

Sans réglage, la progression reste sur chaque appareil (avec un code de sauvegarde à copier-coller).
Pour la synchroniser automatiquement :

1. Console Firebase : créer un projet, puis une base **Firestore** (mode production).
2. Règles Firestore :
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{db}/documents {
       match /saves/{id} { allow get, create, update: if true; allow list, delete: if false; }
     }
   }
   ```
   Sans `list`, seul quelqu'un qui connaît le code (8 caractères) peut lire ou écrire une sauvegarde.
3. Renseigner `projectId` et `apiKey` dans l'objet `CLOUD` au début du script de `index.html`.
4. Dans le jeu : Espace parent → « Code famille » → créer un code sur un appareil, le saisir sur l'autre.

Aucune donnée personnelle n'est envoyée : seulement l'état du jeu, sous un code aléatoire.
