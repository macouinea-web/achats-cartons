# Comparer deux offres en cartons entiers

[Télécharger le calculateur gratuit](https://github.com/macouinea-web/achats-cartons/releases/latest/download/cartons.html) · [Formules Excel pour les minimums et les multiples](https://gist.github.com/macouinea-web/7f4fed826cd50f7d485618513fa088b7)

Ouvrez **cartons.html** dans un navigateur récent. Le fichier fonctionne hors ligne. Il ne demande ni compte ni envoi de vos tarifs. Seul le lien vers les formules ouvre un site externe.

**Vous comparez des catalogues entiers ?** Le prototype ci-dessous analyse deux tarifs du même fournisseur. Cette fonction est à l’étude et ne fait pas partie du téléchargement gratuit.

[Demander un essai sur deux tarifs fictifs](https://github.com/macouinea-web/achats-cartons/issues/new?title=Demande%20d%E2%80%99essai%20sur%20donn%C3%A9es%20fictives&body=Je%20souhaite%20tester%20la%20comparaison%20de%20deux%20tarifs%20fictifs.%20Merci%20de%20me%20r%C3%A9pondre%20ici.%0A%0AFormat%20souhait%C3%A9%20(CSV%20ou%20Excel)%20%3A%20%0APoint%20%C3%A0%20v%C3%A9rifier%20(exemple%20fictif%20uniquement)%20%3A%20) · Gratuit, sans engagement. Ce lien ouvre un **ticket public sur GitHub**. Un compte est nécessaire. Indiquez seulement le format et le calcul à vérifier. Ne joignez aucun fichier, nom, prix réel ou donnée de contact. La réponse se fera sur place. Pour donner un avis sans compte, utilisez le questionnaire plus bas.

<details>
<summary>Cas suisse · Pourquoi 1,35 CHF de plus par panneau peut changer la commande de 2 599,40 CHF</summary>

Sur la référence 24028, les grilles de base [Rigips Suisse 2026](https://www.rigips.ch/domains/rigips_ch/appBuilder/file.cfc?id=30118&lang=fr&method=get#page=64) et [2027](https://www.rigips.ch/fr/produits/liste-de-prix) indiquent respectivement 66,70 CHF par pièce en paquet de 2 et 68,05 CHF en palette de 48. Ces éditions prennent effet le 1er février de chaque année. Elles ne sont pas deux offres disponibles simultanément.

**Refaire le calcul gratuit.** Dans le champ « Prix du carton », entrez le prix de l’emballage entier. Pour A, saisissez **133,40** et **2** pièces. Pour B, **3266,40** et **48** pièces. Réglez les deux minimums et les deux multiples sur **1**.

| Besoin fictif | Avant | Après | Pièces restantes après | Écart HT |
|---|---:|---:|---:|---:|
| 10 panneaux | 667,00 | 3 266,40 | 38 | +2 599,40 CHF |
| 48 panneaux | 3 201,60 | 3 266,40 | 0 | +64,80 CHF |

Pour dix panneaux, la hausse du prix sur les pièces utilisées représente **13,50 CHF**. Les **2 585,90 CHF** restants correspondent à 38 panneaux en stock. Avant de négocier une remise, demandez le prix livré de dix panneaux et les frais de déconditionnement.

Simulation en emballages entiers, hors transport, ajustements intermédiaires, rabais et TVA. Vérifiez si la palette est réellement indivisible. Aucune économie garantie ni affiliation au fabricant.

</details>

<details>
<summary>Voir le résultat sur 16 références fictives · 7 comparées, 9 à vérifier</summary>

**Référence 0003.** Le prix à la pièce baisse de 6,25 %, mais la commande coûte 20 CHF de plus. Pour 100 pièces, on passe d’un carton de 100 à 40 CHF à deux cartons de 80 à 30 CHF chacun. Le coût des seules pièces utilisées baisse de 2,50 CHF. Les 60 autres restent en stock.

**Extrait de la comparaison effectuée sur deux CSV fictifs.** Les montants sont en CHF hors taxes, avant frais de livraison. La variation unitaire est arrondie à deux décimales. Aucune commande passée.

| Réf. | Besoin | Prix unitaire Δ | Avant | Après | Écart à payer | Surplus après |
|---|---:|---:|---:|---:|---:|---:|
| 0001 | 1000 pcs | +12,50 % | 400,00 | 468,00 | +68,00 | 40 pcs |
| 0002 | 1000 pcs | -10,00 % | 400,00 | 374,40 | -25,60 | 40 pcs |
| 0003 | 100 pcs | -6,25 % | 40,00 | 60,00 | +20,00 | 60 pcs |
| 0004 | 4 pcs | -1,04 % | 288,00 | 285,00 | -3,00 | 0 pcs |
| 0005 | 1000 pcs | 0,00 % | 400,00 | 416,00 | +16,00 | 40 pcs |
| 0006 | 12 L | +8,00 % | 60,00 | 81,00 | +21,00 | 3 L |
| 0007 | 0 pcs | +25,00 % | 0,00 | 0,00 | 0,00 | 0 pcs |

**Pourquoi les lignes 0001 et 0002 diffèrent-elles ?** Les deux nouveaux cartons contiennent 80 pièces. Sur la première ligne, les 36 CHF couvrent 80 pièces. Sur la seconde, les 36 CHF sont indiqués pour 100 pièces. Un carton revient alors à 28,80 CHF. Les deux commandes exigent 13 cartons.

**Neuf références exclues du calcul**

- 0008 à 0010 · devise, unité ou variante différente.
- 0011 et 0012 · quantité couverte par le prix absente ou nulle.
- 0013 et 0014 · référence présente dans un seul fichier.
- 0015 et 0016 · deux prix contradictoires pour le même code ou prix manquant.

Le prototype exige des références texte stables et des colonnes identifiables. Il ne résout pas automatiquement les ambiguïtés ni les remises par palier.

</details>

[Donner mon avis en trois questions](https://docs.google.com/forms/d/e/1FAIpQLSfWgy0QNuS7of3jfeRcagczRI-5GJUfE9QGDO3GvdMWBichGA/viewform?hl=fr) sur une version pour Excel et CSV. Aucune inscription, aucun fichier à transmettre. Vos réponses ne sont pas publiques. Le calculateur reste gratuit.

## Quand 400 boîtes coûtent moins que 380

Le 25 décembre 2026, le simulateur de la [référence PF50 chez RAJA Suisse](https://www.rajapack.ch/fr_CH/caisses-cartons-containers/caisses-boites-specifiques/caisse-carton-brune-pour-produits-plats_skuPF50.html) affichait ces montants pour des colis de 20 boîtes.

| Quantité prévue | Total HT | Palier suivant | Total HT | Baisse de la facture HT |
|---:|---:|---:|---:|---:|
| 380 | 1 121,00 CHF | 400 | 1 044,00 CHF | 77,00 CHF |
| 780 | 2 035,80 CHF | 800 | 1 808,00 CHF | 227,80 CHF |

**Refaire le premier calcul.** Entrez un besoin de 380. Dans les deux colonnes, mettez 20 pièces par carton et un multiple de 1. Pour A, entrez 59 CHF par carton et un minimum de 19 cartons. Pour B, entrez 52,20 CHF et un minimum de 20 cartons. Ces minimums reproduisent les deux scénarios. Le fichier ne lit pas automatiquement les paliers.

**Où s’arrêter ?** Réglez le minimum A à 1, gardez le minimum B à 20 et saisissez successivement 340 puis 360 dans « Besoin en pièces ». Les prix saisis restent fixes et ne valent que pour les paliers étudiés. À 340 boîtes, la commande de 400 coûterait 41 CHF de plus. À 360, elle coûte 18 CHF de moins. Ce sont des calculs à partir de la grille observée. Vérifiez les tarifs actuels, la place en stock et les frais avant de décider. Aucune commande passée, aucune affiliation au fournisseur.

## Le prix à la pièce peut inverser la décision

Pour 400 pièces, A vend 100 pièces à 39 CHF et B en vend 150 à 41 CHF. Si les deux imposent des paires de cartons, A coûte 156 CHF et B coûte 164 CHF. Passez le multiple de B à 1. Trois cartons suffisent et B revient à 123 CHF. Exemple fictif.

![Comparaison de deux conditionnements avec 200 pièces de surplus sur l’offre B](apercu.png)

## Avant de commander

- Utilisez le prix HT du carton entier pour un article équivalent, dans la même devise (CHF). Vérifiez le conditionnement et les règles de commande.
- Le nombre de cartons est le premier multiple autorisé qui couvre le besoin et le minimum. Un minimum de 5 et un multiple de 3 exigent au moins 6 cartons. Si votre fournisseur accepte 5 cartons puis des ajouts de 3 (5, 8, 11…), utilisez plutôt la seconde formule du guide Excel en haut de page. Le calculateur ne traite pas cette règle.
- Le calcul compare la dépense immédiate, hors livraison, taxes, paliers, remises et valeur du stock restant. Chaque offre couvre seule le besoin.

## Signaler un problème

[Ouvrir un ticket public sur GitHub](https://github.com/macouinea-web/achats-cartons/issues/new) avec un exemple fictif. Ne partagez aucun document, tarif confidentiel ou nom de fournisseur.
