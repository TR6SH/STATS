TRASHSTATS V2 — projet web évolutif

CONTENU
- Recherche de catalogue en ligne : MusicBrainz (artistes, discographie) + iTunes Search (albums et morceaux).
- Ajout de scrobbles en choisissant un morceau depuis les résultats de recherche.
- Pages artistes avec discographie MusicBrainz (albums, EP, singles).
- Top 100 personnel artistes / albums / morceaux.
- Historique modifiable/supprimable, favoris.
- Écrans de compte, profil, amis et demandes d'amis.
- Stockage local immédiat.

IMPORTANT : la connexion, la synchronisation et les amis nécessitent ton propre projet Firebase. Ils ne sont PAS activés tant que firebase-config.js n'est pas configuré. Ne partage jamais les identifiants privés de ton compte.

INSTALLATION GITHUB PAGES
1. Décompresse TRASHSTATS_V2.zip.
2. Dans ton dépôt GitHub, ajoute/remplace tous les fichiers à la racine : index.html, style.css, app.js, manifest.json, sw.js, firebase-config.js, firestore.rules et README.txt.
3. Commit les changements.
4. Settings > Pages > Deploy from a branch > main > /(root).
5. Ouvre l'adresse GitHub Pages dans Safari. Pour installer : bouton Partager > Sur l'écran d'accueil.

CONFIGURATION FIREBASE (pour Google/e-mail + amis)
1. Avec l'aide d'un parent/adulte si nécessaire, crée un projet sur https://console.firebase.google.com/.
2. Ajoute une application Web dans les paramètres du projet et copie la configuration web.
3. Authentication > Sign-in method : active Email/Password et Google.
4. Firestore Database : crée une base en mode production.
5. Remplace les valeurs "REMPLACER" dans firebase-config.js par les valeurs de ta configuration et passe enabled à true.
6. Dans Firestore > Rules, colle le contenu de firestore.rules puis publie.
7. Authentication > Settings > Authorized domains : ajoute ton domaine GitHub Pages, par ex. tr6sh.github.io.
8. Recharge le site.

Limites et transparence
- MusicBrainz et iTunes Search sont des catalogues de métadonnées, pas les bibliothèques privées de Spotify/Deezer. Les résultats, pochettes et discographies peuvent varier selon les données disponibles.
- MusicBrainz recommande une cadence raisonnable; ce prototype ne doit pas être utilisé pour envoyer des recherches automatisées en masse.
- Les scrobbles et favoris locaux restent sur le navigateur/appareil. La synchro cloud Firebase est un prototype initial : les données sont importées depuis le stockage local lors de la connexion, mais les suppressions/édition avancées nécessiteront une synchronisation plus complète avant une utilisation multi-appareils fiable.
- Les amis et demandes d'amis sont un prototype. Les règles Firestore fournies protègent les données personnelles par défaut; la recherche par pseudo requiert un ajustement de règles/Cloud Function pour fonctionner de manière sécurisée à grande échelle. Ne publie pas ce service à grande échelle sans audit des règles.
- ShazamKit natif demande une app iOS compilée avec Xcode sur Mac; ce site ne peut pas fournir le scrobbling micro continu en arrière-plan.
