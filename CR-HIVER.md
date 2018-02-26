Résumé des vacances :

* Suppression des classes Sequence et Echantillonnage qui étaient peu utiles, les deux attributs sont séparés et appelés distinctement dans chaque fonction. Modification des programmes en conséquence. [COMMIT](https://github.com/Franckyi/Simulation-Telecom/commit/622f95859f968f4bd746a0807c61a473157b1b3c)
* Ajout du fichier fichier.py qui permet de lancer une simulation à partir d'un fichier au format [JSON](https://www.json.org/). [COMMIT](https://github.com/Franckyi/Simulation-Telecom/commit/f2b7239cd987c9031521e2a774d43c86925eaa68)
* Création d'une interface graphique. Oui, c'est du Java. :disappointed: Nous avons jugé que nous n'avions pas les capacités nécessaires en création d'interface graphique en Python, ni le temps d'apprendre à réaliser ces interfaces graphiques en Python en temps voulu. Ainsi, nous avons opté pour une interface graphique en Java avec le framework JavaFX sur lequel nous avons déjà travaillé cette année dans le module de Programation Orientée Objet.
[Etant donné que l'interface graphique est indépendante du projet Simulation Télécom, elle se situe sur un autre repository.](https://github.com/Franckyi/Simulation-Telecom-UI) Vous y trouverez le code source de l'application ainsi qu'une vidéo de démonstration ! Cependant les comptes-rendus resteront ici.

Il nous reste deux semaines et demies pour finir ce qu'il nous reste à faire, à savoir :
* Terminer le module affichage.py avec l'affichage des spectres, diagrammes de l'oeil, constellations
* Commencer le module canal.py avec la gestion du bruit et le filtrage
* Ajouter la QAM dans le module modulation.py
* Peaufiner l'interface graphique