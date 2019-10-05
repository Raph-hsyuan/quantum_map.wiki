### Scheme d'architecture
![Architecture Logicielle](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/dessin_Architecture.jpg?raw=true)

### Description de l'architecture
#### Terminal utilisateur - Employé
  * Obtenir des informations sur l'environnement ：Force du signal de balise RSSI et numéro d’appareil UUID, ainsi que pression atmosphérique actuelle
  * Sélectionnez l'emplacement physique réel actuel
  * Upload des données sur le serveur
> Prendre en charge plusieurs utilisateurs pour collecter des données en parallèle, et les télécharger séparément. Enfin, le serveur traite tous les données.

#### Terminal utilisateur - Client
  * Téléchargez le modèle pré-formé à partir du serveur
  * Obtenir des informations sur l'environnement ：Force du signal de balise RSSI et numéro d’appareil UUID, ainsi que pression atmosphérique actuelle
  * Calculer les informations de localisation en utilisant le modèle pré-formé
> Appel du modèle formé sur le terminal client pour estimer la position actuelle, ce qui peut réduire la pression du serveur

#### Serveur principal
  * Recueillir des informations à partir de terminaux utilisateur et construire des ensembles de formation
  * Sauvegardez l'ensemble de formation sur une base de données externe
  * Enregistrez les données fréquemment consultées, telles que les données cartographiques, les informations professionnelles et les informations de la classe, dans une base de données locale
  * Envoyez des ensembles de formation vers d'autres plates-formes cloud pour la formation, sans utiliser les ressources du serveur principal.
> Nous utilisons l’EC2 d’Amazon. La taille de la mémoire est soumise à certaines exigences, mais la configuration requise pour le processeur n’est pas élevée.

#### Base de données locale
  * Stocker des données cartographiques, des informations commerciales, des informations de classe
> Nous utilisons Redis, une base de données basée sur la mémoire qui se lit rapidement et qui convient pour stocker les données fréquemment consultées. Il peut être utilisé comme cache de serveur.

#### Base de données externe
  * La base de données externe est utilisée pour sauvegarder l'ensemble de formation et le point de contrôle de formation, ce qui est pratique pour poursuivre la formation du modèle à l'avenir.

#### Plateforme Machine Learning
  * Former le modèle de positionnement de chaque carte
  * Renvoyer le modèle formé et le check point au serveur principal
> La plate-forme de formation dans le cloud coûte cher, compte tenu de la faible fréquence de formation, nous décidons d'utiliser la facturation ponctuelle Amazon SageMaker
  



