# Historique des mises à jour

- 2026-12-16 : Mouvement : un curseur qui clique à l'écran se cale désormais sur la position réelle de l'élément cible (et non sur des coordonnées devinées), avec un contrôle avant le rendu que la pointe tombe bien sur le bouton à l'image du clic.
- 2026-12-09 : Mouvement : la règle du mouvement permanent (plafond d'images immobiles et flottement forcé des cartes) est supprimée pour que cartes, textes et interfaces puissent se poser nettement à la lecture, et le contrôle des plans figés ne vise plus que les plans 3D bruts.
- 2026-12-08 : La coupe se resserre (silences ramenés à 0,20 s dans l'accroche et 0,22 s dans le corps, jointures à 0,16 s sur un vrai creux), l'accroche ne vend jamais et n'a plus d'agenda, le cadrage cache chaque changement de prise, le masque derrière la tête passe à BiRefNet-portrait et le rendu final à 45 Mb/s en HEVC.
- 2026-12-07 : Texte derrière la tête : la découpe de la personne est un masque net élargi de 1 px et adouci de 0,8 px, posé tel quel, sans flou ni élargissement en plus (sinon une lueur apparaît le long de ses vêtements).
- 2026-12-04 : Texte derrière la tête : il reste toujours devinable (60 % de l'encre de chaque ligne et la moitié des lettres de chaque mot visibles), et une ligne courte n'est jamais centrée sur la tête.
- 2026-12-02 : Rendu final : avant le premier segment 4K, l'IA liste chaque insert qui manque en 4K (découpes des textes derrière la tête comprises, rendues en deux étapes) et refait elle-même la base 4K périmée de l'accroche.
- 2026-12-02 : Corrections : une correction ne refait que les fenêtres autour de chaque changement, recollées dans l'ancien aperçu, au lieu de rendre tout le morceau de nouveau.
- 2026-12-02 : Corrections : chaque clip de correction porte la voix du créateur, et un clip sans piste audio est refusé avant d'être montré.
- 2026-12-01 : Corrections : une correction faite par l'IA d'elle-même revient aussi comme son propre clip, et un morceau déjà montré dont un insert a été refait sans correction enregistrée n'est jamais remontré en entier.
- 2026-12-01 : Cartes : aucun texte ne sort de l'image, la police est mesurée sur la police elle-même pour la fin de la carte, et chaque carte est vérifiée toutes les 0,1 s (aucune lettre à moins de 16 px d'un bord).
- 2026-12-01 : Texte derrière la tête : le masque de la personne combine deux masques tranchés net dans le temps, et chaque image de chaque découpe est notée et lue sur planche contact avant de montrer l'aperçu.
- 2026-11-30 : Masque, URL et validation : le masque du texte derrière la tête est contrôlé et lissé avant de composer, un outil critiqué s'affiche sans son adresse, et la réponse qui demande une validation porte toujours l'aperçu.
- 2026-11-30 : Validation et cadrage : chaque aperçu à valider est mis directement dans la conversation, un par réponse, et chaque zoom garde les yeux du créateur entre 30 et 42 % de la hauteur de l'image.
- 2026-11-30 : Morceaux : après le premier morceau validé, les suivants sont toujours rendus d'une traite mais montrés au créateur un par un, le suivant seulement après son accord ou ses remarques sur le précédent.
- 2026-11-30 : Rythme et voix : le rythme posé reste réservé à la vidéo longue (un short coupe sur chaque élément et chaque idée), et une voix de synthèse qui sonne artificielle est un défaut à corriger.
- 2026-11-30 : Inserts : sept façons de jouer les quatre types d'inserts (ligne guide dessinée, graphique calé sur la voix, métamorphose de conteneur, emphase à deux polices, ouverture en bandes noires, vidéo dans un mot, finition argentique), chacune là où son moment existe, sans toucher aux règles d'alternance.
- 2026-11-29 : Mouvement : le texte d'une carte bouge par lignes entières, jamais lettre par lettre, et ses lignes flottent ensemble sur un même rythme ; une capture d'écran garde ses vraies proportions (vérifiées sur un élément rond).
- 2026-11-28 : Mouvement : une carte de texte (face-à-face, mots cinétiques, agenda) ne reste plus figée après ses entrées, chaque élément flotte sur sa propre phase (environ 20 px en 1080p).
- 2026-11-28 : Mouvement : tout film sort en 60 fps, visage compris ; une prise plus lente (un avatar à 25 fps) est d'abord interpolée à 60 fps avec RIFE, partie par partie, avant la coupe.
- 2026-11-28 : Mouvement : une prise sous 50 fps (un avatar à 25 fps) sort quand même à 50 fps ou plus, à un multiple entier de sa cadence (25 donne 50, 30 donne 60), pour que le motion ne saccade pas.
- 2026-11-28 : Mouvement : au plus 15 % d'images immobiles (au lieu de 40 %), obtenu par un mouvement continu où plusieurs actions se chevauchent sans jamais s'arrêter entre deux temps.
- 2026-11-28 : Mouvement : une photo sous un zoom ou un panoramique ne compte plus comme du mouvement, chaque plan hors visage doit bouger de lui-même (contrôle des plages figées de 1,4 s ou plus).
- 2026-11-24 : Répétitions : une insistance ou une idée reformulée exprès est explicitement gardée (dans l'accroche, chaque idée reste dite une seule fois).
- 2026-11-24 : Répétitions : un départ abandonné puis redit est maintenant coupé par l'IA, avec ou sans silence, et cherché sur le son ; seuls les cas douteux vont au créateur.
- 2026-11-24 : Texte derrière la tête : le masque part du temps réel du morceau (jamais d'un nombre arrondi) et ses images 4K sont comparées à l'aperçu validé avant le rendu.
- 2026-11-22 : Nouvelle règle de coupe : la fin d'un mot retiré ne doit jamais s'entendre au début de la partie gardée, chaque bord de reprise est recalé dans la vraie pause.
- 2026-11-22 : Première version complète du guide de montage : identité visuelle, coupe propre, inserts, sons, mouvement, zooms, sous-titres, rendu, chaînes avec ou sans visage et appel à l'action ChatSEO.

