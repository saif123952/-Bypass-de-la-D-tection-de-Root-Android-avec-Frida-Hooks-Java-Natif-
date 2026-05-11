# -Bypass-de-la-D-tection-de-Root-Android-avec-Frida-Hooks-Java-Natif-

Préparation de l’environnement Frida

Cette capture montre la préparation de l’environnement de travail pour Frida.
Le fichier frida-server a été renommé puis transféré vers l’émulateur Android à l’aide de la commande adb push. Les permissions d’exécution ont ensuite été configurées dans le dossier /data/local/tmp/. Enfin, la commande frida-ps -U a permis de vérifier la communication entre Frida et l’émulateur Android.
![](https://github.com/user-attachments/assets/b096466b-5950-4585-a761-ac158b8f630f)


Création du script bypass_root.js

Cette capture présente la création du fichier bypass_root.js, contenant plusieurs hooks Java utilisés pour contourner les mécanismes classiques de détection du Root Android.

Le script neutralise notamment :

Build.TAGS
File.exists
Runtime.exec
la bibliothèque RootBeer

L’objectif est d’empêcher l’application cible de détecter un appareil rooté.
![](https://github.com/user-attachments/assets/78686880-8df3-4849-808e-c459b61f5d02)


Tentative d’injection du script Frida

Cette capture montre l’exécution de la commande Frida permettant d’injecter le script bypass_root.js dans l’application cible.
Le package com.example.rootcheck est utilisé pour tenter de lancer l’application avec instrumentation dynamique via Frida.
![](https://github.com/user-attachments/assets/710aa166-bc50-4aaa-a144-13c109d1d4a2)


Erreur lors du lancement de Frida Server

Cette capture affiche une tentative de démarrage de frida-server depuis le shell Android.
Le système retourne le message :

can't execute: Is a directory

Cette erreur indique que le fichier transféré n’est pas reconnu comme un exécutable valide ou qu’un dossier a été utilisé à la place du binaire attendu.
![](https://github.com/user-attachments/assets/c83aa6b8-7669-4de6-a57b-cf2893779db1)


Lancement de l’application DIVA

Cette capture montre l’exécution de l’application DIVA dans l’émulateur Android.
DIVA (Damn Insecure and Vulnerable App) est une application volontairement vulnérable utilisée pour les travaux pratiques de sécurité mobile et les tests de pénétration Android.
![](https://github.com/user-attachments/assets/2f1cc36a-2b35-404a-89b8-355e726a068e)


Création du script bypass_native.js

Cette capture présente la création du script bypass_native.js, destiné à contourner les mécanismes de détection du Root implémentés en code natif (C/C++).

Le script intercepte plusieurs fonctions système sensibles :

open
openat
access
stat
lstat

Ces hooks empêchent l’application d’accéder à des fichiers ou chemins utilisés pour détecter la présence du Root.
![](https://github.com/user-attachments/assets/3f54ec1d-b03f-4214-b2dd-9c020cb80637)


Erreur de chemin lors du chargement des scripts

Cette capture montre une erreur provoquée par l’exécution des commandes Frida depuis le répertoire :

C:\WINDOWS\system32

Le système ne trouve pas les fichiers JavaScript nécessaires (bypass_root.js et anti_frida.js).
Le problème a ensuite été corrigé en se déplaçant vers le répertoire Desktop contenant les scripts.
![](https://github.com/user-attachments/assets/05f80c6c-744e-404b-9af4-b5b4b23c4b89)

Tentative d’attachement au processus DIVA

Cette capture présente une tentative d’attachement de Frida au processus de l’application DIVA avec la commande :

frida -U -n jakhar.aseem.diva -l bypass_root.js

Frida n’a cependant pas réussi à localiser correctement le processus cible, ce qui indique une limitation liée au mécanisme de spawn ou d’attachement dans l’émulateur Android utilisé.
![](https://github.com/user-attachments/assets/13bfc6a0-bfde-4b09-b57d-63aabcaaa866)


Conclusion 

Ce laboratoire a permis d’explorer l’utilisation de Frida pour contourner les mécanismes de détection de Root sur Android.

Plusieurs scripts Java et natifs ont été développés afin d’intercepter des fonctions utilisées par les applications pour détecter un environnement rooté. Les expérimentations ont permis de comprendre le fonctionnement des hooks Frida, l’injection dynamique de scripts ainsi que les techniques de bypass utilisées dans le domaine de la sécurité mobile.

Malgré certaines limitations techniques liées à l’émulateur et au lancement de frida-server, les différentes étapes ont permis de mettre en pratique les concepts fondamentaux du contournement des protections Android.
