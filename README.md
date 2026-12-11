# balise

**balise** est une bibliothèque Java de suivi GPS : elle enregistre des parcours, envoie des positions en temps réel à un service web et calcule les statistiques d'une trace (distance, durée, vitesse, dénivelé).

Comme une balise, chaque utilisateur émet sa position, et seuls ceux qu'il autorise peuvent le suivre.

## Fonctionnalités

- **Suivi en temps réel** : démarrage et arrêt de l'enregistrement d'un parcours, envoi de la position courante (latitude, longitude, altitude, rythme cardiaque).
- **Gestion des utilisateurs** : connexion, création et suppression de comptes, changement ou demande de mot de passe.
- **Autorisations de suivi** : demander, accorder ou retirer le droit de suivre un utilisateur, consulter qui l'on autorise et qui nous autorise.
- **Consultation des parcours** : récupérer les parcours d'un utilisateur ou un parcours avec tous ses points, et supprimer un parcours.
- **Analyse d'une trace** : distance totale, durée, vitesse moyenne, dénivelé (positif et négatif), centre géographique et lissage des altitudes.
- **Import de fichiers** : lecture de traces aux formats **GPX**, **TCX** et **PWX**.

## Structure

```
src/
├── module-info.java
└── laureline/
    ├── classes/            # Classes métier et passerelles
    │   ├── Point.java                     # Point géographique (lat, long, alt) et calcul de distance
    │   ├── PointDeTrace.java              # Point horodaté d'un parcours (vitesse, rythme cardio, cumuls)
    │   ├── Trace.java                     # Parcours et ses statistiques
    │   ├── Utilisateur.java               # Compte utilisateur
    │   ├── Outils.java                    # Utilitaires (dates, nombres, chaînes, SHA-1)
    │   ├── PasserelleXML.java             # Base commune de lecture XML (JAXP)
    │   ├── PasserelleServicesWebXML.java  # Appels aux services web
    │   ├── PasserelleFichierXML.java      # Base des lecteurs de fichiers de trace
    │   ├── PasserelleGPX.java             # Lecteur GPX
    │   ├── PasserelleTCX.java             # Lecteur TCX
    │   └── PasserellePWX.java             # Lecteur PWX
    ├── testsunitaires/     # Tests JUnit
    └── testsvisuels/       # Programmes de test en console
```

## Prérequis

- Java SE 25 ou plus récent
- JUnit (avec Hamcrest) pour les tests unitaires
- Un serveur qui expose l'API web de suivi (par défaut `http://127.0.0.1/ws-php-cartron/tracegps/api/`, modifiable dans `PasserelleServicesWebXML.java`)

## Utilisation

Lire une trace depuis un fichier :

```java
Trace laTrace = new Trace();
PasserelleFichierXML laPasserelle = new PasserelleGPX(); // ou PasserelleTCX / PasserellePWX
String msg = laPasserelle.getUneTrace("mon-parcours.gpx", laTrace);

if (msg.equals("")) {
    System.out.println(laTrace.toString());
}
```

Envoyer une position au service web :

```java
String msg = PasserelleServicesWebXML.connecter(pseudo, mdpSha1);
msg = PasserelleServicesWebXML.envoyerPosition(pseudo, mdpSha1, unPointDeTrace);
```

## Tests

- `laureline/testsunitaires` : tests JUnit des classes `Point`, `PointDeTrace`, `Trace`, `Utilisateur` et de la passerelle des services web.
- `laureline/testsvisuels` : programmes `main` pour vérifier à la main les passerelles de fichiers et de services web.

## Mises à jour de Java

Le workflow `.github/workflows/migration-java.yml` vérifie chaque lundi si une nouvelle version de Java (JDK Eclipse Temurin) est sortie :

- **version majeure** : une version à la fois, avec mise à jour de `.classpath`, `.java-version` et de ce README, et les recettes de migration d'OpenRewrite quand il y en a une ;
- **correctif** : mise à jour de `.java-version`.

Le bot compile le projet et lance les tests unitaires, sauf ceux du service web. Si tout passe, il fusionne sa pull request et cherche aussitôt la version suivante ; sinon, il laisse la pull request en brouillon. Il peut aussi être lancé à la main depuis l'onglet **Actions**.

## Auteur

Laureline HENAFF, dans le cadre du BTS SIO (option SLAM).
