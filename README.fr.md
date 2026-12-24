![VDSTools — macOS natif pour Xojo, en Xojo pur](assets/banner-fr.png)

*[English version: [README.md](README.md)]*

# VDSTools

Chrome de fenêtre, barre d'outils et contrôles **macOS natifs** pour Xojo — en Xojo pur.
Aucun plugin, aucun framework externe, aucun Objective-C compilé : uniquement des `Declare`.

Cible **macOS 15** et au-delà. Testé avec Xojo 2025r3 à 2026r4.

Ce dépôt porte la **documentation** et les **versions distribuées**. Le source de la
bibliothèque n'y figure pas.

---

## Télécharger

Tout est dans la [dernière version](../../releases/latest) :

| Fichier | Ce que c'est |
|---|---|
| `VDSTools-x.y.z.xojo_library` | La bibliothèque compilée, à ajouter à un projet Xojo |
| `VDSToolsDemoByLib.xojo_binary_project` | Le projet de démonstration, qui utilise la bibliothèque |
| `VDSToolsDemo-x.y.z.zip` | L'application de démonstration, prête à lancer |

## Tarifs

| Licence | Prix | Ce qu'elle donne |
|---|--:|---|
| **Bibliothèque compilée** | **60 € TTC** | La bibliothèque prête à l'emploi et ses mises à jour |
| **Code source** | **240 € TTC** | Idem, plus le code source complet, modifiable pour un usage interne |

Soit 50 € et 200 € hors taxes, TVA française de 20 % incluse — un professionnel établi dans l'UE
hors de France est facturé hors taxes, sur communication de son numéro de TVA. Par développeur,
applications illimitées, distribution sans redevance. L'achat se fait auprès de **store@vdsc.fr** ; les
conditions complètes sont dans [CONDITIONS.md](CONDITIONS.md) — ou [en ligne](https://valdemar-vdsc.github.io/VDSTools-dist/conditions-fr.html).

Le paiement se fait par **facture PayPal**, envoyée à la demande et réglable par carte. Indiquer
le **nom du licencié**, tel qu'il devra être recopié dans le code, et l'adresse de facturation.
La clé est envoyée **sous 24 heures** à compter du paiement.

## Documentation

- [Référence développeur — français](https://valdemar-vdsc.github.io/VDSTools-dist/docs/reference-fr.html) — [le fichier](docs/reference-fr.html)
- [Developer reference — English](https://valdemar-vdsc.github.io/VDSTools-dist/docs/reference-en.html) — [the file](docs/reference-en.html)

Elle couvre les 125 classes, leurs énumérations, et surtout **89 pièges** : ceux qui ont coûté
cher, avec leur symptôme, qui presque toujours pointe ailleurs que la cause.

L'application de démonstration en est le complément vivant : **34 pages**, chacune montrant un
sujet avec son extrait de code dans l'inspecteur, en français et en anglais. Une seconde
fenêtre, **Contrôles plaçables** (Cmd+4), consacre une page à chacun des 28 contrôles qu'on
pose dans l'IDE, avec toutes ses options réglables à chaud. Une troisième, **Classeur - NSTable** (Cmd+5),
montre la table de la 1.7.0 assemblée dans une fenêtre façon Mail : sections « Aujourd'hui »,
vignettes, colonnes figées, largeurs qui suivent la fenêtre, menu au clic de cellule. **Arbre - NSOutlineView**
(Cmd+6) range des dossiers dans des dossiers, comme les boîtes de Mail, et **Éditeur - macOS 26**
(Cmd+7) assemble un éditeur de code en trois volets avec la barre d'outils de macOS 26.

## Ce que ça apporte

Xojo ne donne accès ni à `NSToolbar`, ni à `NSSplitViewController`, ni à la barre latérale
source-list, ni aux tableaux à cellules riches, ni aux onglets de fenêtre, ni au menu Fenêtre
du système. VDSTools compte **125 classes**, réparties par rôle :

| Domaine | Classes | Contenu |
|---|--:|---|
| Noyau | 5 | Le pont vers le runtime Objective-C, le registre de propriétaires, l'hébergement des vues, les couleurs système |
| Fenêtre | 4 | `NSSplitViewController` comme chrome de fenêtre, les onglets, le niveau et le comportement de fenêtre, les feuilles |
| Barre latérale | 5 | Barre latérale plate, hiérarchique ou en arbre, en style source-list |
| Barre d'outils | 7 | `NSToolbar` et ses types d'items, personnalisation comprise |
| Contrôles | 37 | Un contrôle AppKit par classe, du bouton à l'éditeur de texte riche et au lecteur PDF, les événements de contrôle, la caméra, la carte |
| Contrôles plaçables | 28 | Ceux qu'on **pose dans l'IDE** : quinze héritent d'un contrôle Xojo, treize hébergent un objet AppKit |
| Surfaces | 11 | Popover, alerte, menus enrichis, panneau de partage, vibrance, cadres, coins concentriques, 3D |
| Disposition | 6 | `NSGridView` et `NSStackView` — les deux contrôles qui suppriment les coordonnées —, `NSScrollView` autour d'une vue à soi, un inspecteur prêt à remplir, « tirer pour rafraîchir » (macOS 27), et `NSSplitView` hors du chrome de fenêtre |
| Système | 22 | Barre de menus, panneaux de fichiers, QuickLook, Dock, curseurs, haptique, gestes, impression, lecture de texte, données des images, Finder |

## Prise en main

1. Ajouter la bibliothèque au projet Xojo.
2. Poser la licence dans `App.Opening`, **avant** qu'une fenêtre ne soit habillée :

```xojo
VDSLicence.SetLicence("Nom du licencié", "VDS01-XXXXXX-XXXXXX-XXXXXX-XXXXXX")
```

Le nom doit être recopié **exactement** tel qu'il figure sur la licence : il entre dans le
calcul du code, une espace en trop suffit à le faire refuser.

3. Habiller la fenêtre :

```xojo
mChrome = New NativeWindowChrome
mChrome.Install(mSidebar.BuildSidebarView(230, Self.Height), 230, 200, 340)
mChrome.Title = "Mon application"
```

## Licence

**L'exécution depuis l'IDE est libre** — `Licensed` y rend toujours True. Sans clé valide, la
mention « non licencié » s'y affiche quinze secondes, pour montrer ce que verra une application
**construite** : sans licence valide, elle fonctionne, mais porte cette mention.

Les conditions d'utilisation figurent dans [CONDITIONS.md](CONDITIONS.md) — ou [en ligne](https://valdemar-vdsc.github.io/VDSTools-dist/conditions-fr.html).

---

© 2026 VDSC — VDSTools
