### Wi-Fi

Un réseau Wi-Fi distinct pour les patients. Ce réseau serait isolé du réseau privé et ne serait accessible qu'aux patients.  
Le pare-feu du cabinet serait configuré pour autoriser le trafic entre le réseau Wi-Fi des patients et Internet mais pas entre le réseau Wi-Fi des patients et le réseau privé.  
Nous aurions choisi le protocole WPA3 car protocole plus récent et plus sécurisé que WPA2.  

          * Cryptage: WPA2 utilise le cryptage AES-CCMP, tandis que WPA3 utilise le cryptage AES-GCM. AES-GCM est plus récent et plus sécurisé qu'AES-CCMP.

          * Authentification: WPA2 utilise la clé pré-partagée (PSK), tandis que WPA3 utilise l'authentification simultanée des égaux (SAE). SAE est plus 
            sécurisé que PSK.

          * Protection contre les attaques par force brute: WPA2 est vulnérable aux attaques par force brute, tandis que WPA3 est plus résistant aux 
            attaques par force brute.

***

### VPN

Un VPN pour fournir un accès Internet sécurisé aux employés qui travaillent à distance. Il doit être connecter à notre réseau privé. Nous aurions utilisé OpenVPN comme protocole de sécurité car moins complexe à configurer qu'IPsec, plus flexible et plus performant. Nous pourrions utiliser une authentification à deux facteurs (2FA) qui obligerait les utilisateurs à entrer un code unique en plus de leur mot de passe.​
