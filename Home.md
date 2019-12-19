Welcome to the calculette-reseaux-serveur-client wiki!

1. sur ce projet nous avons commencé par créer un serveur et un client en plusieurs étapes:
   nous avons par commencer par voir le socket en commençant avec le serveur pour ensuite en parallèle nous occuper du 
   client.

2.LE SERVEUR:Nous avons pour cela fait appel au constructeur socket. Dans le cas d'une connexion TCP, il prend les deux paramètres suivants, dans l'ordre 
                                  socket.AF_INET : la famille d'adresses
                                  socket.SOCK_STREAM : le type du socket, SOCK_STREAM pour le protocole TCP.
  ensuite nous connectons le socket.
