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

- [ ] Rendre le Pense bete pronote modifiable
- [ ] 

