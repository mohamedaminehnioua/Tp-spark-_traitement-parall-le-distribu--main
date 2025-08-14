# 🚀 TP Spark : Traitement parallèle et distribué

[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.x-orange)](https://spark.apache.org/)
[![Java](https://img.shields.io/badge/Java-8%2B-blue)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.x-red)](https://maven.apache.org/)

Un projet d'apprentissage Apache Spark développé en Java pour démontrer le traitement parallèle et distribué de données de ventes. Ce projet contient deux applications qui analysent un fichier de ventes et calculent des agrégations par ville et par année.

## 📋 Table des matières

- [🎯 Objectifs](#-objectifs)
- [🏗️ Structure du projet](#️-structure-du-projet)
- [📋 Prérequis](#-prérequis)
- [🚀 Installation et exécution](#-installation-et-exécution)
- [📊 Données d'entrée](#-données-dentrée)
- [💻 Applications](#-applications)
  - [Exercice 1 : Total des ventes par ville](#exercice-1--total-des-ventes-par-ville)
  - [Exercice 2 : Total des ventes par ville et par année](#exercice-2--total-des-ventes-par-ville-et-par-année)
- [📸 Résultats d'exécution](#-résultats-dexécution)
- [🔧 Technologies utilisées](#-technologies-utilisées)
- [👥 Contribution](#-contribution)

## 🎯 Objectifs

Ce projet vise à :
- Apprendre les concepts fondamentaux d'Apache Spark
- Comprendre le traitement parallèle et distribué de données
- Maîtriser les transformations et actions Spark (RDD)
- Implémenter des agrégations complexes en Java
- Préparer les applications pour un déploiement sur cluster

## 🏗️ Structure du projet

```
Tp-spark-traitement-parallele-distribue/
├── pom.xml                    # Configuration Maven
├── README.md                  # Documentation du projet
├── sales.txt                  # Fichier de données de ventes
├── text.txt                   # Fichier de test supplémentaire
├── screenshots/               # Captures d'écran des résultats
│   ├── appE1.png             # Résultat de l'exercice 1
│   └── appE2.png             # Résultat de l'exercice 2
└── src/
    └── main/
        └── java/
            └── org/
                └── example/
                    ├── AppE1.java    # Application 1: Ventes par ville
                    └── AppE2.java    # Application 2: Ventes par ville et année
```

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- ☕ **Java 8 ou supérieur**
- 📦 **Apache Maven 3.x**
- 🔥 **Apache Spark 3.x**
- 💻 **Un IDE Java** (IntelliJ IDEA, Eclipse, VS Code)

## 🚀 Installation et exécution

1. **Cloner le repository**
   ```bash
   git clone <repository-url>
   cd Tp-spark-traitement-parallele-distribue
   ```

2. **Compiler le projet**
   ```bash
   mvn clean compile
   ```

3. **Exécuter les applications**
   ```bash
   # Exercice 1
   mvn exec:java -Dexec.mainClass="org.example.AppE1"
   
   # Exercice 2
   mvn exec:java -Dexec.mainClass="org.example.AppE2"
   ```

## 📊 Données d'entrée

Le fichier `sales.txt` contient les données de ventes au format CSV :

```csv
date,city,product,price
2023-01-05,Nador,Charger,10000.0
2023-01-04,Taza,Mouse,9000.0
2023-01-05,Kenitra,Smartphone,10000.0
2023-02-15,Rabat,Laptop,15000.0
2023-03-10,Casablanca,Tablet,8000.0
```

**Structure des données :**
- `date` : Date de la vente (format YYYY-MM-DD)
- `city` : Ville où la vente a eu lieu
- `product` : Nom du produit vendu
- `price` : Prix de vente en DH (Dirham Marocain)

## 💻 Applications

### Exercice 1 : Total des ventes par ville

**🎯 Objectif :** Calculer le montant total des ventes pour chaque ville.

**📋 Algorithme :**
1. Charger le fichier `sales.txt` dans un RDD Spark
2. Filtrer l'en-tête du fichier
3. Parser chaque ligne pour extraire la ville et le prix
4. Effectuer une réduction par clé (ville) en sommant les prix
5. Afficher les résultats triés par ville

**🔧 Technologies Spark utilisées :**
- `textFile()` pour la lecture
- `filter()` pour supprimer l'en-tête
- `map()` pour la transformation des données
- `reduceByKey()` pour l'agrégation
- `collect()` pour récupérer les résultats

### Exercice 2 : Total des ventes par ville et par année

**🎯 Objectif :** Calculer le montant total des ventes groupées par ville et par année.

**📋 Algorithme :**
1. Charger le fichier `sales.txt` dans un RDD Spark
2. Filtrer l'en-tête du fichier
3. Parser chaque ligne pour extraire la ville, l'année et le prix
4. Créer une clé composite (ville, année)
5. Effectuer une réduction par clé composite en sommant les prix
6. Afficher les résultats triés par ville puis par année

**🔧 Technologies Spark utilisées :**
- `textFile()` pour la lecture
- `filter()` pour supprimer l'en-tête
- `map()` pour la transformation et extraction de l'année
- `reduceByKey()` pour l'agrégation avec clé composite
- `collect()` pour récupérer les résultats

## 📸 Résultats d'exécution

### Exercice 1 : Ventes par ville
![Résultat Exercice 1](screenshots/appE1.png)

*Affichage du total des ventes pour chaque ville*

### Exercice 2 : Ventes par ville et par année
![Résultat Exercice 2](screenshots/appE2.png)

*Affichage du total des ventes groupées par ville et par année*

## 🔧 Technologies utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| **Apache Spark** | 3.x | Framework de traitement distribué |
| **Java** | 8+ | Langage de programmation principal |
| **Maven** | 3.x | Gestionnaire de dépendances |
| **Scala** | 2.12.x | Utilisé par Spark (dépendance) |

## 👥 Contribution

1. Fork le projet
2. Créez votre branche feature (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

---

**📧 Contact :** Pour toute question concernant ce projet, n'hésitez pas à ouvrir une issue.

**⭐ N'oubliez pas de mettre une étoile si ce projet vous a été utile !**
