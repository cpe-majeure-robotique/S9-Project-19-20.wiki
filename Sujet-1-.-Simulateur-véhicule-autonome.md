# Créer un environnement de simulation d'un véhicule autonome avec pygame 

![sim](https://github.com/cpe-majeure-robotique/S9-Project-19-20/blob/master/images/car_sim2.png?raw=true)

**Nouveau:** [Template de code](https://gitlab.com/m0rph03nix/autonomous_vehicule_simulator)


## Objectifs

Créer un simulateur de véhicule sous pygame

## Technologies
* Python, pygame
* Simulation
* Robotique mobile
* Option: CAN-bus

## Déroulement

Démarrez avec ce [tuto](http://rmgi.blog./pygame-2d-car-tutorial.html) 

Révisez les [bonnes pratiques](https://python.sdv.univ-paris-diderot.fr/15_bonnes_pratiques/)  (PEP 8) de développement python

Créez votre projet avec l'architecture suivante : 
- Créez une classe World pouvant spawner les objets suivant sur un damier (idéalement à partir de la segmentation d'une image) :
	- Road
	- SideWalk (optionnel)
	- Building 
	- People (optionnel)
	- Vehicule (optionnel)


- Créez une classe Vehicule avec
	- Une classe DrivingSystem : Gérer la capaticité de déplacement du véhicule (accélérer, freiner, tourner) avec en retour la vitesse, les tours/minutes, et la boite de vitesse (point mort, 1, 2, ...)
	- Une classe Lighting : Ajoutez au véhicule les clignotants droite et gauche, feux de croisement, feux de route.
	- Une classe Sensing : 
		- Une classe ImageSegmentation : remonte une information de haut niveau de l'environnement (dans un champ de vision limité, l'angle de vue de chaque obstable spawné dans World)
		- Une classe Ranger : Remonte la distance en mètres aux obstacles sur chaque face du véhicule
	- Une classe Design permettant de charger différents design de véhicule
	- Une classe CanBus (optionnel) : Encapsuler l'API du véhicule dans des trames CAN J1939 + trames spécifiques  
                - can-utils  
                - [python-can](https://github.com/hardbyte/python-can/)  
                - [J1939](https://github.com/benkfra/j1939)  

- Créez un cas simpliste de simulation d'un véhicule "Vehicule" autonome dans un univers "World". Le déplacement du véhicule ne se limitera pas à la résolution du damier. 

## Informations complémentaires
### Contraintes
* Compatibilité Ubuntu 14.04 (PC de l'école)
* Compatibilité Python 3.5
* Conformité PEP8
### Usage recommandé
* Usage des outils d'intégration continue de GitLab

## Bibliographie