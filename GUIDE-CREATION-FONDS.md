# Créer un fond animé : le guide

Il suffit d'**une seule image**. Le logiciel la met à la taille de l'écran, l'enregistre dans son dossier `fonds`, puis ajoute trois jauges en temps réel (processeur, carte graphique, mémoire) et anime ce qui s'y prête.

## Le plus simple : demander à une IA le fond ET ses animations

1. Dans les **Réglages**, cliquez sur **Copier le kit pour IA** (le bandeau « Créer votre propre fond avec une IA », en bas à gauche).
2. Collez-le dans ChatGPT, Claude ou Gemini, puis donnez votre idée (« le rugby », « une forêt enchantée »…) ou joignez votre propre image. Le kit indique aussi à l'IA la taille de votre écran, pour une image nette, même sur un écran très large.
3. L'IA avance en quatre étapes, une par message, et attend votre accord à chaque fois : elle regarde d'abord votre image et son univers, puis vous propose trois idées complètes, avec un cadre qui va avec (écorce et feuilles pour la nature, traits d'encre et énergie pour un manga, métal et circuits pour la technologie) ; elle montre l'image seule ; elle dessine le cadre et règle les fenêtres ; enfin elle livre le `.zip`. Répondez simplement « 2 », « mélange 1 et 3 » ou « choisis pour moi ».
4. Dans les **Réglages**, cliquez sur **Ajouter un fond** : choisissez le `.zip`, ou les fichiers ensemble (Ctrl + clic).
5. Le logiciel contrôle tout. S'il trouve un défaut (fenêtres qui se chevauchent, animation illisible ou trop lourde, cadre manquant…), le fond s'affiche quand même et un bandeau orange apparaît : cliquez sur **Copier la correction**, collez-la dans la même discussion avec l'IA, copiez sa réponse, puis cliquez sur **Coller la réponse**. Le thème se corrige aussitôt, et les fenêtres que vous avez déplacées restent à leur place. Si l'IA refait le cadre, ajoutez simplement la nouvelle image avec **Ajouter un fond**.

## Avec une image seule, en 3 étapes

1. **Créez l'image** avec un générateur (ChatGPT, Midjourney, Firefly, Leonardo…) grâce aux prompts ci-dessous.
2. Ouvrez les **Réglages**, cliquez sur **Ajouter un fond** et choisissez l'image.
3. **Placez les jauges** : glissez les cercles sur l'aperçu, la molette change leur taille. Ce qu'elles mesurent (processeur, carte graphique, mémoire) est fixé par le fond. Cliquez ensuite sur **Enregistrer**.

## La fenêtre de réglages

| Zone | Ce qu'on y fait |
|---|---|
| Grand aperçu | Votre écran en petit : le fond, ses fenêtres et la barre. Glissez les cercles pour placer les jauges, molette pour leur taille |
| Fond d'écran, Barre | Les deux boutons du haut. Cliquez sur le nom pour régler, sur l'interrupteur pour allumer ou éteindre. Allumez l'un, l'autre ou les deux, puis **Enregistrer** : le choix est gardé au prochain démarrage |
| Écran 1, Écran 2… | Apparaît quand plusieurs écrans sont branchés : chacun a son thème, ses fenêtres et sa barre |
| Disposer en plein écran | Ouvre l'éditeur sur tout l'écran (aussi en cliquant sur l'aperçu) |
| Barre des tâches animée | Dit comment la barre est réglée ; **Régler la barre** ouvre son onglet |
| Voir sur le bureau | Réduit toutes les fenêtres |
| Vos fonds | Cliquez pour choisir ; survolez puis la **corbeille** pour supprimer (le dossier part dans la corbeille de Windows, récupérable) |
| Effets et fluidité | Force des animations, images par seconde au calme et en charge |
| Jauges et valeurs | Affiche ou cache les cercles et leurs pourcentages |
| Tableau de bord | Allume les fenêtres d'informations ; le bouton **Choisir et placer les fenêtres** ouvre l'éditeur |
| Contours Stardock Fences, Contours PecoFence | Liseré lumineux autour de vos groupes d'icônes. Deux options séparées, éteintes au départ : allumer l'une éteint l'autre, et chacune est grisée si son logiciel n'est pas là |
| Pause sur batterie, Lancer avec Windows | Économie d'énergie (affichée seulement sur un PC avec batterie) et démarrage automatique |
| Enregistrer | Applique tout, le fond et la barre |
| Tout arrêter | Arrête le fond et la barre ; Windows retrouve sa barre |

**Où sont rangés vos thèmes ?** Par défaut, dans le dossier de DragonPulse. Le bouton **Dossier des fonds**, à droite de l'aperçu, permet d'en choisir un autre : vos thèmes et leurs réglages y sont copiés, et les originaux restent en secours.

**Et la langue ?** DragonPulse suit celle de Windows : français, espagnol, ou anglais pour les autres.

La fenêtre s'agrandit, se réduit et passe en plein écran : tout suit sa taille.

## Le tableau de bord et l'éditeur plein écran

Le tableau de bord ajoute des **fenêtres d'informations** en verre sombre par-dessus le fond : horloge, processeur, carte graphique, mémoire, températures et ventilateurs, réseau, disques, système, consommation du fond lui-même. Chaque fond en a une base ; un fond créé par IA peut avoir les siennes.

Dans l'éditeur :
- le **volet de droite** liste toutes les fenêtres : un interrupteur pour chacune (gardez seulement ce qui vous intéresse, par exemple la carte graphique et la mémoire) ;
- **Ranger les fenêtres** : trois boutons les alignent d'un clic **à gauche**, des **2 côtés** ou **à droite** (« Annuler » revient en arrière). Si vous utilisez Fences ou PecoFence, les fenêtres se placent **autour de vos cadres**, et toujours à côté de la barre ;
- vos cadres apparaissent en **blanc**, et en **rouge** quand une fenêtre recouvre le titre de l'un d'eux ;
- **glissez** une fenêtre pour la déplacer, **tirez un de ses quatre angles** pour la taille ;
- des **traits bleus** apparaissent quand un bord ou un milieu s'aligne sur une autre fenêtre ou sur le centre de l'écran : la fenêtre s'y colle ;
- **Enregistrer** garde la disposition, **Annuler** (ou Échap) revient à l'état d'avant.

Coût : environ 1 % d'un cœur du processeur pour 8 à 9 fenêtres.

**Chaque thème habille ses fenêtres.** Un fond créé avec l'IA peut choisir l'allure de ses fenêtres et du contour des Fences : néon pour un thème cyberpunk, verre doux, simple filet, texte seul, ou un **vrai cadre dessiné** (branches et feuilles pour la nature, pierre gravée, or ancien…), une police assortie (moderne, élégante, manuscrite…), et l'allure des graphiques : petits carrés, formes lisses et fluides, ou mémoire remplie d'eau qui ondule (exemple : **Abysses**). Demandez-le simplement à l'IA en décrivant votre thème : le kit lui explique comment faire. Exemple fourni : **Forêt enchantée**.

**La barre suit aussi.** La barre des tâches animée fait partie de DragonPulse Ryujin : elle prend toute seule les couleurs et le cadre de vos thèmes, y compris ceux créés avec le kit. Dans l'onglet **Barre**, choisissez **Ajoutée** (en plus de celle de Windows) ou **Remplace**, puis son côté. Si elle couvre des fenêtres d'informations, **Dégager les fenêtres** les range à côté. Sous **Contenu**, choisissez ce qu'elle montre, par exemple les mesures du PC et les températures du processeur et de la carte graphique. Laissez l'habit sur « Comme le fond » pour qu'elle change en même temps que le fond, ou choisissez un thème précis. Vos programmes épinglés dans Windows y sont dès le départ : glissez-en un autre sur la barre pour l'ajouter, clic droit pour le retirer.

**Elle change sous vos yeux.** La vraie barre suit chaque réglage. Rien n'est gardé avant **Enregistrer** : fermez la fenêtre, et elle redevient comme avant.

**Une barre par écran.** Dans l'onglet **Barre**, choisissez **Écran 2** : **Comme l'écran 1**, **Éteinte**, ou ses propres réglages. Les raccourcis restent les mêmes partout.

**Une partie seulement.** À côté de l'aperçu, choisissez ce que montre la barre de cet écran : **Tout**, **Programmes**, ou **Mesures et heure**. Par exemple tout sur l'écran 1, et seulement les mesures, les petits boutons et l'heure sur l'écran 2.

**Avec des cadres sur le bureau.** Ceux de PecoFence se placent tout seuls à côté de la barre. Pour Stardock Fences, l'onglet **Barre** vous dit quel cadre est couvert : enregistrez, puis glissez-le vers le haut.

## Le format idéal (le plus léger)

| Point | Conseil |
|---|---|
| Proportions | **16:10** (2560 × 1600) pour un écran de PC portable récent, **16:9** (2560 × 1440 ou 3840 × 2160) pour un écran classique |
| Taille | Inutile de dépasser la taille de l'écran : le logiciel réduit l'image tout seul et ne garde pas un pixel de trop |
| Fichier | JPEG, PNG ou WebP. Le logiciel l'enregistre en JPEG, le format le plus léger |
| Une seule image | Toujours une seule image pour tout l'écran : rien à assembler |

## Ce qui rend un fond beau ET économe

Le logiciel ne recalcule **que les parties qui bougent**. Une image bien pensée consomme donc moins.

- **Un fond sombre** (noir, bleu nuit, anthracite). Les jauges ressortent, et les zones sombres et calmes ne coûtent rien.
- **Des touches de couleurs vives et lumineuses** : néons, lueurs, yeux brillants, cristaux, braises. Elles « respirent » et ondulent avec l'activité du PC. Gardez-les en **touches**, entre 10 et 30 % de l'image : une image vive partout ferait travailler la puce graphique en permanence.
- **Des flammes rouge-orangé** : elles ondulent toutes seules, et plus vite quand le PC travaille.
- **Trois emplacements calmes et sombres** pour les jauges : un cercle vide, un cadran, un halo, un ciel. Prévoyez aussi un peu d'espace au-dessus de chacun pour les valeurs (« 42 % »).
- **Le bas de l'image** reste assez simple : la barre des tâches de Windows le recouvre.

À éviter : un fond blanc ou très clair, des dégradés vifs sur toute l'image, du texte écrit dans l'image.

## Les prompts prêts à copier

Remplacez ce qui est entre crochets. La première ligne fixe le format, inutile de la modifier.

### Le modèle de base (ChatGPT, Firefly, Leonardo…)

```
Fond d'écran de bureau, format paysage 16:10, très haute définition.
Sujet : [VOTRE SUJET, ex. un samouraï cybernétique de dos face à une ville].
Ambiance très sombre : fond noir profond ou bleu nuit, beaucoup d'espace calme.
Quelques touches de lumière vive et saturée [COULEUR, ex. cyan et orange] : néons, lueurs, reflets, braises.
Prévoir trois emplacements circulaires sombres et dégagés, répartis à gauche, au centre et à droite, à mi-hauteur,
comme des cadrans holographiques vides, avec de la place au-dessus de chacun.
Bas de l'image simple et sombre. Pas de texte, pas de logo, pas de cadre, style illustration détaillée.
```

### Version anglaise (Midjourney et la plupart des générateurs)

```
dark desktop wallpaper, [YOUR SUBJECT], deep black and midnight blue background, lots of calm negative space,
small accents of vivid glowing [COLOR] light, neon glow, embers, three empty dark circular holographic dials
spread left, center and right at mid height with free space above each, simple dark bottom area,
no text, no logo, highly detailed illustration --ar 16:10 --style raw
```

### Quatre idées prêtes à l'emploi

**Ville néon**
```
Fond d'écran 16:10 très sombre : une ville futuriste la nuit vue d'un toit, pluie fine, ciel noir.
Touches de néons cyan et magenta sur quelques enseignes. Trois cadrans holographiques circulaires vides
flottent dans le ciel, à gauche, au centre et à droite. Bas de l'image sombre. Pas de texte.
```

**Dragon de feu**
```
Fond d'écran 16:10 très sombre : un dragon noir endormi dans une caverne obscure, quelques flammes
rouge-orangé et braises qui s'échappent. Trois anneaux de runes dorées éteints, à gauche, au centre et à droite,
à mi-hauteur. Fond noir profond, pas de texte.
```

**Espace**
```
Fond d'écran 16:10 : l'espace profond, noir, une nébuleuse discrète violette et bleue sur un côté,
quelques étoiles brillantes. Trois anneaux planétaires fins et sombres répartis à gauche, au centre et à droite.
Beaucoup de noir, pas de texte.
```

**Salle de pilotage**
```
Fond d'écran 16:10 : le poste de pilotage d'un vaisseau, plongé dans la pénombre, vue large.
Trois grands écrans ronds éteints à gauche, au centre et à droite, quelques voyants orange et cyan.
Ambiance très sombre, pas de texte.
```

## Droits des images

N'utilisez que des images que vous avez le droit d'utiliser. Pour un usage personnel, tout va bien. Pour **vendre** ou **diffuser** un fond, pas de personnages ni de marques sous licence (mangas, films, jeux) : créez vos propres univers.

## Pour aller plus loin

Chaque fond est un dossier dans `fonds` :

- `fond.jpg` : l'image ;
- `fond.ini` : le titre, les jauges, leurs couleurs et leurs lueurs, les fenêtres du tableau de bord ; il se modifie avec le Bloc-notes ;
- `effets.hlsl` : les effets animés ;
- `perso.ini` : vos réglages, écrits par la fenêtre de réglages.

Dans `fond.ini`, `jauges = non` retire les cercles (thème tableau de bord pur). La ligne `occultation = oui` fait passer les parties claires de l'image **devant** les jauges, comme un personnage devant un cadran.
