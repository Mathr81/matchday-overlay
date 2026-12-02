# Journal de conception — matchday-overlay

Trace de tout ce qui est demandé, proposé et décidé pendant la conception. La spec finale sera écrite dans `docs/superpowers/specs/` une fois le design validé ; ce journal garde l'historique et les raisons.

## Le besoin (résumé du cahier des charges, 8 octobre 2026)

Habillage de score de niveau TV pour le live YouTube (et TikTok) du match de foot profs contre élèves organisé avec le BDT, réutilisable pour d'autres sports.

- Régie : 4 à 6 iPhones en SRT, drone DJI Mini 3 en RTMP via MediaMTX, PC Windows (Legion 5, i5-11400H, RTX 3060) avec vMix, OBS en secours, WiFi dédié avec Internet.
- Priorités : qualité visuelle et animations, plusieurs thèmes interchangeables en direct, tout configurable sans code, page de contrôle mobile à une main avec protection et correction rapide, aucune perte de score ou de chrono au rechargement ou au redémarrage.
- Scénarios : avant-match et compositions, buts (buteur, passeur, csc, refusé), penalty, cartons, remplacements, arrêts de jeu et temps additionnel, mi-temps, fin de match avec résumé, prolongations, séance de tirs au but complète, bandeaux libres, masquage du score.
- Aussi : déclenchements vMix, version 9:16 pensée pour le vertical, mode simulation d'un match complet, README.
- Méthode demandée : architecture + recommandation vMix + maquettes d'abord, validation, puis étapes testables.

## Réponses obtenues

| Question | Réponse |
|---|---|
| Échéance | Plus de 6 semaines : périmètre complet, temps pour le polish |
| Édition vMix | Essai 60 jours ou inconnue : le replay doit rester optionnel |
| Qui pilote | Pas encore décidé, seul ou à deux : tous les appareils connectés sont synchronisés, sans rôles imposés |

## Logos et identité

Copiés depuis `OneDrive/Terminale/BDT/Logos` vers `assets/logos/`.

- Élèves : blason tigre « T Barral 2027 », blanc sur orange `#EF5407`. `logo-no-background.svg` (blanc, fond transparent) est la version à utiliser dans les overlays.
- Profs : logo de l'établissement (trois arbres), bleu pétrole `#1E3F4E` et gris-bleu `#A9B8BF`. Il est sombre, donc toujours posé sur une pastille claire.

## Directions visuelles proposées

Maquette animée : `docs/maquettes/01-directions-visuelles.html` (s'ouvre directement dans un navigateur).

- **A — Régie** : barre sombre compacte en haut à gauche, liseré de couleur par équipe, Barlow Condensed, révélations par volet.
- **B — Tigre** : blocs inclinés orange et noir, rayures, Anton, entrées avec rebond.
- **C — Clair** : pastille blanche centrée, logos ronds, Sora, apparitions douces avec flou.

Retour du 8 octobre : les trois plaisent et seront des thèmes, **B (Tigre) est le préféré**, mais le niveau de la première maquette est jugé trop générique (« AI slop »). Exigence : un vrai travail de motion design.

### Deuxième passe : étude de mouvement du thème Tigre

Maquette : `docs/maquettes/02-tigre-mouvement.html`. Vraie scène 1920×1080 pilotée par des timelines GSAP, avec boutons par séquence, enchaînement complet et ralenti.

- **Motif** : le coup de griffe, tiré du blason. Trois traits inclinés à 14°, repris partout (fin de bandeau, séparateur de score, cases de tirs au but, bandes du plein écran).
- **Typo** : Anybody, police à largeur variable. Les mots s'étirent de très étroit à très large en arrivant.
- **Palette** : orange `#EF5407`, noir `#0A0A0A`, blanc cassé `#F3EEE4`, pétrole `#1E3F4E` pour les profs.
- **Séquences maquettées** : entrée et sortie du score, but (plein écran puis bandeau, score qui roule), carton jaune, deuxième jaune qui se retourne en rouge, remplacement (sortant barré), séance de tirs au but avec mort subite et annonce du vainqueur.
- **Hiérarchie** : seuls le but et la victoire prennent le plein écran ; cartons et remplacements restent en bas à gauche.

Les thèmes A et C seront retravaillés au même niveau une fois celui-ci validé.

Choix : **deuxième passe validée le 8 octobre.** Spec écrite dans `docs/superpowers/specs/2026-10-08-matchday-overlay-design.md`.

## Architecture proposée

Choix : **validée le 8 octobre.**

- **Un seul programme Node.js** (TypeScript) sur le PC de régie : il sert les pages et tient l'état du match. Pas de base de données, pas de cloud.
- **Pages** construites avec Svelte 5 et Vite ; animations avec GSAP (timelines), polices embarquées localement pour ne pas dépendre d'Internet.
  - `/overlay/16x9` et `/overlay/9x16` : fond transparent, à charger dans vMix ou OBS.
  - `/control` : page mobile de pilotage.
  - `/admin` : configuration (équipes, joueurs, couleurs, logos, format de match, thème, déclencheurs vMix).
  - `/simulation` : rejoue un match complet jusqu'aux tirs au but.
- **État = journal d'événements.** Le match est une liste d'événements horodatés (coup d'envoi, but, carton…) ; le score et les stats sont recalculés à partir de cette liste. Corriger une erreur revient à annuler ou modifier un événement, et tout se recalcule. Chaque événement est écrit sur disque immédiatement.
- **Chrono sans tic-tac côté serveur.** On enregistre « démarré à telle heure, avec tant de temps déjà écoulé » ; chaque écran calcule l'affichage à partir de l'heure du serveur. Un rechargement ou un redémarrage retrouve donc le chrono exact.
- **Temps réel par WebSocket.** À chaque changement le serveur renvoie l'état complet (il est petit) avec un numéro de révision ; reconnexion automatique ; les commandes du téléphone portent un identifiant pour qu'un double envoi ne compte pas deux buts.
- **Affichage en deux couches.** Les éléments permanents (score, chrono) et une file de « moments » (but, carton, remplacement…) qui s'enchaînent sans se chevaucher.
- **Thèmes.** Un thème est un dossier de composants plus des réglages ; couleurs, logos, polices et textes viennent de la configuration. Changement en direct avec sortie puis entrée animées.
- **Autres sports.** Un « profil de sport » décrit périodes, sens du chrono, types d'événements et valeur des points. Seul le foot est construit maintenant.
- **Protection.** Code PIN pour le contrôle et l'admin ; les overlays sont en lecture seule.

## vMix et Companion

Recommandation : **combinaison, avec l'intégration directe comme base.** Choix : **validée le 8 octobre.**

- L'app appelle elle-même l'API HTTP de vMix (même PC) quand un événement de match arrive. Une table de déclencheurs configurable associe un événement à des fonctions vMix, chaque ligne activable séparément, avec un interrupteur général et un bouton de test. Un échec vMix n'empêche jamais l'overlay de s'afficher.
- Companion reste facultatif, pour les boutons manuels de la régie (plans, replay) : son module vMix le fait déjà très bien, inutile de le refaire. L'app expose aussi des adresses HTTP simples pour que Companion ou un Stream Deck puisse lancer des actions de l'app.
- Pourquoi pas Companion seul : il ne sait pas qu'un but vient d'être saisi sur le téléphone, il faudrait appuyer une deuxième fois en régie, et c'est un programme de plus à surveiller en direct.
- Prudence : par défaut seuls les stingers et effets sont automatisés, pas les changements de plan à l'antenne. Le replay dépend de l'édition vMix (4K ou Pro) et reste optionnel.

## Situations supplémentaires proposées

Compte à rebours avant le coup d'envoi, pause fraîcheur, but en cours de vérification, homme du match, stats en direct (tirs, corners, fautes), écran « de retour dans un instant », bandeau avec QR code (cagnotte, réseaux du BDT), rappel du score à la reprise.

## Points ouverts

- Comment produire le flux vertical TikTok en même temps que le 16:9 (vMix n'a qu'un format de sortie par instance) : à étudier avant l'étape 9:16.
- L'essai vMix de 60 jours doit couvrir le jour du match.

## Réalisation

Demande du 8 octobre : pas de plan d'implémentation détaillé ni de sous-agents, coder directement, étape par étape.

### Étape 1 — socle (faite le 8 octobre)

- Serveur Node (Fastify + WebSocket), journal `data/match.jsonl` écrit sur disque à chaque action, état recalculé à partir du journal, chrono sans tic-tac côté serveur.
- Overlay `/overlay/16x9` avec le score du thème Tigre : entrée et sortie animées, score qui roule, étiquette de temps additionnel.
- Contrôle minimal `/control` : coup d'envoi, pause, fin de période, buts, annulation du dernier but, temps additionnel, masquer le score, nouveau match.
- Vérifié : 19 tests automatiques ; mise à jour en direct de l'overlay ; serveur tué brutalement puis relancé, score et chrono retrouvés et overlay reconnecté tout seul.
- Pas encore vérifié : le rendu dans vMix et dans OBS (à faire sur le PC de régie).
- Reporté à l'étape 3 comme prévu : code PIN, effectifs, historique complet.
- Détail technique : TypeScript 6 plutôt que 7, l'outil de vérification Svelte ne gère pas encore la version 7 seule.

Retour du 8 octobre sur l'étape 1 : tout fonctionne dans vMix, fluide.

### Étape 2 — moments de match et simulation (faite le 8 octobre)

- Événements ajoutés au journal : but avec buteur, passeur et type (normal, penalty, contre son camp), but refusé, penalty annoncé et raté, cartons, remplacement, correction du chrono.
- Le deuxième jaune est détecté par le serveur ; un joueur expulsé ne peut plus recevoir de carton.
- Signaux d'animation envoyés aux overlays connectés, joués une seule fois, avec une file : un moment à la fois, et celui en cours écourte sa sortie si un autre attend.
- Le score est retenu pendant le plein écran d'un but et ne roule qu'à sa sortie.
- Thème Tigre : plein écran de but aux couleurs de l'équipe, bandeau (but, but refusé, penalty, penalty raté), carton, deuxième jaune qui se retourne en rouge, remplacement.
- Contrôle : choix du joueur dans une grille, type de but, cartons, remplacement, penalty, refuser le dernier but.
- Simulation : match scripté jusqu'à la fin du temps réglementaire (2 – 2), sur un journal à part.
- Effectifs d'exemple inventés dans la configuration par défaut : à remplacer par les vrais noms.
- Vérifié : 23 tests ; but, but adverse, deuxième jaune contrôlés par captures ; simulation complète sans erreur. Pas encore vérifié dans vMix.

Retour du 9 octobre sur l'étape 2 : tout fonctionne.

### Étape 3 — page de contrôle complète (faite le 9 octobre)

- Code PIN : tiré au hasard et écrit dans `data/config.json` au premier lancement, affiché dans la console. Il donne un jeton gardé sur le téléphone ; sans jeton valide, le serveur ferme la connexion de contrôle. Le code n'est jamais envoyé aux pages.
- Annulation rapide : barre de dix secondes après chaque action.
- Historique : chaque fait de match peut être corrigé (joueur, minute, équipe), refusé à l'antenne pour un but, ou supprimé. Une correction est une ligne de plus dans le journal, l'original n'est jamais réécrit.
- Corrections sans annonce : score + et −, réglage direct du chrono.
- Composition suivie d'après les titulaires et les remplacements : seuls les joueurs sur le terrain peuvent sortir, seuls ceux du banc peuvent entrer, un expulsé est grisé.
- Confirmation avant de terminer le match ; aperçu de l'antenne dans la page.
- Vérifié : 26 tests ; parcours complet joué dans un navigateur (mauvais code refusé, bon code accepté, but avec passeur, changement de buteur, remplacement puis annulation, deuxième jaune, joueur expulsé grisé, chrono réglé, score corrigé).
- Limite connue : le jeton dépend seulement du code PIN. C'est la protection basique demandée pour un réseau partagé, pas une sécurité forte.

Retour du 9 octobre sur l'étape 3 : tout fonctionne.

### Étape 4 — panneaux, bandeaux et stats (faite le 9 octobre)

- État d'affichage étendu : un panneau et un bandeau libre, gardés sur disque. Quand le contenu change, l'ancien joue sa sortie avant que le nouveau entre.
- Panneaux du thème Tigre : avant-match avec compte à rebours calé sur l'heure du serveur, composition (titulaires et remplaçants), résumé (score, buteurs, stats, homme du match), stats en direct, écran d'attente opaque à bandes défilantes.
- Bandeaux libres avec QR code généré dans l'overlay, sans Internet. Modèles dans la configuration.
- Stats : compteurs saisis (tirs, tirs cadrés, corners, fautes, hors-jeu) écrits dans le journal, cartons comptés automatiquement.
- Règles d'affichage : un panneau plein écran masque le score ; le bandeau libre s'efface pendant un moment ou derrière un panneau.
- Les animations suivent l'heure réelle même si l'affichage saccade (elles ne prennent plus de retard). Découvert parce que le navigateur de test tournait à 2 images par seconde.
- Simulation complétée : avant-match, compositions, bandeau, stats, résumé de mi-temps et de fin de match.
- Vérifié : 28 tests ; chaque panneau contrôlé par capture ; simulation complète sans erreur. Corrigé en route : nom d'équipe qui débordait sur l'avant-match, ligne de score trop large sur le résumé.
- Pas encore vérifié dans vMix. Les captures montrent l'état final de chaque panneau, pas la fluidité des entrées et sorties.
- Limite connue : le panneau et le bandeau sont communs au vrai match et à la simulation.

9 octobre : étape 4 acceptée sans test (pas d'ordinateur sous la main), à revoir dans vMix.

### Étape 5 — prolongations et tirs au but (faite le 9 octobre)

- Format du match étendu : prolongations (deux périodes, durée propre) et séance de tirs au but (nombre de tirs réglable), chacune activable. Les deux sont actives par défaut.
- À la fin d'une période, l'état calcule ce qui reste possible ; le contrôle ne propose que ça. Un nul peut toujours être terminé à la main.
- Séance de tirs au but dans `src/shared/shootout.ts` : fin dès qu'une équipe ne peut plus être rattrapée, mort subite après une série à égalité, ordre des tireurs. Chaque tir est une ligne du journal, donc annulable ; annuler le tir décisif rouvre la séance.
- Thème Tigre : panneau de la séance (cases tamponnées, case du prochain tireur qui clignote, bascule sur « Mort subite », ligne perdante estompée), score de la séance à côté du score du match, plein écran « Victoire ».
- Le vainqueur est annoncé sur commande, jamais automatiquement.
- Simulation prolongée jusqu'au bout : prolongations, 4 – 4 après cinq tirs, mort subite, victoire, résumé.
- Vérifié : 36 tests, dont huit sur les prolongations et la séance ; séance et annonce contrôlées par capture ; simulation complète sans erreur.
- Pas encore vérifié dans vMix, comme l'étape 4.
- Pas fait : le nom du tireur. Le serveur l'accepte, mais le contrôle ne le demande pas et le panneau ne l'affiche pas.

9 octobre : étape 5 enchaînée sans test de l'utilisateur, à revoir dans vMix avec l'étape 4.

### Étape 6, première moitié — admin et changement de thème (faite le 9 octobre)

- Page `/admin` protégée par le PIN : événement, équipes, logos, joueurs, format, bandeaux, code PIN. Enregistrement appliqué en direct à tous les écrans.
- Le serveur vérifie tout ce qu'il reçoit et répond par un message qui nomme le champ fautif. Écriture du fichier par renommage, pour ne jamais laisser un fichier à moitié écrit.
- Logos envoyés : nommés d'après leur contenu, rangés dans `data/uploads/`, types d'image seulement, 2 Mo au plus.
- Changer le PIN ferme les connexions de contrôle et rend l'ancien jeton inutilisable.
- Thèmes : registre `src/themes/index.ts` qui fixe ce qu'un thème fournit (score, moments, panneaux, bandeau libre). L'overlay sait changer de thème en direct : tout sort, bascule, tout rentre. Un seul thème existe pour l'instant, donc cette bascule n'a pas encore pu être essayée pour de vrai.
- Vérifié : 42 tests ; parcours de l'admin joué dans un navigateur (modification, couleur invalide refusée avec son message, ajout d'un joueur, enregistrement relu côté serveur).
- Pas vérifié : l'envoi d'un vrai fichier image depuis le sélecteur de fichiers (l'API est testée, pas le bouton).
- Reste pour finir l'étape 6 : les thèmes Régie et Clair, chacun avec une étude de mouvement à valider avant d'être construit.

9 octobre : toujours pas de test possible côté utilisateur ; les thèmes Régie et Clair attendent qu'il puisse juger des maquettes. Étape 8 faite avant l'étape 7.

### Étape 8 — vMix et Companion (faite le 9 octobre)

- Réglages privés (PIN, clé Companion, vMix) séparés de la configuration publique : ils ne sont jamais envoyés aux overlays.
- Le magasin signale les événements de match (but, but de chaque équipe, but refusé, penalty, cartons, remplacement, début et fin de période, tirs au but, fin du match, annonce du vainqueur). Rien pour une correction sans annonce, une commande reçue deux fois, ou pendant une simulation.
- `src/server/vmix.ts` : table de déclencheurs, interrupteur général, délai par ligne, appel de test, journal des cinquante derniers appels, vérification de la connexion. Un échec est noté et n'a aucun effet sur l'habillage.
- Admin : sections vMix (déclencheurs, test, journal) et Companion (clé, adresses prêtes à copier).
- Adresses `/api/do/…` protégées par la clé : score, bandeaux, panneaux, thème. Pas d'actions de match.
- Valeurs par défaut prudentes : rien d'actif, exemples qui ne changent pas de plan.
- Vérifié : 50 tests ; essai de bout en bout avec un faux vMix local (connexion, appel de test, déclenchement réel sur un but).
- Constat pendant l'essai : un vrai vMix 29 tournait sur ce PC et a répondu à la vérification de connexion (lecture seule). Aucune fonction ne lui a été envoyée : les appels de test sont partis vers le faux vMix.
- Pas vérifié : l'effet réel des fonctions dans vMix. Les noms `OverlayInput2In` et `ReplayMarkInOut` des exemples viennent de ma connaissance de l'API vMix et sont à confirmer dans vMix avec le bouton « Tester ».

### Étape 7 — Format vertical 9:16 (thème Tigre, faite le 9 octobre)

Faite sans l'utilisateur, qui n'a pas accès au PC : à revoir avec lui.

- `/overlay/9x16` : scène de 1080×1920, même état et mêmes signaux que le 16:9. La même page sert les deux formats.
- Marges de sécurité réglables dans l'admin (haut 230 px, bas 520 px par défaut) : rien ne s'affiche dans la zone prise par l'interface de TikTok. Valeurs choisies d'après ma connaissance de l'interface du live TikTok, à ajuster sur un vrai téléphone.
- Chaque élément du thème Tigre a une mise en page verticale, pas une réduction du 16:9 :
  - score centré en haut, chrono et période sur une deuxième ligne ;
  - bandeaux en bas à gauche, l'étiquette au-dessus du nom, la taille du nom ajustée à sa longueur ;
  - plein écran « But » et « Victoire » : bande plus inclinée, blason à cheval sur son bord ;
  - avant-match : les deux équipes l'une sous l'autre, chacune venant de son bord ;
  - compositions en une colonne, résumé empilé (équipe, score, équipe), tirs au but avec les sigles et des cases qui rétrécissent en mort subite.
- Nouvelle page `/galerie` : chaque élément de l'habillage avec des données inventées, dans les deux formats et pour chaque thème, sans toucher au match ni à l'antenne. Elle sert à juger un thème et m'a servi à vérifier le vertical par captures.
- Corrigé au passage : sur l'avant-match en 16:9, le nom de l'équipe 1 passait sous le « vs » (largeur des deux moitiés mal comptée).
- Vérifié : 50 tests, captures de tous les éléments en 9:16 et d'un échantillon en 16:9.
- Pas vérifié : le rendu dans vMix ou OBS, et la position réelle de l'interface de TikTok.
- Toujours ouvert : comment produire le flux vertical en même temps que le 16:9 (voir le README).

### Fin de l'étape 6 — Thèmes Régie et Clair (faits le 9 octobre)

Consigne de l'utilisateur, parti en cours sans accès au PC : « Fais tout ce que tu peux, je veux vraiment que ce soit parfait quand je reviens. » Écart assumé avec la méthode prévue : la spec demandait une étude de mouvement validée avant de construire chaque thème. Sans lui pour valider, j'ai construit les deux thèmes en entier et c'est la galerie qui tient lieu d'étude : il jugera sur pièce, et un thème qui ne lui plaît pas se retravaille sans toucher au reste.

**Régie** — sobre, sombre, précis.
- Motif : un trait blanc de deux pixels se trace d'abord, la surface se déplie à partir de lui, les textes montent derrière un cache. Angles droits partout, aucune inclinaison.
- Typo : Archivo (largeur variable) en capitales, chiffres en JetBrains Mono. Les noms arrivent lettres écartées puis se resserrent ; les numéros défilent au hasard avant de se figer.
- Couleur : verre presque noir, accent jaune-vert pour les étiquettes ; les couleurs d'équipe ne sont que des liserés et des aplats courts.
- Score : barre compacte, un filet en bas avance avec la période et passe en couleur d'accent dans le temps additionnel ; sur un but, la couleur de l'équipe traverse sa case.
- But : un grand bandeau sur toute la largeur, entre deux traits qui partent en sens opposés, puis le bandeau du buteur prend le relais au même endroit.
- Écran d'attente : cadre de visée, signal qui parcourt un trait en boucle.

**Clair** — lumineux, rond, joyeux.
- Motif : la pastille. Elle s'ouvre depuis son centre, les disques des logos rebondissent, les étiquettes de couleur se posent de travers.
- Typo : Bricolage Grotesque, en minuscules (les deux autres thèmes sont en capitales).
- Score : centré en haut dans les deux formats, score dans une capsule sombre, chrono dans une petite pastille accrochée dessous.
- But : un grand disque à la couleur de l'équipe gonfle au centre, « But ! » arrive lettre par lettre, confettis en éventail ; trois salves pour une victoire.
- Panneaux : voile clair et cartes blanches, joueurs en pastilles, barres de stats arrondies.

Pour les deux : même liste d'éléments que Tigre, dans les deux formats, avec les mêmes garde-fous (taille du nom ajustée à sa longueur, logo sombre sur fond clair).

Autres changements du jour :
- Tirs au but : le contrôle propose une liste facultative pour choisir le tireur ; son nom s'affiche sur le panneau des trois thèmes, avec le résultat.
- Outils communs aux thèmes sortis de Tigre (`src/themes/util.ts`, `src/themes/Roll.svelte`).
- Planches d'aperçu enregistrées : `docs/maquettes/03-tigre-*.png`, `04-regie-*.png`, `05-clair-*.png` (but, bandeau du buteur, résumé, avant-match ou composition, en 16:9 et en 9:16).

Vérifié : 50 tests, types, captures de chaque élément des trois thèmes dans les deux formats, changement de thème en direct par les adresses Companion sur la vraie page d'overlay, sans erreur dans la console.

Pas vérifié, et c'est important : le mouvement lui-même. Mon navigateur de test tourne à deux images par seconde ; je n'ai vu que des images fixes. Les durées et les courbes sont réglées d'après celles de Tigre, que l'utilisateur a validé en vrai, mais Régie et Clair n'ont jamais été vus en mouvement par personne. Pas vérifié non plus : le rendu dans vMix et OBS.

### Reste à faire

- Étape 9 : répétition générale sur le PC de régie (liste dans le README, « Ce qui reste à vérifier »).
- Retours de l'utilisateur sur Régie et Clair.
- Décider comment produire le flux vertical.

## Exe autonome

Demande : « un petit .exe ». `pnpm exe` fabrique `release/matchday-overlay.exe` avec le mécanisme d'exécutable unique de Node : le serveur est regroupé en un seul fichier par esbuild, les pages construites et les logos fournis sont embarqués, puis le tout est injecté dans une copie de `node.exe`.

- Les fichiers embarqués sont dépliés au démarrage dans un dossier temporaire (une fois par version de l'exe), parce que le serveur de fichiers statiques lit sur le disque.
- Les données (`data/`) sont créées à côté de l'exe, pas dans le dossier courant : un double-clic depuis n'importe où retrouve le même match.
- En cas d'erreur (port déjà pris), la fenêtre attend Entrée au lieu de se fermer.
- Pas « petit » : 95 Mo, c'est le poids de Node. L'exe n'est donc pas suivi par git.
- Non signé : Windows peut afficher un avertissement au premier lancement.

Vérifié : lancé depuis un dossier vide, toutes les pages, les logos et la connexion en direct répondent ; le deuxième lancement affiche le message de port déjà pris. Non vérifié : sur un PC sans Node installé (il ne devrait pas en avoir besoin, mais je n'en ai pas sous la main).

## Icône de l'exe, module Companion

- **Icône** : trois bandes inclinées (deux orange, une blanche) sur une tuile noire, reprises du thème Tigre. Dessinée dans `assets/icon/icon.svg`, rendue en sept tailles et assemblée en `.ico`. Elle est écrite dans l'exe avec le nom du produit, après l'injection du serveur (dans l'autre ordre, l'injection échoue).
- **Module Companion** (`companion-module/`) : demandé pour chercher les actions par nom au lieu de coller des adresses. Il lit l'état du match par la même connexion que les overlays (lecture seule, sans clé) et envoie ses commandes à une nouvelle adresse, `POST /api/command`, protégée par la clé. Cette adresse accepte les commandes de match mais pas la remise à zéro, la simulation ni les corrections du journal : un bouton de Stream Deck ne doit pas pouvoir effacer un match.
- Les menus (équipes, joueurs, bandeaux) et les boutons tout faits sont refaits quand la configuration change.
- Bibliothèque `@companion-module/base` 1.12, pour rester compatible avec Companion 4.0 et suivants. L'outil d'empaquetage impose la licence MIT au module : le dossier `companion-module/` a donc son propre fichier LICENSE.

Vérifié : le module empaqueté a tourné contre le serveur avec un faux Companion (même protocole) : clé fausse signalée, clé bonne acceptée, 22 actions, 8 retours d'état, 36 variables, 63 boutons ; un bout de match joué (coup d'envoi, but avec buteur, carton, stats, pause, panneau, bandeau, thème, temps additionnel, mi-temps) avec variables et retours d'état justes à chaque pas. Non vérifié : dans un vrai Companion, sur un vrai Stream Deck.

## Refonte du mouvement et revue du projet (2 décembre 2026)

Demande : « dans mes souvenirs les animations/designs étaient vraiment pas dingue, utilises toutes tes capacités pour faire des animations et des graphismes dignes du meilleur graphiste et motion designer au monde. Profites en pour faire une review complète du projet et faire des fix/des améliorations. »

### Méthode : enfin voir le mouvement

Jusqu'ici les animations n'avaient été vues qu'en images fixes (navigateur de test à 2 images/s). Cette fois, chaque séquence a été filmée image par image avec l'horloge du navigateur pilotée (Playwright, horloge factice arrêtée entre deux images) : on obtient des planches exactes au centième de seconde, quelle que soit la vitesse de la machine. Les planches sont rangées dans `docs/maquettes/06-*` à `08-*`.

### Le défaut principal : les mots ne s'étiraient pas

L'idée centrale de Tigre (« les mots s'étirent de très étroit à très large en arrivant ») n'a jamais marché. La largeur de police était calculée une seule fois sur la racine du thème, et tous les `--wd` posés ou animés plus bas étaient ignorés : tout s'affichait à la même largeur. Même défaut dans Régie. Corrigé en posant la largeur sur chaque élément. C'est sans doute pour beaucoup dans l'impression de « pas dingue ».

### Tigre : le but devient un vrai coup de griffe

- Trois griffes (lames effilées, blanches) déchirent l'image en diagonale.
- La couleur de l'équipe s'ouvre dans la déchirure, le noir juste devant, et couvre tout l'écran. Pendant ce temps on peut couper vers un ralenti dans vMix sans que ça se voie (voir le README).
- Le mot claque en s'étirant (largeur 50 → 150, échelle 1,9 → 1, inclinaison qui se redresse) ; deux échos en contour partent en onde ; l'écran tremble à l'impact.
- Le blason tombe avec un anneau et des éclats. Derrière, des rangées du mot en contour défilent en sens alternés.
- Puis la couleur se resserre en bande inclinée (le noir suit avec un temps de retard, ce qui dessine les bords) et l'image revient autour ; liseré blanc et défilant apparaissent.
- Sortie : nouveau coup de griffe, la bande file vers la droite, le bandeau du buteur prend le relais.
- Le mot et le blason sont placés d'après la largeur mesurée du mot : « Victoire » ou un mot plus long se resserre au lieu de déborder.
- La victoire reprend la même séquence, avec une phase plein écran plus longue.
- Score : sur un but, la case de l'équipe s'illumine, un reflet la traverse, le bloc du score passe à l'orange et le chiffre rebondit. Un reflet traverse aussi le score à son entrée, et chaque bandeau (buteur, carton, remplacement, bandeau libre) une fois posé.

### Régie : précision plutôt que spectacle

Le but restait une bande sombre statique. Maintenant : un viseur se verrouille sur le blason, « But » se construit en six tranches horizontales qui glissent en sens alternés en se resserrant, un trait de balayage descend sur la bande, le nouveau score (« Élèves 2 – 1 Profs ») se décode chiffre par chiffre, et un filet compte le temps d'affichage.

### Clair : plus de joie

Rayons de soleil qui s'ouvrent et tournent derrière le disque, lettres en gélatine (écrasées en arrivant, elles rebondissent, puis une petite vague), confettis de papier plus nombreux qui basculent sur eux-mêmes en tombant, composition un peu plus grande.

### Revue du code : corrections

- Un moment qui ne se termine jamais (erreur dans un thème) bloquait la file pour tout le reste du match : il est maintenant abandonné au bout de 20 secondes.
- Deux buts rapprochés : le score affichait déjà les deux buts pendant l'animation du premier. Le signal d'un but porte désormais le score juste après lui, et le score avance but par but. Vérifié sur la vraie page d'overlay reliée au serveur (0, puis 1 après la première animation, puis 2).
- Corrections du journal : le type de but, la couleur du carton, la minute et les joueurs sont maintenant vérifiés (une minute vide ou un objet finissait à l'antenne).
- Reste sain, sans changement : journal écrit et synchronisé sur disque avant confirmation, commandes dédoublonnées, validation de la configuration, écriture par renommage, échecs vMix sans effet sur l'habillage.

### Vérifié

51 tests, types sans erreur ni alerte ; séquences filmées image par image dans les deux formats ; cadence mesurée dans Chrome pendant les buts des trois thèmes : plus de 120 images par seconde en moyenne.

### Pas vérifié

- Le rendu et la fluidité dans vMix (navigateur intégré) et OBS. Le nouveau plein écran Tigre est plus lourd que l'ancien (grande surface découpée qui change à chaque image) ; il est fluide dans Chrome, à confirmer sur le PC de régie.
- Les panneaux n'ont pas été refaits : ils gagnent seulement les largeurs de police qui fonctionnent enfin.
- Le changement de plan sous le plein écran Tigre n'a pas été essayé dans vMix.

### Retour du 2 décembre : Tigre sera le thème du match

« Je pense que j'utiliserais le tigre, améliore le encore pour qu'il soit vraiment magnifique ! d'ailleurs j'ai remarqué un truc c'est que à la disparition du bandeau but le bas du bandeau avec les textes blancs disparait un peu après du coup ça fait vachement moins pro »

- **Défaut corrigé** : à la sortie du plein écran « But », la bande noire du bas et son texte défilant restaient un instant seuls à l'écran. Le liseré blanc et le défilant vivent maintenant dans le calque noir : ils sont découpés avec lui et partent avec lui. Vérifié image par image (planche `06-tigre-but-16x9.jpg` refaite).
- **Fond des panneaux plein écran** (`Backdrop.svelte`, avant-match, compositions, résumé) : lueur de chaque équipe sur son bord, nom de l'événement en contour qui dérive très lentement en biais, trois griffes qui traversent l'écran à l'ouverture. Le même langage que le but, pour que tout l'habillage se tienne.
- **Avant-match** : les deux équipes accélèrent l'une vers l'autre et se percutent au centre. Au choc, éclair sur la jointure, l'écran tremble, les griffes traversent, les deux moitiés reculent un peu puis se posent, et le « vs » claque. Reflet sur les deux moitiés et sur le compte à rebours (planche `09-tigre-avant-match.jpg`).
- **Résumé** : centré dans l'écran, reflet sur la ligne de score, barres de stats qui se tracent depuis le centre.
- **Bandeau du buteur** : blason de l'équipe dans l'étiquette, grand numéro en contour derrière le nom, découpé par la plaque, qui glisse doucement.
- Galerie : l'heure du coup d'envoi d'exemple est arrondie à la minute ; sans ça, l'avant-match se rejouait une fois à l'ouverture de la scène.

Laissés tels quels après revue : le score (déjà retravaillé), les stats en direct, la séance de tirs au but, l'écran d'attente. Planche d'ensemble : `09-tigre-panneaux.jpg`.

Vérifié : 51 tests, types sans erreur ; chaque changement filmé image par image en 16:9, l'avant-match et le bandeau aussi en 9:16. Pas vérifié : dans vMix.

### « Améliore tous les écrans » (2 décembre)

Compris comme tous les éléments de Tigre, puisque c'est le thème retenu. Régie, Clair et les pages de contrôle et d'admin n'ont pas été touchés.

- **Compositions** : la moitié droite était vide. Une grande plaque à la couleur de l'équipe, coupée par le bord de l'écran, entre en glissant ; le blason tombe dedans avec un anneau puis flotte doucement. Reflet sur le titre et sur la plaque. Fond commun des panneaux.
- **Écran d'attente** : il reçoit le fond commun (lueurs des équipes, nom de l'événement en contour) derrière sa bande défilante.
- **Stats en direct** : les barres se tracent depuis le centre à l'ouverture.
- **Tirs au but** : à chaque tir, la ligne de l'équipe s'allume en vert (marqué) ou en rouge (raté) et un reflet la traverse ; un tir raté la secoue. Vérifié sur la vraie page d'overlay avec une séance jouée sur le serveur de test : rouge sur la ligne qui rate, vert sur celle qui marque, puis extinction, aucune erreur.
- **Cartons** : grand numéro en contour derrière le nom, blason dans l'étiquette de l'équipe.
- **Remplacements** : blason dans l'en-tête.

Planche : `docs/maquettes/10-tigre-ecrans.jpg`. Laissés tels quels : le score, les bandeaux libres et la victoire, déjà repris.

### Composition avec une trentaine d'élèves (2 décembre)

Remarque de l'utilisateur : « y'a énormément d'élèves qui veulent faire foot, je crois qu'ils sont 30 sur le groupe whatsapp ».

Essai avec 30 élèves (11 titulaires, 19 remplaçants, quelques noms longs) sur une copie des données : en 16:9 les remplaçants sortaient par le bas de l'écran et passaient sur la plaque de l'équipe ; en 9:16 ils glissaient hors du bord gauche et dans la zone de l'interface TikTok.

- Jusqu'à 7 remplaçants : rien ne change (une ligne par joueur, en pente).
- Au-delà : les remplaçants deviennent des étiquettes inclinées qui vont à la ligne, plus petites au-delà de 20. En vertical, elles prennent toute la largeur et restent au-dessus de la zone TikTok.
- Plus de 11 titulaires : les lignes se resserrent pour tenir dans l'écran.
- La plaque de l'équipe (16:9) descend sous les étiquettes quand il y a de la place, et disparaît au-delà de 20 remplaçants.
- Le contrôle sur téléphone tient déjà : la liste des joueurs défile, les joueurs sur le terrain en premier. L'admin accepte jusqu'à 40 joueurs par équipe.

Vérifié par captures avec 30 élèves dans les deux formats (planches `11-tigre-compo-30*.jpg`).

### Page de contrôle (2 décembre)

Demande : « améliore aussi la page de contrôle ». Constat sur un téléphone : une seule colonne de plus de 2 000 pixels ; dès qu'on descend vers les stats ou les bandeaux, les boutons de but sont hors de l'écran ; l'état de la connexion n'est qu'une petite ligne verte ; rien ne dit ce qui est à l'antenne.

- **Onglets en bas de l'écran**, à portée du pouce : Match (buts, cartons, remplacements, penalty, chrono), Antenne (score, aperçu, panneaux, bandeaux), Stats, Journal (historique, corrections, nouveau match). L'onglet Match tient sur un écran. Une pastille orange sur « Antenne » quand quelque chose y est affiché, le nombre de faits de match sur « Journal ». L'onglet choisi est retenu si la page se recharge.
- **En-tête compact** toujours visible : score avec les sigles soulignés aux couleurs des équipes, chrono (jaune en pause, point vert quand il tourne), et la liste de ce qui est à l'antenne (score masqué, panneau, bandeau) ; un appui sur l'un d'eux le retire.
- **Connexion perdue** : bandeau rouge en haut, bordure rouge, rappel que les commandes partiront au retour (c'était déjà le cas, on ne le voyait pas).
- Police Anybody (celle de Tigre) pour le score, le chrono et les boutons de but.
- **Défaut corrigé** : avec un nom long (« Maëlys Fontaine-Rousseau »), la grille des joueurs s'élargissait hors de l'écran et la troisième colonne était coupée. Les noms trop longs sont maintenant raccourcis.
- Rien n'a été retiré : tous les boutons et les fenêtres de choix sont les mêmes, rangés dans les onglets. La barre d'annulation et les messages s'affichent au-dessus des onglets.

Vérifié sur un écran de téléphone (390 × 844) : chaque onglet, saisie d'un but avec buteur puis barre d'annulation, liste de 30 joueurs, coupure du serveur de test pendant que la page est ouverte.

**Incident pendant les essais.** L'utilisateur avait lancé son propre serveur (`pnpm start`, données réelles) sur le port 4455 pendant que je travaillais ; mes premiers essais de la page de contrôle sont partis vers lui. Effets : un but de test (Élèves, Noé Garcia) ajouté au journal du match, le panneau « Compo ELV » et le bandeau « Soutenez le BDT » retirés de l'antenne. Tout a été rétabli aussitôt par le serveur lui-même : le but est annulé (une ligne d'annulation suit la ligne du but dans `data/match.jsonl`, le score est revenu à 0 – 0, l'historique est vide), le panneau et le bandeau sont revenus. Depuis, mes essais tournent sur des ports à part (4477 pour le serveur, 5174 pour les pages). Le cas habituel (16 joueurs) passe par le même chemin qu'avant (contrôlé dans le code, pas recapturé).

### Logo des profs ovale sur la composition (2 décembre)

Remarque : « sur la page compo prof le rond beige du logo est étiré sur les côtés ça fait un ovale et en plus le logo au milieu est pas centré ».

Cause : en ajoutant les étiquettes des remplaçants pour les effectifs nombreux, je les avais nommées `chip`, le nom déjà utilisé par le disque clair posé derrière un logo sombre. Le disque recevait la marge intérieure des étiquettes (d'où l'ovale) et leur glissement d'entrée (d'où le logo décalé). Seules les équipes à logo sombre étaient touchées, donc les profs. Étiquettes renommées `benchtag`. Mesuré après correction : disques de 130 × 130 et 250 × 250, logo centré au pixel près, en 16:9 et en 9:16 ; la composition à 30 élèves est inchangée.

