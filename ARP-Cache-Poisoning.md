# Réalisation du TP

## 1.Vérifiez la connectivité de IT-01 et de RED-01 en générant du trafic vers Internet

### RED-01

<img width="690" height="433" alt="image" src="https://github.com/user-attachments/assets/9cf236aa-a17a-4c9c-b4f1-7c44b4c8fdf4" />

### IT-01

Je ne sais pas faire un ping dans la console, je vais donc voir si youtube fonctionne. 

<img width="929" height="245" alt="image" src="https://github.com/user-attachments/assets/fa53ee8d-4ce5-4586-8770-3faca3243f59" />

## 2.Affichez et analysez les tables arp de IT-01, RED-01 et de RT-01.

### RED-01

<img width="646" height="80" alt="image" src="https://github.com/user-attachments/assets/5ff3e008-b67f-40c7-8b21-3b358dba4fab" />

### IT-01

:/

## 3.Dans un fonctionnement standard quel trafic peut être intercepté par un terminal ?

Le trafic qui lui est directement destiné (unicast).
Le trafic de diffusion (broadcast) envoyé à toutes les machines du réseau.
Le trafic de multidiffusion (multicast) auquel il s'est abonné. Il ne peut pas voir le trafic échangé entre deux autres machines (comme entre IT-01 et RT-01).

## 4.Activez l’IPv4 forwarding sur IT-01.

Pour ca il faut les droit root qu'on peux avoir avec cette commande: `sudo su -`

`echo 1 > /proc/sys/net/ipv4/ip_forward`

## 5.Utilisez arpspoof sur RED-01 pour intercepter le trafic entre IT-01 et RT-01.

Nous devons ouvrir deux terminal sur RED-01 pour que ca fonctionne (les commandes doivent êtres en continus)
On doit ouvir le vnc

Pour contaminer IT-01:
```
arpspoof -i ens3 -t 10.1.0.1 10.1.0.254
``` 

Cette commande dit à la victime (10.1.0.1) que l'adresse MAC du routeur (10.1.0.254) est celle de RED-01.

<img width="661" height="154" alt="image" src="https://github.com/user-attachments/assets/9e355184-4541-415b-84ba-5c038b40422c" />


Pour contaminer le router on met dans le deuxieme terminal:

```
arpspoof -i ens3 -t 10.1.0.254 10.1.0.1
````
<img width="906" height="179" alt="image" src="https://github.com/user-attachments/assets/c6873843-dffe-4f55-bdb2-bacae969311b" />

Cette commande dit au routeur (10.1.0.254) que l'adresse MAC de la victime (10.1.0.1) est celle de RED-01.

### Table arp du router 

<img width="645" height="157" alt="image" src="https://github.com/user-attachments/assets/e04868ef-304e-4b14-88c1-efd7af39b1f0" />

Ici on voit bien qu'il y a deux fois la même adresse mac `5254.002d.54e8` (celle de RED-01) ce qui signifie que nous avons bien réussi à tromper la victime.

## 6.Comparez les deux types d'empoisonnement.

Réponse : Les deux commandes arpspoof réalisent deux empoisonnements complémentaires et nécessaires :

  1. Empoisonnement du client (IT-01) : Il redirige le trafic sortant (de IT-01 vers Internet) vers l'attaquant.
  2. Empoisonnement du routeur (RT-01) : Il redirige le trafic entrant (d'Internet vers IT-01) vers l'attaquant.

Il est crucial de réaliser les deux pour intercepter la conversation dans les deux sens (aller et retour).

## 7.Quelles sont les limitations de cette technique ?
Limites :

Fonctionne uniquement dans un réseau local (broadcast ARP).

Ne marche pas dans un réseau switché + protections ARP.

Détectable si :

ARP inspection activée

Static ARP

IDS/IPS (Snort, Zeek)

HTTPS protège le contenu (sauf si attaque SSLstrip).

## 8.Quel type d'attaque est réalisé ici ?

MITM (Man In The Middle)
via ARP Cache Poisoning
sur un réseau LAN.

## 9.Comment se protéger ?

Solutions efficaces :

Dynamic ARP Inspection (DAI) sur les switches

Port Security

ARP statique sur serveurs critiques

HTTPS partout

VPN

Détection avec IDS (Snort, Suricata, Zeek)

Segmentation du réseau