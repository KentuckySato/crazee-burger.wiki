La variable `backendUrl` pointe sur la partie `server` disponible sur aircode.io. 
Le code disponible sur la plateforme retourne un `clientSecret` nécéssaire pour communiquer avec les serveurs Stripe.

# Serveur 

`Update 2024-04-13`  
J'ai migré la partie `payment` sur un serveur personnel ` stripe.crazee-burger.ksato.fr`.

## Démarrer le serveur 

Lancer le serveur via la commande suivante :  
```
pm2 start index.ts
```

Le serveur va être lancé en tâche de fond et écouté toutes les demandes clients.