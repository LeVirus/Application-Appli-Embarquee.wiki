Page de guarde
sommaire
Rappel du cahier des charges (CDC).

L'objectif de ce projet est de réaliser une application de reconnaissance d'objet sur système embarqué.
Le matériel étant un raspberry pi commandant un robot avec 4 roues motrices via les GPIO. 
Une caméra sur le robot permet de capturer de la vidéo et de la streamé sur un appareil Android.
La vidéo doit être analyser via une bibliothèque afin de reconnaitre des objets.
Le robot doit être controlé par un appareil Android via un raspberry pi(roues motrice + controle mouvement caméra).
  

Ce dernier précisera les objectifs du projet et contiendra les digrammes UML
suivants :
- Diagrammes des exigences fonctionnelles,
- Diagramme des cas d’utilisation en phase d’exploitation.
Solutions retenues et proposées pour coller au plus près au CDC.

Le système d'exploitation utilisé pour le raspberry pi est raspbian. La bibliothèque de controle des GPIO est WiringPi.
Le langage C++ a été utilisé coté raspberry pi pour tous les modules.
Opencv a été utilisé pour la reconnaissance d'objet(module machine learning).
L'application android implémente la reconnaissance vocale afin de transmettre les instructions aux raspberry.


- Configuration système et réseau,
- Gestion des ressources matérielles (capteurs, GPIO...),
- Architecture logicielle montrant les relations entre composants et leur
communication.
Vous pouvez toujours dans un esprit gestion de projet établir un diagramme des classes
(UML) le cas échéant.
3.
4.
Diagramme de Gantt*
*On se limitera à un diagramme de Gantt qui répertorie toutes les tâches accomplies
pour mener à bien le projet. Vous indiquerez la date à laquelle ces tâches ont été
effectuées (La date de début et la date de fin de chaque tâche et la date de début et
la date de fin du projet dans son ensemble).
5. Difficultés et problèmes rencontrés avec leurs résolutions (techniques,
organisationnels, conceptuelles..),

Opencv est chiant a utilisé

6. Conclusion générale.
7. Annexes significatives pour la compréhension de certaines parties du rapport.
