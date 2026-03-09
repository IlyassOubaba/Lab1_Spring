# Lab 1 :  Programmation dynamique par réflexion  
_Cours : Développement JakartaEE / Spring_

##  Objectif
Ce lab a pour but de comprendre l’utilisation de la **programmation dynamique en Java** afin d’instancier des classes, injecter des dépendances et invoquer des méthodes via la **réflexion**.  
Cela permet de charger dynamiquement des classes et de configurer une application sans dépendre de la configuration statique.

---

##  Contexte
Dans le cadre du cours *Développement JakartaEE : Spring*, ce projet illustre les principes suivants :
- Création d’interfaces et implémentations.
- Injection de dépendances par réflexion.
- Mise en place d’une classe de présentation pour exécuter le projet.
- Configuration et exécution sans dépendances statiques.

---

##  Étapes du Lab

1. **Création de l’interface `IDao`**  
   Définir les méthodes d’accès aux données.

2. **Création de l’implémentation `DaoImpl`**  
   Implémenter l’interface `IDao`.

3. **Création de l’interface `IMetier`**  
   Définir les méthodes métier.

4. **Création de l’implémentation `MetierImpl`**  
   Implémenter l’interface `IMetier` et intégrer `IDao`.

5. **Création de la classe `Presentation2`**  
   Charger dynamiquement les classes, injecter les dépendances et exécuter les méthodes via la réflexion.

6. **Configuration**  
   Définir les classes à charger dans un fichier de configuration (ex. `config.txt`).

7. **Exécution du projet**  
   Compiler et lancer la classe `Presentation2`.

---

##  Configuration
Un fichier de configuration (par exemple `config.txt`) doit contenir les noms des classes à charger dynamiquement, par exemple :
dao=dao.DaoImpl
metier=metier.MetierImpl

---

## Structure

![Structure_projet_Lab_1_](https://github.com/user-attachments/assets/736487ca-33d0-4a82-bec2-b73dc8baacdc)


 ---

 ## Video Demo

 

https://github.com/user-attachments/assets/b2f75f92-463f-440f-a697-89873a618e7d


