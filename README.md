# La Madone — plateforme commerciale (prototype)

## Contenu
- `index.html` : site responsive, HTML/CSS/JavaScript intégrés.
- Choix de langue : français, anglais, arabe et darija marocain.
- Présentation du restaurant, menu filtrable, panier, formulaire de réservation, demande de commande.
- Réponse d'accusé de réception dans le navigateur et préparation d'un message WhatsApp.
- Itinéraire Google Maps depuis la position actuelle (avec autorisation) ou depuis des points d'entrée de Laâyoune.
- Tableau de bord de démonstration : commandes, réservations, valeur des commandes et édition des prix.

## Mise en ligne GitHub Pages
1. Décompresser le ZIP.
2. Envoyer `index.html` à la racine du dépôt GitHub.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Ouvrir l'URL fournie par GitHub Pages.

## Configuration indispensable avant usage réel
Dans `index.html`, en haut du JavaScript :
```js
const CONFIG={
  whatsappNumber:"212XXXXXXXXX",
  restaurantAddress:"Adresse exacte de La Madone, Laâyoune, Maroc"
};
```
Remplacer le numéro par le WhatsApp officiel au format international, sans `+` ni espaces, et renseigner l'adresse exacte du restaurant.

## À valider avec le gérant
- Les plats, descriptions et prix affichés sont des exemples de démonstration, pas la carte officielle.
- Ajouter les vraies photos du restaurant et des plats dans la section `#about` et dans les cartes de menu.
- Confirmer l'adresse, les horaires, le numéro WhatsApp, les modes de service et les conditions de livraison.
- Le trajet utilise Google Maps et nécessite une adresse de destination correcte.

## Limites techniques
Cette version est un prototype front-end. Les demandes et commandes sont enregistrées dans le stockage local du navigateur pour démonstration ; elles ne sont pas envoyées vers un serveur et ne sont pas visibles par le gérant sur un autre appareil. Le tableau de bord est local et non sécurisé. Pour une exploitation commerciale, il faut ajouter un backend, une base de données, une authentification administrateur, une synchronisation des commandes, et une vraie intégration de notifications (WhatsApp Business/API ou autre). Aucun paiement en ligne n'est activé.
