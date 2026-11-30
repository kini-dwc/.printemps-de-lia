# LMDD – Devis & SAV (version 2)

Extension **permanente** (à garder). Les formulaires sont des formulaires **Contact Form 7** : vous modifiez vous-même
les champs, les textes, les messages et les e-mails dans *Contact → Formulaires*.

| Fonction | Où |
|---|---|
| **Devis sur la fiche produit** : au clic sur « Demander un devis », le formulaire apparaît **à la place du bouton**, sous les options. Pas de panneau, pas d'animation : on remplit et on envoie | Fiches des produits vendus sur devis |
| Les **options choisies** sur la fiche sont jointes automatiquement à la demande, **sans être réaffichées** | Champ caché `configuration` |
| **Formulaire SAV en étapes** (le problème, votre lit, vos coordonnées), photos possibles | Code court `[lmdd_formulaire type="sav"]` |
| **Pièces avec leur prix en direct** | Code court `[lmdd_pieces produits="slug-1, slug-2" devis="oui"]` |
| **Copie de secours** de chaque demande, photos comprises | Menu *Demandes clients* |

## Installation et mise à jour

1. *Extensions → Ajouter → Téléverser* → `lmdd-devis-sav.zip` (remplacez la version 1 si elle est installée) → *Activer*.
2. À la première visite de l'administration, l'extension **crée deux formulaires Contact Form 7** :
   - **« Devis – fiche produit (LMDD) »** : nom, téléphone, e-mail, code postal, créneau de rappel, précision facultative ;
   - **« SAV lit à eau (LMDD) »** : 3 étapes.
   Leurs e-mails reprennent le **destinataire et l'expéditeur de votre formulaire de devis actuel** (Contact Form 7), avec un
   accusé de réception envoyé au client.
3. Vérifiez dans **Demandes clients → Réglages** que ces deux formulaires sont sélectionnés, puis faites un essai.

## Modifier les formulaires (Contact → Formulaires)

- **Champs** : ajoutez, retirez ou renommez librement. Gardez seulement, dans le formulaire de devis, la ligne
  `[hidden configuration id:lmdd-configuration]` : c'est elle qui transporte les options choisies sur la fiche.
- **Mise en page** :
  - `<div class="lmdd-grille">…</div>` : champs sur 2 colonnes ;
  - `<label class="lmdd-champ lmdd-large">` : un champ sur toute la largeur ;
  - `<div class="lmdd-cartes">…</div>` : choix présentés en cartes ;
  - `<span class="lmdd-titre">` : intitulé d'un champ.
- **Étapes (SAV)** : chaque bloc `<fieldset class="lmdd-etape" data-titre="Votre lit"> … </fieldset>` devient une étape, avec barre
  de progression et boutons Continuer / Retour. Ajoutez, retirez ou réordonnez les blocs : les étapes suivent. Le bouton d'envoi
  `[submit]` va dans la dernière étape.
- **Choix uniques facultatifs** : utilisez `[checkbox nom exclusive use_label_element "Choix 1" "Choix 2"]`. Avec Contact Form 7 6,
  un groupe `[radio]` est toujours obligatoire.
- **E-mails** : onglets *E-mail* et *E-mail (2)* (accusé de réception). Dans le devis, `[_post_title]` et `[_post_url]` donnent le produit,
  `[configuration]` les options choisies.
- **Messages** (confirmation, erreurs) : onglet *Messages*. Après l'envoi, le message de confirmation remplace le formulaire.
- **Anti-spam** : Cloudflare Turnstile de Contact Form 7 (*Contact → Intégration*), placé avant le bouton d'envoi.

## Produits « sur devis »

- **Automatique** : un produit est « sur devis » si l'une de ses catégories contient `sur-devis` (réglable dans *Demandes clients → Réglages*).
- **Produit par produit** : *Produit → Général → Vente sur devis* (Automatique / Oui / Non).
- Sur ces produits, le prix et le bouton « Ajouter au panier » sont masqués, et l'ajout au panier est refusé côté serveur.
  Les options de configuration restent. Le bouton de l'ancien modèle de fiche (`#trigger-quote-btn`) ouvre lui aussi le formulaire sur place.
- Sur mobile, une barre « Demander un devis » reste en bas de l'écran une fois le bouton dépassé.
- Champs facultatifs du produit (*Produit → Général*), utilisés par le nouveau modèle de fiche : **Titre affiché (court)** et **Points clés**.

## Page SAV (Elementor)

- **Diagnostic** : un accordéon Elementor natif. Titres et textes se modifient directement dans Elementor. Dans chaque texte, la ligne
  `[lmdd_pieces produits="…" devis="oui"]` affiche les pièces et leur prix actuel : modifiez la liste des produits (leur identifiant
  ou leur slug, séparés par des virgules), ou supprimez la ligne.
- Le lien **« C'est mon cas »** (adresse `#formulaire-sav`) descend au formulaire et présélectionne la situation dont le libellé est
  **identique au titre** de l'élément. Si vous renommez un titre, renommez aussi le choix correspondant dans le formulaire SAV.
- **Formulaire** : widget Code court `[lmdd_formulaire type="sav"]`.

## Performance

- CSS et JavaScript de l'extension : moins de 5 Ko chacun une fois compressés (4,7 Ko et 3,4 Ko), sans jQuery, chargés en différé et **uniquement**
  sur les fiches produits et les pages qui contiennent un code court `[lmdd_…]`.
- Le formulaire de devis est déjà dans la page, masqué : aucun chargement au clic.
- Contact Form 7 charge ses propres fichiers sur tout le site par défaut (c'était déjà le cas). Pour l'alléger, limitez-les aux pages
  qui ont un formulaire, par exemple avec Asset Pilot : fiches produits, page SAV, contact.

## Pages catalogue : boutique, catégories et sous-catégories

Blocs utilisés par le modèle « Catégories et boutique », installé par l'extension *LMDD – Import*.

- **Texte conservé** : le texte vient de la description de chaque catégorie, dans *Produits → Catégories → Description*.
  - Le **premier paragraphe** sert d'introduction sous le titre. Le suivant est ajouté s'il est très court.
  - **La suite** s'affiche sous les produits, dans « Bien choisir : … », et seulement en page 1.
  - Modifier la description d'une catégorie met donc la page à jour.
- **Raccourcis** :
  - sur une catégorie qui a des sous-catégories, les raccourcis mènent à ses sous-catégories ;
  - sur une sous-catégorie, aux catégories voisines, avec « Tous les … » vers la catégorie parente ;
  - sur la boutique, aux catégories principales ;
  - les catégories techniques (« Vos devis en cours », « Non classé ») ne sont jamais proposées.
- **Cartes produits** :
  - image, badge « Sur devis » ou « -x % » ;
  - marque (taxonomie *Marques*) ;
  - titre court s'il est renseigné ;
  - avis, prix ou « Prix sur devis » ;
  - toute la carte est cliquable.
- **Requête dédiée** : la grille fait sa propre requête, comme l'ancienne grille Royal.
  - Elle applique les règles WooCommerce : visibilité du catalogue, filtres, tri choisi, nombre de produits par page.
  - Un réglage ou un extrait qui modifie la requête principale de la boutique n'a donc aucun effet sur elle : les produits sur devis restent affichés.
- **Performance** :
  - aucun JavaScript ;
  - une feuille de style de 2,8 Ko compressée, chargée seulement quand ce modèle est utilisé.

**Règles d'affichage, valables sur tout le site, quel que soit le modèle utilisé :**
- **Fil d'Ariane sans « Boutique »** : Accueil › Catégorie › Sous-catégorie (› Produit). Cela s'applique au fil d'Ariane WooCommerce et à celui de Rank Math. La page Boutique garde son propre titre.
- **Produits sur devis et produits à 0 € en premier** :
  - sur la boutique, les catégories et les sous-catégories ;
  - quel que soit le tri choisi ;
  - l'ordre choisi par le visiteur (prix, popularité…) s'applique ensuite.
- **Jamais de prix à 0** : « 0,00 € » n'est plus affiché nulle part (fiches, catégories, recherche, produits liés). Les produits sur devis affichent « Prix sur devis » dans les cartes.

| Code court | Rôle |
|---|---|
| `[lmdd_cat_entete]` | Fil d'Ariane, titre (H1), introduction et nombre de produits |
| `[lmdd_cat_navigation exclure="slug-1, slug-2"]` | Raccourcis vers les catégories (`exclure` : catégories à masquer en plus) |
| `[lmdd_produits]` | Tri, grille des produits de la page et pagination |
| `[lmdd_cat_description titre="…"]` | Suite de la description (titre par défaut : « Bien choisir : … ») |
| `[lmdd_produits_lies limite="4" titre="Vous aimerez aussi"]` | Fiche produit : produits liés (ventes incitatives puis produits apparentés), avec les mêmes cartes que les catégories |

### Repris des anciens codes (version 2.4.1)
- **Ordre des sous-catégories de Linge de lit** (ancien `[subcategories_dynamiques]`) : Oreillers, Draps housses Jersey, Alèses/Protections, Surmatelas, Couettes été, toutes saisons, hiver, doubles, bio, eider, Bella Donna, Housses couettes / Taies. À modifier dans `SUBCAT_ORDER` (`class-lmdd-ds-catalogue.php`).
- **Menu de tri** limité au tri par défaut (produits sur devis en tête) et aux prix croissant / décroissant (ancienne règle CSS de la grille Royal).

## Panier et commande (version 2.3)

Nouvelle mise en page des pages WooCommerce classiques (`[woocommerce_cart]` et `[woocommerce_checkout]`).

- **Ce qui ne change pas** : les champs, les calculs, les frais de livraison, les moyens de paiement (Crédit Agricole, virement, chèque, Alma) et les e-mails de WooCommerce. Seul l'affichage change.
- **Panier** :
  - étapes Panier › Livraison et paiement › Confirmation ;
  - barre « Plus que … € pour la livraison gratuite » ;
  - articles en lignes claires (en cartes sur mobile) ;
  - « Total panier » toujours visible à droite, gros bouton « Valider la commande » ;
  - réassurance (paiement sécurisé, livraison, conseil et téléphone).
- **Commande** :
  - coordonnées dans des blocs lisibles, champs plus grands, erreurs signalées en rouge ;
  - récapitulatif et paiement à droite ;
  - moyens de paiement présentés en cartes, le choix en cours en vert ;
  - gros bouton « Commander ».
- **Confirmation** : résumé de la commande en cases, détails et adresses mis en forme.
- **Activation** : *Demandes clients → Réglages → Panier et commande*.
  - **Aperçu sans activer** : liens dans les réglages, ou `?lmdd_hf_preview=1` sur la page panier. L'aperçu est réservé à l'administrateur, mémorisé une heure et suit le passage du panier à la commande.
  - Pour revenir en arrière : décocher la case.
- **Livraison gratuite dès** : montant affiché dans la barre (60 € par défaut). Laisser vide pour masquer la barre. Ce montant n'est qu'un affichage : les frais réels restent ceux de vos réglages de livraison.
- **Poids** : une feuille de style de 4,5 Ko compressée, chargée seulement sur le panier et la commande.

**Toujours actif, avec ou sans la nouvelle mise en page (version 2.3.1) :**
- **Options des produits** (TM Extra Product Options) dans le panier, la commande et le compte client :
  - une ligne par option, libellé à gauche (42 % au plus, il passe à la ligne s'il est long) et choix à droite ;
  - suppléments au même format dans une pastille verte : « + 698,00 € » au lieu de « (+ 698.00€) » ;
  - feuille de style de moins de 1 Ko.
- **Panier avec beaucoup de produits** : le tableau garde sa largeur, les options passent à la ligne. Il ne déborde plus sous le bloc « Total panier ».
- **« Continuer mes achats » et « Retour à la boutique »** ramènent à la dernière page de la boutique visitée (produit, catégorie, recherche, avec le tri choisi), et non plus à l'accueil.
  - La page est mémorisée dans le navigateur du visiteur, ce qui reste compatible avec le cache des pages.
  - À défaut, ces boutons gardent leur adresse habituelle.

## Prix principal mis à jour avec les options (version 2.4.5)
Sur les fiches produits, le prix affiché en haut (widget Royal « Prix du produit », `.wpr-product-price`) se met à jour **en direct** quand le client choisit une option payante gérée par TM Extra Product Options : prix de base + option, à l'unité (quel que soit le nombre d'articles).

- Pourquoi c'était nécessaire : TM EPO n'actualise que sa propre boîte de total, pas le widget de prix de Royal. Le script `lmdd-ds.js` recopie le total calculé par TM EPO dans ce widget.
- Chargé uniquement sur les fiches produits, et seulement si TM EPO et le widget Royal sont présents (sinon il ne touche à rien).
- Calcul : la boîte de total TM EPO donne **le prix unitaire** (prix de base + options), indépendamment de la quantité — le script l'affiche tel quel dans le widget ; sans option payante, le prix de base d'origine est rétabli.
- Produit en promo : le panier applique la remise à toute la ligne (prix régulier + option) ; le script reproduit ce calcul `(régulier + option) × taux`, barré + prix remisé, pour que la fiche affiche **exactement** le prix du panier.
- Depuis la version 2.4.7, le calcul se cale sur le **prix réellement affiché** par le widget (et sur la promotion barrée/remisée qu'il montre), et non plus sur une valeur interne cachée : c'est plus fiable pour les produits dont la base de TVA interne diffère de l'affichage, et la quantité ne fausse plus le prix unitaire (corrigé en 2.4.7).
- Aucun réglage à faire. Si un jour le prix ne se met plus à jour (changement de thème/plugin), vérifier que le widget `.wpr-product-price` et la boîte de total TM EPO existent toujours.

## Tri des catégories : prix croissant et produit en tête (version 2.4.8)

Deux réglages s'appliquent à l'affichage des produits dans les catégories, en plus de la règle « produits sur devis toujours en tête » :

- **Catégorie affichée par défaut en prix croissant** : la liste `FORCE_PRICE_ASC` (en haut de `includes/class-lmdd-ds-catalogue.php`) contient les slugs concernés — actuellement `lits-a-eau-en-vente-en-ligne`. Le menu de tri reste utilisable : si le visiteur choisit lui-même un tri, son choix est respecté.
- **Produit épinglé en tête d'une catégorie** : la liste `PIN_FIRST` associe un slug de catégorie à un slug de produit — actuellement `draps-housses-jersey` → `drap-housse-jersey-elastan-classic`. Ce produit apparaît toujours en premier, quel que soit le tri.

Pour ajouter ou changer une catégorie ou un produit, il suffit de modifier ces deux listes (par slug, sans identifiant numérique à saisir).

## Pages de contenu (version 2.4)

`assets/lmdd-pages.css` (environ 2 Ko compressé) n'est chargé que sur les pages installées par *LMDD – Import* (méta `_lmdd_contenu`), brouillons compris.

Pages concernées : Qui sommes-nous, Nos marques, FAQ, Livraison / Paiement, Contact, Mentions légales et CGV.

Il apporte ce qu'Elementor gratuit ne propose pas :
- un sommaire collant, avec la partie en cours de lecture mise en évidence (petit script, chargé seulement sur ces pages) ;
- la frise chronologique ;
- les tableaux de paiement ;
- la mise en forme du formulaire de contact Contact Form 7 actuel ;
- la couleur des liens dans les textes.

## Commandes : options codées (version 2.4.4)
Si les options d'une commande (TM Extra Product Options) ont été enregistrées sous forme codée (« a:1:{i:0;… »), par exemple pour une commande récupérée d'un panier abandonné :
- le texte codé est masqué ;
- les options sont affichées en clair (« Dimensions : 180 x 200 cm »…) dans l'administration, les e-mails et l'espace client.

La commande elle-même n'est pas modifiée. Les commandes normales ne sont pas concernées.

## Demandes clients (copie de secours)

**Depuis la version 2.4.2**, chaque demande valide est enregistrée **avant** l'envoi de l'e-mail : elle est conservée même si l'e-mail n'arrive pas. La colonne **E-mail** indique « ✓ Envoyé » ou « ✗ Non envoyé ». Si vous voyez « Non envoyé », c'est l'envoi des e-mails du site qui est en cause, pas le formulaire.

Liste avec le type (Devis / SAV), le téléphone, le créneau, le code postal et le statut *Nouvelle / Traitée*. La fiche d'une demande
affiche toutes les réponses et les photos, conservées dans `uploads/lmdd-demandes/` (dossier non listable). L'enregistrement se
désactive dans les réglages.

## Codes courts

| Code court | Rôle |
|---|---|
| `[lmdd_formulaire type="sav"]` / `type="devis"` | Formulaire Contact Form 7 choisi dans les réglages, mis en forme |
| `[lmdd_pieces produits="…" devis="oui"]` | Pièces avec prix en direct |
| `[lmdd_devis_bouton]` | Bouton + formulaire de devis, à placer manuellement si besoin (sinon automatique) |
| `[lmdd_titre]`, `[lmdd_fil_ariane]`, `[lmdd_produit_entete]`, `[lmdd_points_cles]`, `[lmdd_reassurance]` | Blocs du modèle de fiche produit |

## Désinstallation

La suppression de l'extension efface ses réglages. Les formulaires Contact Form 7 et les demandes enregistrées sont **conservés**.
Pour effacer aussi les demandes : `define( 'LMDD_DS_EFFACER_DEMANDES', true );` dans `wp-config.php` avant la suppression.

Testé sur WordPress 7.1.2, WooCommerce 11.1.2, Contact Form 7 6.1.7, Elementor 4.3.2, Royal Elementor Addons, avec la remise à zéro
des marges de Royal Pro reproduite. Devis (ancienne et nouvelle fiche, ordinateur et mobile) et SAV (présélection depuis l'accordéon,
étapes, photo, envoi) de bout en bout ; e-mails avec le produit et les options ; copie dans *Demandes clients*.
