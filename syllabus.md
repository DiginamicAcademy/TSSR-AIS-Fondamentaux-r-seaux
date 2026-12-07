# Syllabus : Les fondamentaux des réseaux

## 1. Fiche signalétique

| | |
| --- | --- |
| Intitulé du module | Les fondamentaux des réseaux |
| Titres visés | TP Technicien supérieur systèmes et réseaux (RNCP42463), niveau 5, délivré par le Ministère du Travail et des Solidarités. TP Administrateur d'infrastructures sécurisées (RNCP37680), niveau 6, délivré par le Ministère du Travail et des Solidarités. |
| Bloc optionnel visé | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Mode de déroulement | Présentiel, distanciel ou mixte |
| Encadrement | Formateur ou formatrice |

## 2. Public visé

Le module s'adresse aux apprenants de deux titres professionnels :

- le TP Technicien supérieur systèmes et réseaux (RNCP42463, niveau 5), parcours TSSR ;
- le TP Administrateur d'infrastructures sécurisées (RNCP37680, niveau 6), parcours AIS.

Il constitue la mise en jambe commune aux deux parcours. Il pose les notions de réseau, d'adresse IP, de nom de domaine et de chemin des données sur lesquelles s'appuient les modules suivants. Aucun bloc optionnel n'est visé.

## 3. Prérequis

Aucun prérequis de connaissances, en dehors de l'usage courant d'un ordinateur.

Pour la seconde partie, consacrée à la pratique, chaque apprenant dispose d'un poste sous Windows, Linux ou macOS avec un terminal. Les commandes utilisées affichent des informations et ne modifient pas la configuration du poste.

## 4. Objectifs pédagogiques et contribution au bloc

À la fin du module, l'apprenant ou l'apprenante sait :

1. Expliquer ce qu'est un réseau et décrire le chemin qui mène d'une machine à Internet.
2. Expliquer pourquoi Internet est un réseau de réseaux, et ce qui le compose physiquement.
3. Distinguer les trois portées d'une adresse IP : la machine, le réseau local, Internet.
4. Décrire une adresse IPv4 et une adresse IPv6, et expliquer pourquoi IPv6 existe.
5. Expliquer le rôle d'un nom de domaine sur Internet, et celui d'un domaine local en entreprise.
6. Lire une adresse IPv4 et son masque.
7. Retrouver les adresses IP de sa machine et le chemin suivi par ses paquets, sous Windows, Linux et macOS.

### Contribution aux titres visés

Le module travaille les compétences suivantes, et elles seules :

| Titre | Bloc | Compétence travaillée | Contribution du module |
| --- | --- | --- | --- |
| RNCP42463, TP Technicien supérieur systèmes et réseaux | BC02, Exploiter les éléments de l'infrastructure | Exploiter un réseau IP | Le module fait lire une adresse IPv4 et son masque, distinguer les adresses privées et publiques, suivre la traduction d'adresse et retrouver les paramètres réseau d'un poste. |
| RNCP37680, TP Administrateur d'infrastructures sécurisées | BC01, Administrer et sécuriser les infrastructures | Administrer et sécuriser les infrastructures réseaux | Le module établit les notions de réseau local, d'adressage, de traduction d'adresse, de DNS et de frontière entre réseau interne et Internet sur lesquelles reposent l'administration et la sécurisation d'une infrastructure réseau. |

Les autres compétences des deux titres ne sont pas travaillées par ce module.

## 5. Programme minuté

Le module se déroule sur une demi-journée, de 9h00 à 12h30. La pause déjeuner suit de 12h30 à 13h30.

### Demi-journée du matin, de 9h00 à 12h30

| Horaire | Durée | Séquence | Contenu |
| --- | --- | --- | --- |
| 9h00 - 9h10 | 10 min | Accueil et objectifs | Présentation du module, des objectifs et du déroulement ; tour de table sur les expériences de réseau. |
| 9h10 - 9h35 | 25 min | Chapitre 1, Qu'est-ce qu'un réseau ? | Équipements du réseau local, rôle de la box, de l'opérateur et d'Internet ; chemin complet d'une information. |
| 9h35 - 10h00 | 25 min | Chapitre 2, Internet, un réseau de réseaux | Réseaux indépendants, points d'échange, datacenters, relais de contenus et câbles sous-marins. |
| 10h00 - 10h30 | 30 min | Chapitre 3, L'adresse IP | Trois portées de l'adresse, traduction d'adresse, écriture d'une adresse IPv4 et d'une adresse IPv6. |
| 10h30 - 11h00 | 30 min | Chapitre 4, Le nom de domaine | Rôle du DNS, arbre des noms, acteurs du domaine, domaine local d'entreprise et sécurité. |
| 11h00 - 11h15 | 15 min | Pause | |
| 11h15 - 11h35 | 20 min | Chapitre 5, Une adresse IPv4 à la loupe | Lecture des quatre octets, du masque et du réseau ; décision d'un envoi direct ou par la passerelle. |
| 11h35 - 12h00 | 25 min | Chapitre 6, Trouver ses adresses IP | Manipulations sur le poste : adresses, passerelle, adresse publique et boucle locale sous Windows, Linux et macOS. |
| 12h00 - 12h20 | 20 min | Chapitre 7, Traceroute | Principe du compteur de relais, lancement de la commande et lecture d'une trace. |
| 12h20 - 12h30 | 10 min | Chapitre 8, Conclusion | Schéma d'ensemble, points à retenir, commandes du module et questions de vérification. |

## 6. Méthodes pédagogiques

Le module alterne des apports courts et des exercices à chaque chapitre. La correction des exercices est masquée : l'apprenant cherche la réponse avant de la consulter.

La première partie, avec les chapitres 1 à 4, construit les notions. La seconde, avec les chapitres 5 à 7, les met en pratique sur la machine de chaque apprenant. La conclusion, au chapitre 8, les synthétise.

Les manipulations se font dans un terminal, sous Windows, Linux ou macOS, avec des commandes qui ne modifient pas la configuration du poste. Le formateur ou la formatrice anime les échanges, répond aux questions et s'appuie sur les profils expérimentés pour illustrer les notions par des cas de terrain. En présentiel, les manipulations sont accompagnées en salle. À distance, elles sont guidées par visioconférence, avec un temps de vérification individuelle. Le rythme peut être adapté aux besoins du groupe dans les horaires prévus.

## 7. Moyens

- Support de cours : chapitres et diapositives du module, exercices et corrections.
- Poste de travail sous Windows, Linux ou macOS avec un terminal et une connexion Internet, pour les manipulations.
- En présentiel : salle équipée d'un vidéoprojecteur et d'une connexion réseau.
- À distance : outil de visioconférence et outil d'évaluation en ligne ou LMS pour le dépôt des supports et le suivi.
- Encadrement par un formateur ou une formatrice, en présentiel ou à distance selon le mode retenu.
- Le module peut se dérouler en présentiel, en distanciel ou en mode mixte.

## 8. Modalités d'évaluation

L'évaluation est formative et se déroule tout au long du module :

- les exercices de fin de chapitre, avec correction masquée, permettent à l'apprenant de vérifier sa compréhension ;
- les manipulations des chapitres 6 et 7 sont observées et corrigées au fil de l'eau ;
- les questions de vérification du chapitre 8 servent de bilan collectif.

Le module ne comporte pas d'épreuve certificative propre. La validation des compétences des titres visés relève des modalités d'évaluation de chaque titre.

## 9. Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Le mode retenu est annoncé avant le début du module, avec les consignes de connexion et le matériel nécessaire.

Les personnes qui rencontrent une difficulté d'accès aux contenus ou aux manipulations peuvent en faire part à l'organisme de formation. Les adaptations possibles sont étudiées au cas par cas : supports agrandis ou en texte, temps supplémentaire, accompagnement à distance.

## 10. Ressources

### Chapitre 1, Qu'est-ce qu'un réseau ?

Le chapitre part de deux ordinateurs reliés par un câble, puis du réseau local et de ses équipements. Il suit ensuite le trajet de la box à l'opérateur, de l'opérateur aux points d'échange et aux câbles sous-marins, jusqu'au serveur d'un site.

Il contribue à l'objectif 1, "Expliquer ce qu'est un réseau et décrire le chemin qui mène d'une machine à Internet" : il fournit le vocabulaire des équipements et la chaîne complète que les chapitres suivants détaillent.

### Chapitre 2, Internet, un réseau de réseaux

Le chapitre explique qu'Internet est formé de dizaines de milliers de réseaux indépendants qui utilisent le protocole IP. Il décrit les points d'échange, les datacenters, les relais de contenus et les câbles sous-marins qui transportent le trafic entre les continents.

Il contribue à l'objectif 2, "Expliquer pourquoi Internet est un réseau de réseaux, et ce qui le compose physiquement" : il nomme les infrastructures et les accords qui relient les réseaux, et prépare la lecture des temps de réponse d'une trace.

### Chapitre 3, L'adresse IP

Le chapitre montre que chaque paquet porte l'adresse de son expéditeur et celle de son destinataire. Il distingue les trois portées de l'adresse IP, explique la traduction d'adresse de la box, l'écriture d'une adresse IPv4 et d'une adresse IPv6, et les raisons de l'épuisement d'IPv4.

Il contribue aux objectifs 3 et 4, "Distinguer les trois portées d'une adresse IP" et "Décrire une adresse IPv4 et une adresse IPv6, et expliquer pourquoi IPv6 existe" : il donne les repères qui permettent de classer une adresse et de comprendre le passage d'IPv4 à IPv6.

### Chapitre 4, Le nom de domaine

Le chapitre présente le nom de domaine comme un annuaire qui traduit un nom en adresse IP. Il décrit l'arbre des noms, les bureaux d'enregistrement et les registres, le DNS réparti, puis le domaine local d'une entreprise et les précautions de sécurité qui l'entourent.

Il contribue à l'objectif 5, "Expliquer le rôle d'un nom de domaine sur Internet, et celui d'un domaine local en entreprise" : il relie le nom, l'adresse et l'annuaire, et montre pourquoi les noms internes ne sont pas visibles depuis Internet.

### Chapitre 5, Une adresse IPv4 à la loupe

Le chapitre décompose une adresse IPv4 en quatre octets et explique le rôle du masque. Il montre comment déduire le réseau d'une adresse, comment reconnaître deux machines du même réseau et comment une machine choisit entre l'envoi direct et la passerelle.

Il contribue aux objectifs 3 et 6, "Distinguer les trois portées d'une adresse IP" et "Lire une adresse IPv4 et son masque" : il prolonge la distinction des portées par le calcul du réseau et donne à l'apprenant les moyens de lire une adresse et son masque.

### Chapitre 6, Trouver ses adresses IP

Le chapitre est un travail pratique guidé sur la machine de l'apprenant. Il fait afficher les adresses IPv4 et IPv6, le masque, la passerelle et l'adresse publique sous Windows, Linux et macOS, puis classer ces adresses selon leur portée.

Il contribue aux objectifs 3 et 7, "Distinguer les trois portées d'une adresse IP" et "Retrouver les adresses IP de sa machine et le chemin suivi par ses paquets, sous Windows, Linux et macOS" : il fait passer la distinction des portées du modèle à l'observation directe sur le poste.

### Chapitre 7, Traceroute

Le chapitre explique le principe du compteur de relais, fait lancer traceroute ou tracert vers plusieurs destinations et apprend à lire une trace : adresses, noms, temps de réponse et étoiles.

Il contribue aux objectifs 1, 2 et 7 : il rend observable le chemin décrit au chapitre 1, relie les temps de réponse aux distances et aux câbles sous-marins du chapitre 2, et fait retrouver le chemin suivi par les paquets de sa machine.

### Chapitre 8, Conclusion

Le chapitre rassemble le schéma d'ensemble du module, les points à retenir, le tableau des commandes et un questionnaire de vérification.

Il contribue aux objectifs 1 à 7 : il synthétise les notions du module et permet à l'apprenant de vérifier qu'il sait les restituer et les appliquer.

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.0.1.
- Référentiel RNCP consulté le 7 décembre 2026 : fiche RNCP42463 (https://www.francecompetences.fr/recherche/rncp/42463/) et fiche RNCP37680 (https://www.francecompetences.fr/recherche/rncp/37680/).
