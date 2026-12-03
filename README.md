# TP1-Linux-TCP-IP
## Point A :
### Q1. Qu'est-ce qu'un NAT ?
Le NAT (Network Address Translation) est un mecanisme qui permet à plusieurs appareil d'un réseau privé de partager une adresse IP pour communiquer à internet. Le NAT est generalement implémenté sur un routeur ou une box internet. Quand un appreil envoie des données vers internet, le routeur remplace l'adresse IP source par son adresse IP publique. Quand un appreil reçoit des données, le routeur remplace l'IP publique par l'IP privé de l'appreil.
### Q2. Quelle est la différence entre Bridge et NAT ?
En Nat, la machine virtuel utilise son propre reseau privé. En Bridged, la machine virtuel utilise le même réseau que le PC hote.
## Point C :
### Q3. Quelle(s) commande(s) utilisez pour obtenir ces informations (sur la machine Host – Windows et sur la machine virtuelle – linux) ?
#### Machine Host – Windows :
##### ipconfig :
Affiche les caractéristique réseaux de la machine.

<img width="661" height="545" alt="image" src="https://github.com/user-attachments/assets/2483c6bb-61c6-4b36-a183-48802086a07f" />

#### Machine virtuelle – linux :
##### sudo ifconfig :
Affiche les caractéristique réseaux de la machine. (Le sudo donne les droit administrateur)

<img width="641" height="310" alt="image" src="https://github.com/user-attachments/assets/9bfa9863-330b-4876-9bf2-ab85d35383ea" />

### Q4. Qu'observez-vous après avoir Pinger l'hôte depuis la VM et inversement ?  
#### Ping depuis Windows à Linux :

<img width="656" height="241" alt="image" src="https://github.com/user-attachments/assets/deae10a8-381e-468d-b9c5-d9213ca5dbfb" />

#### Ping depuis Linux à Windows :

<img width="508" height="161" alt="image" src="https://github.com/user-attachments/assets/3d60a1fb-60d1-4144-bf50-90c6ede3d2dd" />

### Q5. A quoi sert la commande "ping" ?  Par quel réseau transitent les paquets de requêtes/réponses des "ping" entre ces 2 machines ? Quel est le protocole associé au la commande « ping » ? 
La commande ping permet de tester l'atteignabilité d'une machine au niveau IP. Elle utilise le protocole ICMP (Internet Control Message Protocol). La machine testée répond si elle est atteignable.
### Q6. Où se situe ce réseau ? 

### Remarque/Question : A quoi devez-vous prêter attention lorsque vous effectuez une manipulation qui nécessite des droits administrateurs sous linux ? 

## Point C :
### Q7. Quelle est la différence entre le package « telnetd » et « telnet » ? 
alt 7 pour |
### Q8. Quel est le port lié à au service / application telnet  

### Q9. A l’aide de Wireshark, pouvez-vous visualisez le nom de l’utilisateur (login) et le mot de passe ? Justifiez votre réponse.  

### Q10. A l’aide de Wireshark, pouvez-vous visualisez le nom de l’utilisateur (login) et le mot de passe ? Justifiez votre réponse.

### Q11. Pouvez-vous ouvrir une session telnet avec l'utilisateur root ?

### Q12. Pourquoi cela pourrait-il être dangereux ?

### Q13. Quels sont l'utilité et les avantages/inconvénients de telnet ? 

### Q14. Quels sont l’utilité et les avantages/inconvénients de ssh? 

### Q15. En illustrant votre propos au moyen de captures Wireshark, expliquez pourquoi telnet est bloqué par la plupart des firewalls et pourquoi SSH a quasiment totalement remplacé telnet aujourd’hui. 
