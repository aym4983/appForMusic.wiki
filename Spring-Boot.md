1. Lancer l'application dans Eclipse
1. Lancer les tests d'intégration dans Eclipse
1. Le profil  de test

## Lancer l'application dans Eclipse

Depuis mars, Eclipse intègre un terminal en ligne de commande qui peut être lancé directement à la racine du projet.  
Pour cela, clique droit sur le projet, puis show in / terminal.  
Pour lancer le serveur, taper ensuite :  
`mvn spring-boot:run -Dspring.profiles.active=dev`  
Ensuite, lancer n'importe quel navigateur puis accéder à localhost:8080/appForMusic.  

  Le profil dev est défini dans application-dev.properties. Il contient entre autre les infos de connections de base de données propres à chaque développeur. **Attention à supprimer ce fichier de la gestion de conf après l'avoir récupéré !**  

### Déboguer l'application :

Aller dans Debug Configurations, puis créer une nouvelle Remote java Application. Dans connection properties, définir ensuite localhost (host) et 8000 (port).  
Valider la configuration (apply) mais ne pas la lancer immédiatement. Il faut revenir dans le terminal et lancer `mvnDebug spring-boot:run -Dspring.profiles.active=dev`  
La console va se mettre en attente, et on peut ensuite lancer la configuration de débogage précédemment créée.



