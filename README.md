# Images → PDF

Un outil gratuit qui assemble plusieurs images (photos, scans, captures d'écran) en un seul fichier PDF, en respectant si besoin une taille maximale (par exemple 5 Mo pour un envoi par e-mail ou un dépôt en ligne).

Il n'y a pas de logiciel à télécharger ici : seulement une recette à coller dans un assistant d'IA, qui fabrique l'outil pour vous.

## Ce que fait l'outil

- Vous déposez vos images et les mettez dans l'ordre des pages.
- Vous choisissez le nom du PDF.
- Vous fixez une taille maximale en Mo : l'outil trouve seul le meilleur réglage de qualité qui tient dans cette limite. Vous pouvez aussi régler la qualité et la taille des images vous-même.
- Vous téléchargez le PDF.

## Confidentialité

Vos images ne quittent jamais votre ordinateur. Tout le travail se fait dans votre navigateur.

Au tout premier lancement, l'outil télécharge une seule fois son moteur de calcul (Python, environ 14 Mo) depuis un site public de logiciels libres. Il le garde ensuite dans votre navigateur : les fois suivantes, l'outil fonctionne même sans Internet. Ce téléchargement ne concerne que le moteur, jamais vos fichiers.

L'IA sert uniquement à fabriquer l'outil. Elle ne voit jamais vos documents.

## Comment l'obtenir

1. Ouvrez Claude, ChatGPT ou un autre assistant dans une nouvelle conversation.
2. Copiez le prompt ci-dessous (bouton de copie en haut à droite du bloc), collez-le et envoyez-le.
3. Enregistrez sur votre ordinateur le fichier `images_vers_pdf.html` que l'assistant vous rend, puis ouvrez-le d'un double-clic. Ne l'utilisez pas dans la fenêtre d'aperçu de l'assistant : l'outil n'y fonctionne pas. Pour ce premier lancement, soyez connecté à Internet.
4. Faites un essai avec trois ou quatre images sans importance : une photo prise au téléphone, une capture d'écran, une image avec un fond transparent.
5. Si quelque chose ne va pas, décrivez le problème en français dans la même conversation (« la photo est couchée », « le bouton ne fait rien »). L'assistant corrigera.
6. Par prudence, vous pouvez demander à un assistant, dans une nouvelle conversation, de vérifier que le fichier n'envoie aucune donnée vers l'extérieur.

## Le prompt

```text
Tu vas me fabriquer un petit outil de bureau. Je suis avocat, je ne code pas : tu écris tout le code, et tu ne me demandes aucun choix technique. Les règles ci-dessous ont été testées : applique-les telles quelles, sans rien ajouter, retirer ni « améliorer ». Si une règle te semble impossible à respecter, dis-le-moi au lieu de la contourner.

=== 1. CE QUE JE VEUX ===

Une application nommée « Images → PDF », livrée dans un seul fichier nommé images_vers_pdf.html. Je l'ouvre d'un double-clic dans Chrome, Edge ou Firefox, sans rien installer et sans serveur.

Je veux le fichier, et seulement le fichier. Ne publie pas l'outil comme une application, une page ou un aperçu hébergé dans ton interface (artefact, Canvas, application publiée, lien de partage ou équivalent), même si cela te paraît plus pratique. Ne me propose pas non plus de le faire. Rends-moi le fichier à télécharger. Elle assemble plusieurs images en un seul PDF, une image par page, dans l'ordre que je choisis, en respectant si je le souhaite une taille de fichier maximale.

=== 2. CE QUE L'APPLICATION DOIT FAIRE ===

Ajouter des images
- Par glisser-déposer sur la zone prévue, ou en cliquant dessus pour ouvrir le sélecteur de fichiers (plusieurs fichiers à la fois).
- Formats acceptés : JPG, JPEG, PNG, BMP, TIF, TIFF, WEBP, GIF. Les autres fichiers sont ignorés avec un message.
- Un fichier déjà présent dans la liste (même nom, même taille, même date) n'est pas ajouté une seconde fois. Un message le signale.

Ordonner les images
- Chaque image apparaît sur une ligne avec son numéro de page, une vignette, son nom et son poids.
- Chaque ligne a trois boutons : monter, descendre, retirer.
- On peut aussi déplacer une ligne en la faisant glisser à la souris.
- Deux boutons sous la liste : « Trier par nom » (ordre alphabétique, en tenant compte des nombres : « 2 » avant « 10 ») et « Vider la liste ».

Choisir le nom du PDF
- Un champ « Nom du PDF », prérempli avec « sortie.pdf ». Si je n'écris pas « .pdf », il est ajouté. Les caractères interdits dans un nom de fichier (\ / : * ? " < > |) sont remplacés par « _ ».

Choisir la taille et la qualité (deux modes, un seul actif à la fois)
- Mode « Taille cible » (choisi par défaut) : je saisis une taille maximale en Mo (par défaut 5 ; minimum 0,1 ; maximum 500 ; par pas de 0,5 ; la virgule et le point sont acceptés). L'application cherche seule le meilleur réglage, selon la méthode décrite en partie 4.
- Mode « Réglage manuel » : je règle la qualité JPEG (de 10 à 100, par défaut 85) et l'échelle des images en pourcentage (de 10 à 100, par défaut 100). Chacun se règle avec un curseur et une case chiffrée, qui restent synchronisés. Une valeur hors limites est ramenée dans les limites.
- Les réglages du mode inactif sont grisés.

Créer le PDF
- Un grand bouton « Créer le PDF » lance la création. La barre de progression avance pendant le travail, et une ligne d'état dit ce qui se passe (« Lecture : photo1.jpg », « Essai 3 — échelle 90 %, qualité 80 »…).
- À la fin, un encadré affiche : le nom du fichier, sa taille (en Ko sous 1 Mo, sinon en Mo avec deux décimales), la qualité et l'échelle utilisées, et un bouton « Télécharger le PDF ».
- Si la taille cible n'a pas pu être atteinte, l'encadré l'indique : « La cible de X Mo n'a pas pu être atteinte : la version la plus légère possible a été produite. »
- Pendant la création, tous les boutons qui modifient la liste ou lancent une création sont désactivés.

Messages
- Tous les messages sont en français courant, sans jargon. Exemples : « Ajoutez au moins une image. », « Image illisible : scan3.png », « 2 fichiers ignorés : format non pris en charge. »
- Aucun message technique brut à l'écran. Les détails techniques vont uniquement dans la console du navigateur.

=== 3. À QUOI ELLE DOIT RESSEMBLER ===

Respecte exactement cette description : l'interface doit être la même quel que soit l'assistant qui la fabrique.

Style général
- Interface sobre, style cabinet d'avocats, entièrement en français.
- Police : celle du système (system-ui, puis -apple-system, « Segoe UI », Roboto, Arial, sans-serif). Aucune police téléchargée.
- Fond de page gris très clair #F4F4F5. Cartes blanches #FFFFFF, bordure 1 px #E4E4E7, coins arrondis de 12 px, ombre très légère, marge intérieure de 20 px.
- Texte principal #18181B, texte secondaire #71717A. Taille du texte : 15 px ; titres de cartes : 17 px en gras ; petits textes : 13 px, jamais moins.
- Une seule couleur d'accent : le rouge d'un tampon encreur, #C8102E (#A50D26 au survol). Fond rouge très pâle pour les éléments sélectionnés : #FEF2F2.
- Couleurs d'état, uniquement pour les petits voyants et les messages : vert #16A34A (prêt, succès), orange #D97706 (en cours, avertissement), rouge #C8102E (erreur).
- Boutons : hauteur minimale de 44 px, coins arrondis de 10 px. Bouton principal : fond rouge, texte blanc, en gras. Boutons secondaires : fond blanc, bordure #E4E4E7, texte #18181B ; bordure rouge au survol. Bouton désactivé : à moitié transparent.

Bandeau du haut (blanc, sur toute la largeur, fine bordure grise en bas, 16 px de hauteur intérieure en haut et en bas)
- À gauche, le nom « IMAGES → PDF » dessiné comme un coup de tampon : lettres capitales rouges en gras, 26 px, espacement de 2 px entre les lettres, entourées d'un double cadre rouge (bordure double de 4 px, coins arrondis de 6 px), le tout légèrement penché (−3 degrés).
- À sa droite, en texte secondaire : « Assemblez vos images en un seul PDF, à la taille voulue. »
- À droite du bandeau, deux pastilles grises (fond #F4F4F5, coins très arrondis, texte 13 px) :
  1. un petit cadenas dessiné, suivi de « Traitement local, aucun fichier envoyé » ;
  2. un voyant rond de 8 px suivi de l'état du moteur : orange « Moteur en préparation… », vert « Moteur prêt », rouge « Moteur indisponible ».
- Sur petit écran, les pastilles passent sous le titre.

Disposition (contenu centré, largeur maximale 1200 px, marges de 24 px, 20 px entre les cartes)
- Sur grand écran (1024 px de large et plus), deux colonnes :
  - à gauche, une colonne de 360 px nommée « Réglages », qui reste visible quand on fait défiler la page. Elle contient deux cartes : « Nom du PDF », puis « Taille et qualité » ;
  - à droite, une colonne qui prend le reste de la largeur. Elle contient deux cartes : « Images », puis « Création du PDF ».
- Sur écran plus étroit, une seule colonne, dans cet ordre : « Images », « Nom du PDF », « Taille et qualité », « Création du PDF ».

Carte « Images »
- Titre « Images », suivi en texte secondaire du nombre d'images et du poids total (« 4 images · 3,2 Mo »).
- Zone de dépôt : bordure en pointillés de 2 px #D4D4D8, coins de 12 px, 28 px de marge intérieure, texte centré : « Déposez vos images ici » en gras, puis « ou cliquez pour les choisir », puis en petit « JPG, PNG, BMP, TIFF, WEBP, GIF ». Quand on survole la zone avec des fichiers : bordure rouge et fond #FEF2F2.
- Liste vide : texte secondaire centré « Aucune image pour l'instant. »
- Chaque ligne : bordure #E4E4E7, coins de 10 px, 8 px de marge intérieure, 6 px entre les lignes. De gauche à droite : le numéro de page (petit, gris, aligné à droite), une vignette de 64 × 48 px recadrée, le nom du fichier (coupé avec « … » s'il est trop long) avec son poids en dessous en petit gris, puis les boutons ↑, ↓ et × (carrés de 36 px, sans bordure, gris, rouges au survol). Pendant un glisser-déplacer, la ligne déplacée devient pâle et un trait rouge montre où elle va tomber.
- Au-delà de 8 lignes, la liste défile à l'intérieur de la carte.
- Sous la liste : boutons secondaires « Trier par nom » et « Vider la liste ».

Carte « Nom du PDF »
- Un champ de saisie pleine largeur, hauteur 44 px, texte 16 px, fond #F4F4F5, bordure #E4E4E7, coins de 10 px.

Carte « Taille et qualité »
- Deux blocs cliquables, l'un sous l'autre, chacun avec un bouton rond à gauche. Le bloc choisi a une bordure rouge et un fond #FEF2F2.
- Bloc 1 : « Taille cible » en gras, puis en petit gris « Qualité et dimensions ajustées automatiquement », puis le champ chiffré suivi de « Mo ».
- Bloc 2 : « Réglage manuel » en gras, puis « Qualité JPEG » (curseur + case chiffrée de 80 px) et « Échelle (%) » (curseur + case chiffrée de 80 px). Les curseurs sont rouges.

Carte « Création du PDF »
- Le bouton principal « Créer le PDF », sur toute la largeur, hauteur 52 px. Il affiche « Conversion en cours… » pendant le travail.
- Dessous, une barre de progression rouge de 8 px de haut, puis la ligne d'état en texte secondaire.
- L'encadré de résultat (fond #F4F4F5, coins de 10 px) présente sur deux colonnes les intitulés en gris (Fichier, Taille, Qualité, Échelle) et les valeurs en gras. Dessous, l'éventuel avertissement en orange, puis le bouton « Télécharger le PDF » (bouton secondaire à bordure rouge et texte rouge, pleine largeur).

Pied de page (texte 13 px, gris, centré)
- « Après le premier lancement, le moteur Python est conservé dans ce navigateur. » suivi d'un lien-bouton souligné « Vider le cache Python ».

Écran d'attente au démarrage
- Tant que le moteur n'est pas prêt, un voile blanc (opacité 95 %) couvre la page. Au centre, une carte de 420 px de large au maximum, avec le titre-tampon en plus petit, puis quatre étapes, chacune précédée d'un rond qui devient une coche verte une fois faite :
  1. « Préparation du moteur » ;
  2. « Téléchargement de Python (premier lancement uniquement) », avec le nombre de Mo déjà reçus ; si tout vient du cache, cette étape affiche « Lu depuis le cache » ;
  3. « Chargement de la bibliothèque d'images » ;
  4. « Prêt ».
- Sous les étapes, une barre de progression rouge.
- Le voile disparaît en fondu quand le moteur est prêt.
- En cas d'échec, la carte affiche en clair : « Impossible de préparer le moteur. Au premier lancement, l'outil doit pouvoir télécharger Python (environ 14 Mo) : vérifiez votre connexion, ou un bloqueur de publicités ou un pare-feu qui filtrerait le site cdn.jsdelivr.net. » et un bouton « Réessayer », qui recharge la page.

Notifications
- Les messages d'information et d'erreur apparaissent en haut à droite, en petites cartes blanches de 360 px de large au maximum, avec un liseré coloré de 4 px à gauche (vert succès, orange avertissement, rouge erreur, gris information) et une croix pour les fermer. Elles disparaissent seules au bout de 5 secondes (8 secondes pour les erreurs).

Accessibilité
- Tout doit pouvoir se faire au clavier : la zone de dépôt s'ouvre avec Entrée ou Espace, les boutons ↑ ↓ × sont atteignables avec Tab, et l'élément actif est entouré d'un contour rouge bien visible.
- Chaque bouton à icône a un intitulé lisible par un lecteur d'écran (« Monter photo1.jpg », « Retirer photo1.jpg »). Les notifications et le résultat sont annoncés aux lecteurs d'écran.
- Les animations sont supprimées si l'ordinateur demande moins d'animations.

=== 4. CHOIX TECHNIQUES IMPOSÉS ===

Cette partie est écrite pour toi, l'assistant : applique-la à la lettre.

Fichier et ressources
- Un seul fichier HTML autonome. Toute la mise en forme est écrite dans le fichier : pas de Tailwind, pas de police, pas d'icône ni de bibliothèque téléchargée.
- Une seule ressource extérieure est autorisée : Pyodide version 314.0.8, à l'adresse exacte https://cdn.jsdelivr.net/pyodide/v314.0.8/full/ . La bibliothèque Pillow est celle fournie avec Pyodide : charge-la avec loadPackage("pillow"), pas avec micropip.
- Ajoute en tête du fichier cette règle de sécurité, mot pour mot, dans une balise meta http-equiv="Content-Security-Policy" :
  default-src 'none'; script-src 'unsafe-inline' 'wasm-unsafe-eval' blob: https://cdn.jsdelivr.net; worker-src blob:; connect-src https://cdn.jsdelivr.net; img-src blob: data:; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'
  Elle interdit toute connexion autre que le téléchargement de Pyodide. Elle a été testée avec la méthode de chargement ci-dessous : ne la modifie pas.

Partage du travail
- Tout le traitement des images est écrit en Python et tourne dans le navigateur grâce à Pyodide, avec Pillow uniquement. Le JavaScript ne s'occupe que de l'interface et du chargement.
- Le moteur Python tourne dans un « worker » (un travailleur en arrière-plan), fabriqué à partir d'un texte contenu dans le fichier lui-même (Blob), pour que l'écran ne se fige jamais. Si le worker ne peut pas démarrer, recommence le même chargement directement dans la page.
- Les images sont lues en mémoire et transmises au moteur. Les fichiers d'origine ne sont jamais modifiés. Le PDF est fabriqué en mémoire, puis proposé au téléchargement par un lien vers un Blob.

Téléchargement unique de Pyodide, puis cache (point essentiel)
- Au premier lancement, chaque fichier dont Pyodide a besoin est téléchargé depuis l'adresse de Pyodide, puis enregistré dans la base de données locale du navigateur (IndexedDB), dans une base nommée « images-vers-pdf-pyodide », une table nommée « files », sous forme de Blob, avec pour clé l'adresse complète du fichier.
- Aux lancements suivants, ces fichiers sont lus dans cette base, sans aucun accès au réseau.
- Pour cela, dans le contexte où tourne le moteur (worker ou page), remplace la fonction fetch par une version qui, pour toute adresse commençant par l'adresse de Pyodide : cherche d'abord dans la base ; sinon télécharge le fichier en lisant le flux par morceaux (pour compter les Mo reçus et les afficher), l'enregistre, puis le rend sous forme de Response avec le bon type (application/wasm pour .wasm, text/javascript pour .js et .mjs, application/json pour .json, application/octet-stream sinon). Les autres adresses passent par le fetch d'origine.
- Si un même fichier est demandé deux fois en même temps, il n'est téléchargé qu'une fois.
- Charge pyodide.js lui-même depuis le cache : récupère-le par cette fonction, crée une adresse locale (URL.createObjectURL) et charge-la avec importScripts dans le worker, ou par une balise script dans la page. N'appelle jamais importScripts directement sur l'adresse du CDN.
- Récupère de la même façon pyodide.asm.mjs, importe-le avec import() depuis une adresse locale, et transmets son export par défaut à loadPyodide avec l'option createPyodideModule, en plus de l'option indexURL égale à l'adresse de Pyodide. Sans cela, Pyodide retéléchargerait ce fichier en contournant le cache.
- Si la base de données est indisponible (navigation privée, par exemple), l'outil fonctionne quand même en téléchargeant à chaque fois, sans message d'erreur.
- Au démarrage, demande au navigateur de conserver ces données (navigator.storage.persist), sans bloquer si c'est refusé.
- Le lien « Vider le cache Python » supprime la base. Il affiche « Cache vidé : Python sera retéléchargé au prochain lancement. », ou « Le cache sera vidé à la fermeture de cette page. » si la base est encore ouverte.
- N'utilise pas de « service worker » : ils ne fonctionnent pas quand le fichier est ouvert d'un double-clic.

Préparation des images (en Python, avec Pillow)
- Chaque image est décodée une seule fois.
- Redresse les photos selon leur orientation enregistrée par l'appareil (ImageOps.exif_transpose).
- Une image avec transparence est posée sur un fond blanc. Toute image est convertie en couleurs RGB. Pour un GIF animé, seule la première image est utilisée.
- Une échelle inférieure à 100 % réduit largeur et hauteur dans la même proportion (au moins 1 pixel), avec le filtre LANCZOS.
- Le PDF est écrit avec Pillow (format PDF, save_all=True, append_images pour les pages suivantes, resolution=100.0). La qualité JPEG est donnée directement à cette écriture (quality=…, optimize=True) : une seule compression, sans passer par un JPEG intermédiaire.

Méthode de la taille cible
- Échelles essayées, dans l'ordre : 100, 90, 80, 70, 60, 50, 40, 30 %.
- Qualités possibles, de la meilleure à la plus faible : 95, 90, 85, 80, 75, 70, 65, 60, 55, 50, 45, 40, 35, 30.
- Pour chaque échelle : essaie d'abord la qualité 95. Si le PDF tient sous la cible, garde-le. Sinon, cherche par dichotomie (en coupant la liste en deux à chaque essai) la meilleure qualité qui tient. Ne refais jamais deux fois le même essai.
- Garde, parmi tous les essais qui tiennent sous la cible, le PDF le plus lourd : c'est celui de meilleure qualité. Arrête de descendre en échelle dès que la qualité 95 d'une échelle donne un PDF plus léger que le meilleur déjà trouvé.
- Si aucun essai ne tient, produis le PDF le plus léger obtenu et signale que la cible n'a pas été atteinte.
- 1 Mo = 1 048 576 octets.

=== 5. PIÈGES DÉJÀ RENCONTRÉS, À ÉVITER ===

- Pillow recompresse les images en qualité 75 dans le PDF si on ne lui donne pas la qualité au moment de l'écriture : le réglage de qualité serait alors ignoré.
- Sans redressement, les photos prises au téléphone apparaissent couchées.
- Sans fond blanc, les zones transparentes deviennent noires.
- Ouvert dans la fenêtre d'aperçu d'un assistant d'IA ou dans une application hébergée par lui, l'outil ne peut pas télécharger Python. Il affiche alors « Failed to execute 'importScripts' on 'WorkerGlobalScope' », et le téléchargement du PDF est bloqué. Solution : livrer le fichier à télécharger, jamais un aperçu ou une application hébergée (voir partie 1). L'utilisateur l'enregistre sur son ordinateur et l'ouvre d'un double-clic.
- Sur certains ordinateurs (proxy, antivirus, réseau d'entreprise), le chargement direct de pyodide.js dans le worker échoue avec ce même message. C'est pourquoi le chargement doit passer par le cache, puis par une adresse locale (voir partie 4).
- Le fichier .wasm doit être rendu avec le type application/wasm, sinon le moteur ne démarre pas.
- L'outil doit fonctionner ouvert d'un double-clic (adresse file://), sans serveur.
- La règle de sécurité ne doit bloquer ni le worker, ni les adresses locales (blob:), ni le moteur (wasm), ni le téléchargement depuis cdn.jsdelivr.net.
- Un fichier lâché à côté de la zone de dépôt ne doit pas être ouvert par le navigateur à la place de l'application : il est ajouté à la liste.
- L'écran ne doit jamais se figer. La progression avance essai par essai.
- Les vignettes et le PDF utilisent des adresses locales temporaires : libère-les quand une image est retirée ou qu'un nouveau PDF les remplace.
- Une erreur Python ne doit jamais s'afficher telle quelle : montre une phrase simple, et mets le détail dans la console.
- Si une image est illisible, le message donne son nom.

=== 6. CE QUE TU ME RENDS ===

- Le fichier images_vers_pdf.html complet, en un seul bloc, prêt à être ouvert d'un double-clic. Vérifie qu'il se termine bien par </html>.
- Si tu peux exécuter du code, teste d'abord la partie Python avec une photo, une photo pivotée par son orientation enregistrée, une image PNG transparente et une taille cible.
- Ajoute ensuite, en quelques lignes simples et sans jargon, ce que tu as vérifié et ce que tu n'as pas pu vérifier. Ne m'explique pas le code et ne justifie pas tes choix techniques.
```

## Précautions

- Faites vos premiers essais avec des images sans importance.
- Vérifiez le PDF obtenu avant de l'envoyer : ordre des pages, lisibilité, taille.
- Une taille cible très basse rend les images floues : l'outil vous prévient s'il n'a pas pu l'atteindre.
- L'outil est fourni tel quel, sans garantie.
