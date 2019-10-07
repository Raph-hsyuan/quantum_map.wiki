### Capteurs/équipement utilisés
- Bluetooth 5.0: Recevoir les signaux envoyées par iBeacon et s'agir à localisation intérieure

- iBeacon 5.0：Envoyer les signaux afin de proposer les information de location

- Capteur barométrique：Caculé avec les données reçues afin de calculer l'étage de l'utilisateur

- Gyroscope：Détecter l'orientation de portable afin d'économiser l'énergie

- Boussole：Détecter l'orientation de portable

- GPS (à l'extérieur)：Localisation à l'extérieur

### Front-end
![Flutter](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/flutter.png)

[Cross-plateform: Flutter](https://flutter.dev/docs)

Flutter est un framework gratuit et open source de développement natif multiplate-forme créé par Google. Flutter prend en charge le mobile (Android & iOS), ce qui nous permet donc de ne développer une application qu’une seule fois pour les différentes plateformes : IOS et Android. Flutter s’appuie sur le langage de programmation DART qui est facile à apprendre.

De plus, flutter possède une très bonne performance, ce qui nous permet de fournir une bonne expérience utilisateur à nos clients. Flutter nous propose une grande possibilité d'intégrer plus facilement des animations. En même temps, il existe beaucoup de composants Material, ce qui enrichi la possibilité de design. 

Enfin, grâce à la fonctionnalité Hot Reload du langage DART, le build des applications est très rapide, ce qui rend quasiment invisible le temps de compilation. Un autre gain de temps pour nous.

Il a un plugin qui appelle directement Tensorflow, ce qui facilite notre développement.

***
### Back-end
![Python](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/python.png)

[Back-end: Python](https://docs.python.org/3/)

Python est un langage de programmation open source avec une grande communauté. De nouveaux outils sont ajoutés en permanence à son catalogue respectif. Python fournit une approche plus générale. 

Parce que dans notre application, nous devons faire un apprentissage sur les données massives et donc nous avons besoins d'un langage avec une très bonne performance sur l'analyse de données. Et python s'agisse de langage interprété, ce qui est beaucoup plus adapté que les langages compilés pour cette domaine. Expliqué autrement, un langage interprété va permettre de visualiser directement le résultat de chaque étape de l’analyse, ce qui nous permet aussi debugger l'algorithme vitement. Un autre aspect de la chose est que le langage Python possède un ensemble d’instructions (de fonctions) déjà toutes faites et bien adaptées à l’analyse de données, d’où leur popularité en science des données. De plus, python possède de solides bibliothèques permettant d’écrire de puissants algorithmes de machine learning.

Il a une bibliothèque qui supporte Redis, ce qui facilite notre développement.
***
### Serveur Principale
![EC2](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/ec2.png)

[Serveur Principale: EC2](https://aws.amazon.com/fr/ec2/)

Amazon Elastic Compute Cloud (Amazon EC2) est un service Web qui fournit une capacité de calcul sécurisée et redimensionnable dans le cloud. Destiné aux développeurs, il est conçu pour faciliter l'accès aux ressources de cloud computing à l'échelle du Web.
L'interface simple du service Web Amazon EC2 vous permet d'obtenir et de configurer des capacités avec un minimum d'efforts. Elle vous confère le contrôle total de vos ressources informatiques et permet d'exécuter des applications dans l'environnement informatique éprouvé d'Amazon. Amazon EC2 permet d'obtenir et de démarrer des instances de serveurs en quelques minutes, puis d'augmenter ou de diminuer rapidement leurs capacités en fonction des l'évolution de vos besoins de calcul. Amazon EC2 change l'aspect financier de l'informatique en vous permettant de ne payer que pour la capacité que vous utilisez effectivement. Amazon EC2 fournit aux développeurs les outils pour construire des applications résilientes tout en évitant les scénarios de défaillance les plus courants.

***
### Plate-forme de formation
![SageMaker](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/sagemaker.png)

[Plate-forme de formation: SageMaker](https://aws.amazon.com/fr/sagemaker/?nc2=h_m1)

Amazon SageMaker permet aux développeurs et aux spécialistes des données de créer, former et déployer des modèles Machine Learning rapidement. Amazon SageMaker est un service entièrement géré qui couvre l'ensemble du flux de travail de Machine Learning pour étiqueter et préparer les données, choisir un algorithme, former le modèle, l’ajuster et l’optimiser pour le déploiement, effectuer des prévisions et prendre des mesures. Vos modèles parviennent en production plus rapidement avec moins d'efforts et à moindre coût.

Il charge à temps, ce qui est parfait pour nos besoins d'entraînement peu fréquents.

***
### Base de données locale
![Redis](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/redis.png)

[Base de données locale: Redis](https://redis.io/)

Une des principales caractéristiques de Redis est de conserver l'intégralité des données en RAM. Cela permet d'obtenir d'excellentes performances en évitant les accès disques, particulièrement coûteux sur ce plan.
Redis est très populaire, donc nous aimerions l'essayer...

***
### Base de données externe
![MySQL](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/mysql.png)

[Base de données locale: MySQL & phpmyadmin](https://phpmyadmin.online.net/index.php)

Facile à utiliser, rapide. Avec phpmyadmin on peut éditer la base de données via l'interface graphique




