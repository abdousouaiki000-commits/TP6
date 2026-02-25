TP6 – Simulation de Réservation avec Optimistic Locking (JPA + Hibernate + H2)
Description du projet

Ce projet est une application Java SE utilisant JPA (Java Persistence API) avec Hibernate comme implémentation et H2 comme base de données en mémoire.

L'objectif principal est de :

Implémenter un système de gestion de réservations de salles

Utiliser le verrouillage optimiste (@Version)

Simuler un conflit concurrent à l’aide de deux threads

Comprendre le fonctionnement des transactions JPA

Technologies utilisées

Java 8 / 17

Maven

JPA 2.2 (javax.persistence)

Hibernate 5.6

H2 Database (in-memory)

SLF4J (logging)

Architecture du projet

Structure des packages :
(voir les captture dans le fichier docs)
Modèle de données
Entités

Utilisateur

id

nom

prenom

email

Salle

id

nom

capacité

description

Reservation

id

dateDebut

dateFin

motif

utilisateur (ManyToOne)

salle (ManyToOne)

version (annotée avec @Version pour le verrouillage optimiste)

Fonctionnalités principales

Création des entités au démarrage

Persistance dans une base H2 en mémoire

Simulation de modification concurrente sur la même réservation

Gestion automatique du conflit via OptimisticLockException

Configuration JPA

Le fichier persistence.xml est situé dans :

src/main/resources/META-INF/persistence.xml

Configuration utilisée :

Provider : Hibernate

Transaction type : RESOURCE_LOCAL

Base de données : H2 in-memory

hbm2ddl.auto = create-drop

Simulation du conflit concurrent

Dans la classe App :

Une réservation est créée.

Deux threads récupèrent la même réservation.

Chaque thread modifie des champs différents.

Le premier commit réussit.

Le second déclenche une OptimisticLockException si la version a changé.

Le champ :

@Version
private Long version;

permet à Hibernate de détecter les modifications concurrentes.

Problèmes rencontrés et solutions
1. Conflit entre javax.persistence et jakarta.persistence

Problème :
Le projet mélangeait des imports javax et jakarta, ce qui provoquait :

Incompatible types

No Persistence provider found

Erreurs de compilation

Cause :
Hibernate 5 fonctionne avec javax.
Hibernate 6 fonctionne avec jakarta.
Les deux ne sont pas compatibles.

Solution :
Le projet a été standardisé en :

Hibernate 5.6

javax.persistence 2.2

Remplacement de tous les imports jakarta par javax

Mise à jour du persistence.xml en javax.persistence.*

2. No Persistence provider for EntityManager

Problème :
Erreur au démarrage indiquant qu’aucun provider JPA n’était trouvé.

Cause :

Mauvais emplacement du fichier persistence.xml

Mauvais namespace (jakarta au lieu de javax)

Dépendances Maven incohérentes

Solution :

Vérification du chemin exact :
src/main/resources/META-INF/persistence.xml

Uniformisation des dépendances Maven

Suppression complète de jakarta.persistence-api

3. Incompatible return type dans findById

Problème :
Erreur indiquant un conflit entre l’interface et l’implémentation.

Cause :
L’interface retournait Reservation
L’implémentation retournait Optional<Reservation>

Solution :
Standardisation sur :

Optional<Reservation> findById(Long id);

dans l’interface et l’implémentation.

4. Erreurs Cannot resolve symbol

Problème :
Plusieurs classes n’étaient plus reconnues après modifications.

Cause :
Suppression accidentelle des imports.

Solution :
Réajout manuel des imports nécessaires :

java.util.Optional

java.time.LocalDateTime

com.example.model.*

com.example.service.*

Commandes Maven

Compilation :

mvn clean install

Exécution :

Via IntelliJ ou :

mvn exec:java
Objectifs pédagogiques

Ce projet permet de comprendre :

Le fonctionnement de JPA

La gestion des transactions

Le rôle de l’EntityManager

La différence entre javax et jakarta

Le mécanisme du verrouillage optimiste

La gestion des conflits concurrents

Conclusion

Ce projet met en œuvre une architecture simple mais complète pour illustrer :

L'utilisation de JPA avec Hibernate

La gestion des entités relationnelles

Le contrôle de concurrence avec @Version

Les bonnes pratiques de configuration Maven
realiser par abderrahmane souaiki


Il constitue une base solide pour évoluer vers des applications plus complexes utilisant Spring Boot ou des environnements Jakarta EE.
