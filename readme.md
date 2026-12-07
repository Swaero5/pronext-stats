# Cahier des charges : évolution de l'application scolaire

## Objectif

Améliorer le suivi des devoirs, l'accompagnement des révisions et l'expérience sur tablette et grands écrans.

## Ordre de développement

- [ ] **Priorité 1** : Détection des plages libres et suggestions de devoirs
- [ ] **Priorité 2** : Analyse des points faibles dans les notes
- [X] **Priorité 3** : Vue Kanban des devoirs sur tablette
- [ ] **Priorité 4** : Mise en page adaptative multi-colonnes

---

## 1. Vue Kanban des devoirs (tablettes et grands écrans)

### Structure

- [X] Deux colonnes horizontales : À faire, Terminé
- [x] À faire : devoirs non commencés, triés par date d'échéance (urgents en premier)
- [X] Terminé : devoirs réalisés

### Cartes de devoir

- [X] Matière affichée avec couleur dédiée
- [X] Date limite avec alerte visuelle si échéance < 24 h
- [ ] Temps de travail estimé
- [X] Pastille indiquant la présence de pièces jointes (PDF)

### Interactions

- [ ] Glisser-déposer d'un devoir d'une colonne à l'autre
- [X] Bouton d'action pour changer le statut
- [X] Filtres rapides : Toutes les matières, Pour demain, Cette semaine

---

## 2. Analyse des points faibles

### Algorithme

- [ ] Identifier les matières avec moyenne élève < moyenne de classe ou < 12/20
- [ ] Détecter les baisses récentes significatives par rapport à la moyenne habituelle
- [ ] Calculer un score de priorité de révision

### Intégration

- [ ] Carte « Sujets à réviser en priorité » dans GradesScreen
- [ ] Action « "jour" reviser "matiere" » (ouvre PenseBeteAssistant)
- [ ] Action « Lancer un quiz de test » (ouvre QuizScreen)

---

## 3. Détection des plages libres et suggestions de devoirs

### Algorithme

- [ ] Analyser les cours de la journée (CourseDisplay)
- [ ] Repérer les plages libres >= 45 min entre 8 h et 18 h (permanences, heures creuses, CDI)
- [ ] Croiser avec les devoirs urgents (HomeworkItem)
- [ ] Proposer un devoir adapté à la durée disponible et à l'échéance

### Affichage

- [ ] Carte d'alerte intelligente sur l'Accueil ou l'emploi du temps
- [ ] Message type : « Tu as 1 h de libre à 14 h. Moment idéal pour réviser ton evaluation de Maths ! »
- [ ] Bouton « Marquer comme fait » sur la carte

### Points d'attention

- [ ] Ne pas proposer un devoir déjà terminé
- [ ] Vérifier la compatibilité temps estimé / créneau
- [ ] Pas de suggestion si créneau trop court ou données indisponibles

---

## 4. Support tablettes et pliables

### List-DetailPane (>= 600 dp)

**Emploi du temps**

- [ ] Colonne gauche : calendrier, liste des jours
- [ ] Colonne droite : détail de la journée, devoirs associés, professeurs absents

**Devoirs**

- [ ] Colonne gauche : Kanban ou liste chronologique
- [ ] Colonne droite : détail du devoir, consignes, aperçu PDF, bloc-notes

**Notes**

- [ ] Colonne gauche : liste des matières, moyennes par matière
- [ ] Colonne droite : graphiques d'évolution, points faibles, suggestions

**Comportement adaptatif**

- [ ] Une seule colonne sur écrans étroits
- [ ] Liste + détail simultanés à partir de 600 dp

### App Continuity

- [ ] Redimensionnement instantané de l'UI au dépliage (écran externe → interne)
- [ ] Aucune perte d'état : saisie en cours, position de défilement
- [ ] Utiliser les tailles de fenêtre plutôt que des valeurs en dur

### Préservation de l'état

- [X] `rememberSaveable` au lieu de `remember` pour les états UI interactifs et champs de texte
- [ ] `rememberLazyListState()` pour conserver la position de défilement des listes
- [ ] Pas de `android:configChanges` dans le manifeste

---


## Autres ameliorations/fonctionalités

- [X] Rendre le Pense bete pronote modifiable
- [ ] 




{
                        "N": "147#fZ8C1N3bFc6cpAr3CPpjlHzqteTs95IjM-MkA6VR8Sk",
                        "descriptif": {
                            "_T": 21,
                            "V": "<div>Pour ceux qui ont fait la partie 1 du TD1, faire la partie 2 et le bonus sur feuille double \u00E0 rendre pour lundi prochain. Pour ceux qui on travaill\u00E9 sur le DS1, faire la partie 1 et 2 du TD1 + bonus sur feuille double, \u00E0 rendre pour lundi.</div>"
                        },
                        "avecMiseEnForme": false,
                        "PourLe": {
                            "_T": 7,
                            "V": "07/12/2026"
                        },
                        "avecRendu": true,
                        "genreRendu": 1,
                        "TAFFait": false,
                        "niveauDifficulte": 0,
                        "duree": 0.0,
                        "listeProfesseurs": {
                            "_T": 24,
                            "V": [
                                {
                                    "L": "M. HOURDEQUIN E.",
                                    "N": "109#76Bbd0LtXvFqsxHyVGNAGtss5WuX1EVJ-76Ek2__uy4"
                                }
                            ]
                        },
                        "cahierDeTextes": {
                            "_T": 24,
                            "V": {
                                "N": "18#4ESN7NmWiKX6sTpqWRhC482lh5zCXtQ6VWsSgLwfdNY"
                            }
                        },
                        "cours": {
                            "_T": 24,
                            "V": {
                                "N": "29#4SyB4K1eqD23iNh5RfKSMvL1MsdmV7Ifw6fFltXLeIQ"
                            }
                        },
                        "DonneLe": {
                            "_T": 7,
                            "V": "02/12/2026"
                        },
                        "dateCDT": {
                            "_T": 7,
                            "V": "30/11/2026"
                        },
                        "Matiere": {
                            "_T": 24,
                            "V": {
                                "L": "PHYSIQ.CHIMIE&MATHS",
                                "N": "79#PV-C4i6UiWsV_WomAibEHIh5Y4pXaJdm_QiENLVP4G0"
                            }
                        },
                        "CouleurFond": "#F00FF0",
                        "nomPublic": "TSTI2D3",
                        "ListeThemes": {
                            "_T": 24,
                            "V": []
                        },
                        "libelleCBTheme": "Des mati\u00E8res du travail \u00E0 faire",
                        "ListePieceJointe": {
                            "_T": 24,
                            "V": [
                                {
                                    "L": "TD_ch1_ch2_exercice_bonus.pdf",
                                    "N": "37#EJfwRvMfj4WPoWzLa_WPxR-oowZa_NjVU9v-Ut2lx3o",
                                    "G": 1
                                },
                                {
                                    "L": "TD_ch1_ch2_sujet.pdf",
                                    "N": "37#BIEjE16gEWpOTFVWuCFEIskGxWtDCwHQIwf3BKBVPWE",
                                    "G": 1
                                }
                            ]
                        }
                    },

https://0440029t.index-education.net/pronote/FichiersExternes/db706eb293ebfe97e38e23308f6dbc244f5312b5b0a626be9c19747da75b69a89334ffb570b688c7ec992b72a983b18426ed08ad2d899af6d094ff3f9b0b4c12a4e677d731c13b2176481e9c490895b5/TD_ch1_ch2_exercice_bonus.pdf?Session=3989322
https://0440029t.index-education.net/pronote/FichiersExternes/d2724ac7d8da101a78b5317d186dd92b3f27e144f4ba1e7c3bd79873775d221e8fe82c4539caaaaf056c948d1256b644f5e8dcf1b2c97f61f3b65a00c91b7b6c81d0dc2d608e9389052992259d2e8deb/TD_ch1_ch2_sujet.pdf?Session=3989322
