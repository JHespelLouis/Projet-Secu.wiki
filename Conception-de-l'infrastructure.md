# Topologie

![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/4f8939b8-e3e5-4067-95b5-ffc245e69250)


# Explication du schéma

* La zone locale (LAN) est la zone la plus interne du réseau. Elle est composée des ordinateurs et des périphériques utilisés par les employés de l'entreprise.

* La zone de confiance (Trusted zone) est la zone où sont stockées les données les plus sensibles de l'entreprise, telles que les fichiers clients et les données financières. La zone de confiance est protégée par un pare-feu pour empêcher les accès non autorisés.

* La zone démilitarisée (DMZ) est composée des serveurs qui hébergent les services Web et les applications accessibles depuis l'extérieur de l'entreprise. La DMZ est séparée de la LAN et de la zone de confiance par un pare-feu.

* Internet est le réseau mondial qui connecte les ordinateurs du monde entier. Il est accessible depuis la DMZ.

Le réseau est également équipé d'un serveur DNS. Le serveur DNS est utilisé pour traduire les noms de domaine en adresses IP. Cela permet aux utilisateurs d'accéder aux sites Web et aux services en ligne en utilisant des noms de domaine plutôt que des adresses IP.

Le réseau plusieurs protocoles pour communiquer entre les différents appareils. Les protocoles les plus utilisés sont TPC/IP et UDP. TCP/IP est utilisé pour les communications de données fiables, tandis que UDP est utilisé pour les communications de données non fiables.


***

# Diagramme de flux


![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/37d64f5f-00a8-4d91-b3d3-069fd14d44f1)

* Rouge HTTPS (443) TCP
* Mauve DNS (53) UDP
* Orange DHCP (68) UDP
* Rose DHCP (67) UDP
* Bleu SMB (445) TCP
* Gris Kerberos (88) TCP
       LDAP (398) TCP
       LDAPS (636) TCP


