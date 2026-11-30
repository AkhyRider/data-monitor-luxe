<p align="center"><img src="visuels/banner.svg" alt="Data Monitor, benchmark des sacs de luxe" width="100%"></p>

Un vendeur de sacs de luxe voulait savoir où se placer face à Chanel, Goyard, Louis Vuitton et Balenciaga, et surtout quels prix pratiquer et quels sacs proposer. On a récupéré les prix en Python, tout nettoyé dans Power Query, monté un dashboard Power BI et proposé au client trois pistes d'action.

Projet de groupe à HETIC, soutenu le 20 mai 2026, par Aymen Khlifi, Louis Nourry et Marius Elberg.

L'étude de cas complète, avec les graphiques, est sur [mon portfolio](https://portfolio-ay-kh.netlify.app/project-data-monitor.html).

![Le dashboard Power BI](https://portfolio-ay-kh.netlify.app/assets/img/dm-dashboard.webp)

## Les données

Le client n'avait ni API ni fichier à nous donner, donc on a tout collecté nous-mêmes en novembre 2025 : 572 sacs référencés sur Vestiaire Collective pour les quatre maisons, et 131 016 avis clients sur Trustpilot.

## La méthode

**Collecte en Python.** Un script avec `requests` et `BeautifulSoup` parcourt les pages de Vestiaire Collective, marque par marque, et garde le nom, le prix, le type de sac et le lien.

**Nettoyage dans Power Query.** On a supprimé les doublons, regroupé les types de sacs en quatre familles (sac à main, rabat, hobo, cabas et bowling) et retiré les prix aberrants et les devises hors euro. Il reste 572 lignes.

**Analyse dans Power BI.** Des mesures DAX pour le prix moyen, le nombre de modèles et la note moyenne pondérée, des cartes KPI, des graphiques et un filtre par marque.

## Les résultats

| Maison | Prix moyen | Note | Avis | Modèles |
|---|---:|---:|---:|---:|
| Chanel | 6 828 € | 4,49 | 9 642 | 123 |
| Goyard | 2 677 € | 4,62 | 13 920 | 88 |
| Louis Vuitton | 2 348 € | 4,59 | 67 151 | 108 |
| Balenciaga | 2 261 € | 4,59 | 40 303 | 253 |

Chanel est seule tout en haut, à 2,8 fois le prix moyen des trois autres maisons (2 429 €). Les autres se tiennent entre 2 200 et 2 800 €.

Sur les 572 sacs, 449 sont des sacs à main classiques. Les sacs à rabat, hobo et cabas ne sont proposés que par Chanel, ce qui laisse une place à prendre.

## Ce qu'on a conseillé au client

- Lancer une petite collection de 3 à 5 sacs hobo ou à rabat dans les six mois, pour tester.
- Rester entre 2 200 et 2 800 €, avec un sac d'entrée de gamme autour de 2 400 €.
- Vérifier la qualité des 5 meilleures ventes et demander un avis par mail 15 jours après l'achat, avec 4,60 sur 5 comme objectif.

## Les fichiers rendus

Ils se téléchargent depuis le portfolio :

- [Le rapport d'analyse](https://portfolio-ay-kh.netlify.app/assets/docs/data-monitor-rapport.pdf) (PDF, 5 pages)
- [Les slides de la soutenance](https://portfolio-ay-kh.netlify.app/assets/docs/data-monitor-slides.pdf) (PDF, 11 slides)
- [L'export du dashboard](https://portfolio-ay-kh.netlify.app/assets/docs/data-monitor-dashboard.pdf) (PDF, 1 page)
- [Le fichier Power BI](https://portfolio-ay-kh.netlify.app/assets/docs/data-monitor-dashboard.pbix) (à ouvrir dans Power BI Desktop)
