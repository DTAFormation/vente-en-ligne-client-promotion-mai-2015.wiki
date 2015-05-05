# Objectifs du sprint

## 1. Gestion de compte
* Inscription
 * En tant qu'utilisateur non connecté, j'ai accès à un bouton d'inscription
 * Le bouton d'inscription me redirige vers un formulaire d'inscription
 * La validation du formulaire enregistre l'utilisateur en base et notifie à l'utilisateur qu'il a bien été enregistré
* Connexion au compte
 * En tant qu'utilisateur non connecté, j'ai accès à un bouton de connexion
 * Le bouton de connexion me redirige vers un formulaire de connexion
 * La validation du formulaire permet la connexion de l'utilisateur si ses identifiants sont corrects
 * Si les identifiants sont incorrects, alors un message d'erreur apparaît
* Déconnexion du compte
 * En tant qu'utilisateur connecté, j'ai accès à un bouton de déconnexion
 * Le bouton déconnexion me redirige vers la page d'accueil
 * Une notification de déconnexion apparaît
 * Les données de sessions sont supprimées

## 2. Navigation produits
* Visualisation de la liste
 * En tant qu'utilisateur, je visualise la liste des produits.
* Visualisation des détails d'un produit
 * En tant qu'utilisateur, je peux cliquer sur un produit de la liste pour afficher ses détails.
* Ajouter un produit à mon panier
 * En tant qu'utilisateur, je peux ajouter un produit à mon panier depuis la liste des produits ou de la page détails du produit.

## 3. Gestion des achats
* Modifier mon panier
 * En tant qu'utilisateur, je peux supprimer des produits de mon panier et modifier la quantité demandée.
* Visualiser mon panier
 * En tant qu'utilisateur, je peux visualiser les produits présents dans mon panier ainsi que leur prix et la quantité demandée.
* Validation de ma commande
 * En tant qu'utilisateur, je peux valider ma commande. 
 * En tant qu'utilisateur non connecté, je suis redirigé vers le formulaire de connexion puis vers la page de paiement.
 * En tant qu'utilisateur connecté, je suis dirigé vers la page de paiement.
 * En tant qu'utilisateur connecté, lors de la validation de mon paiement, mon panier courant est supprimé.