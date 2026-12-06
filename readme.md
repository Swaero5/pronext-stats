# Cahier des charges : évolution de l'application scolaire

## Objectif

Améliorer le suivi des devoirs, l'accompagnement des révisions et l'expérience sur tablette et grands écrans.

## Ordre de développement

- [ ] **Priorité 1** : Détection des plages libres et suggestions de devoirs
- [ ] **Priorité 2** : Analyse des points faibles dans les notes
- [ ] **Priorité 3** : Vue Kanban des devoirs sur tablette
- [ ] **Priorité 4** : Mise en page adaptative multi-colonnes

---

## 1. Vue Kanban des devoirs (tablettes et grands écrans)

### Structure

- [ ] Trois colonnes horizontales : À faire, En cours / En révision, Terminé
- [ ] À faire : devoirs non commencés, triés par date d'échéance (urgents en premier)
- [ ] En cours / En révision : devoirs commencés ou associés à une fiche de révision ou un quiz en cours
- [ ] Terminé : devoirs réalisés

### Cartes de devoir

- [ ] Matière affichée avec couleur dédiée
- [ ] Date limite avec alerte visuelle si échéance < 24 h
- [ ] Temps de travail estimé
- [ ] Pastille indiquant la présence de pièces jointes (PDF)

### Interactions

- [ ] Glisser-déposer d'un devoir d'une colonne à l'autre
- [ ] Bouton d'action pour changer le statut
- [ ] Filtres rapides : Toutes les matières, Pour demain, Cette semaine

---

## 2. Analyse des points faibles

### Algorithme

- [ ] Identifier les matières avec moyenne élève < moyenne de classe ou < 12/20
- [ ] Détecter les baisses récentes significatives par rapport à la moyenne habituelle
- [ ] Calculer un score de priorité de révision

### Intégration

- [ ] Carte « Sujets à réviser en priorité » dans GradesScreen et/ou StatsScreen
- [ ] Action « Générer une fiche de révision IA » (ouvre PenseBeteAssistant)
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
- [ ] Message type : « Tu as 1 h de libre à 14 h. Moment idéal pour ton devoir de Maths ! »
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

### Préservation de l'état

- [ ] `rememberSaveable` au lieu de `remember` pour les états UI interactifs et champs de texte
- [ ] `rememberLazyListState()` pour conserver la position de défilement des listes
- [ ] Pas de `android:configChanges` dans le manifeste

---

## Critères de réussite

- [ ] Les suggestions tiennent compte des créneaux libres et des échéances
- [ ] Les points faibles sont identifiés à partir de données de notes cohérentes
- [ ] Les actions de révision sont accessibles depuis les recommandations
- [ ] Le Kanban permet de visualiser et mettre à jour rapidement l'état des devoirs
- [ ] Les écrans s'adaptent aux téléphones, tablettes et pliables
- [ ] Les informations restent cohérentes entre les vues