# Fonctionnalités à implémenter

- L'utilisateur doit être capable de sélectionner un déchet et la poubelle où elle l’a jeté pour gagner (ou pas) des points de fidélité
  - Créer une entité `User` représentant un utilisateur
  - Créer une entité `Bin` représentant une poubelle
  - Créer une entité `Trash` représentant un déchet
  - Créer une vue `trash.fxml` chargé d'afficher la page pour jeter des déchets
  - Créer un service `TrashService` contenant toutes les fonctions pour jeter des déchets
    - Créer une fonction `putTrashInBin` dans le `TrashService` chargé de mettre un déchet dans une poubelle
    - ...
  - Créer un `TrashController` chargé de faire le lien entre le `TrashService` et la vue `trash.fxmlè
    
- L'utilisateur doit être capable d’accéder à une page pour convertir ses points en bons d’achats

- L'utilisateur doit être capable de voir son solde de points de fidélité

- L'utilisateur doit être capable d’accéder à une page pour enregistrer des déchets

- L'utilisateur doit être capable de rentrer ses identifiants pour se connecter à son compte

- Les informations (points, bons d’achat…) sur les utilisateurs doivent être stockées dans une base de données. Lors d’une reconnexion les informations ne doivent pas être perdues - à discuter / bonus



