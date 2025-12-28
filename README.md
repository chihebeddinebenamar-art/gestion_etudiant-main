# 📱 Application de Gestion des Étudiants

Application Android complète pour la gestion scolaire avec interfaces séparées pour étudiants, parents et professeurs.

## ✨ Fonctionnalités

### 👨‍🎓 Interface Étudiant
- Consultation des informations personnelles
- Visualisation de l'emploi du temps avec filtrage par jour
- Gestion des notes (DS et Examens)
- Calcul automatique des moyennes

### 👨‍👩‍👧 Interface Parent
- Consultation des informations personnelles
- Suivi des informations de l'enfant
- Visualisation de l'emploi du temps de l'enfant
- Messagerie avec les professeurs

### 👨‍🏫 Interface Professeur
- Gestion du profil
- Messagerie avec les parents
- Suivi des absences des étudiants

## 🛠️ Technologies Utilisées

- **Langage** : Java
- **SDK** : Android API 34
- **Base de données** : SQLite
- **Architecture** : Activity-Fragment avec Navigation Drawer
- **UI Components** : RecyclerView, CardView, DrawerLayout

## 📦 Comptes de Test

### Étudiant
- **Email** : `jean.dupont@etudiant.com`
- **Mot de passe** : `123456`

### Professeur
- **Email** : `pierre.martin@prof.com`
- **Mot de passe** : `123456`

### Parent
- **Email** : `marie.dupont@parent.com`
- **Mot de passe** : `123456`

## 🚀 Installation

1. Clonez le repository
```bash
git clone https://github.com/VOTRE-USERNAME/gestion-etudiants-android.git
```

2. Ouvrez le projet dans Android Studio

3. Synchronisez Gradle

4. Lancez l'application sur un émulateur ou appareil physique

## 📂 Structure du Projet

```
app/src/main/java/com/example/gestionetudiants/
├── adapters/          # Adaptateurs RecyclerView
├── auth/              # Activités d'authentification
├── database/          # Gestion SQLite
├── etudiant/          # Interface étudiant
├── parent/            # Interface parent
├── professeur/        # Interface professeur
├── fragments/         # Fragments réutilisables
└── models/           # Classes de données (POJO)
```

## 📸 Screenshots

_À ajouter_

## 📄 License

Ce projet est développé à des fins éducatives.

## 👨‍💻 Auteur

Développé avec ❤️ pour la gestion scolaire
