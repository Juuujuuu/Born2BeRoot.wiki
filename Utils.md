https://www.hostinger.fr/tutoriels/introduction-au-script-bash-avec-exemples

------
cron est un programme qui permet aux utilisateurs des systèmes Unix d'exécuter automatiquement des scripts, des commandes ou des logiciels à une date et une heure spécifiée à l'avance, ou selon un cycle défini à l'avance.

`minute hour day_of_month month day_of_week command_to_run`
soit pour nous : 
`*/10 * * * * /usr/local/bin/monitoring.sh`

https://vitux.com/how-to-setup-a-cron-job-in-debian-10/

------
`netstat`, pour « network statistics », est une ligne de commande affichant des informations sur les connexions réseau, les tables de routage et un certain nombre de statistiques dont ceux des interfaces, sans oublier les connexions masquées, les membres multicast, et enfin, les messages netlink. 

https://fr.wikipedia.org/wiki/Netstat

----
`awk` permet d'appliquer un certain nombre d'actions sur un fichier
https://www.shellunix.com/awk.html

----
`wall` est une commande Unix abréviation de "Write to all", qui affiche un message à tous les utilisateurs connectés.

----- 
* L’architecture de votre système d’exploitation ainsi que sa version de kernel. : 
`uname -a`

* Le nombre de processeurs physiques.
`grep -c ^processor /proc/cpuinfo | wc-l`

* Le nombre de processeurs virtuels :
(_Un processeur virtuel est la représentation d'un coeur de processeur physique pour le système d'exploitation d'une partition logique utilisant des processeurs partagés._)
`grep -c ^processor /proc/cpuinfo | wc-l`

* La mémoire vive disponible actuelle sur votre serveur ainsi que son taux d’utilisation sous forme de pourcentage.
`free -m`

* La mémoire disponible actuelle sur votre serveur ainsi que son taux d’utilisation sous forme de pourcentage.
`free -m`

* Le taux d’utilisation actuel des processeurs sous forme de pourcentage.
`df`

* La date et l’heure du dernier redémarrage.
`who -b` | awk '{print $3" "$4}'

* Si LVM est actif ou pas. (Logical Volume Manager)
`lsblk | grep lvm`

* Le nombre de connexions actives.
`netstat` | grep "ESTABLISHED" | wc -l

* Le nombre d’utilisateurs utilisant le serveur.
`who | wc -l`

* L’adresse IPv4 de votre serveur, ainsi que son adresse MAC (Media Access Control).`
Adresse IPv4 : `ip -c a | grep "inet" | awk '{print $2}'
Adresse Mac : `ip -c a | grep "link/ether | awk '{print $2}'

* Le nombre de commande executées avec le programme sudo.
grep 'sudo' /var/log/auth.log | wc -l



***


### SCRIPT FINAL 

`#!/bin/bash
arc=$(uname -a)
pcpu=$(grep -c ^processor /proc/cpuinfo | wc-l)
vcpu=$
mem=$(free -m)
dsk=$
lboost=$(who -b` | awk '{print $3" "$4})
lvm = 
co=$(netstat | grep "ESTABLISHED" | wc -l)
user=$(who | wc -l)
ip=$(ip -c a | grep "inet" | awk '{print $2})
mac=$(ip -c a | grep "link/ether | awk '{print $2})
sudo=$(grep 'sudo' /var/log/auth.log | wc -l)


wall " #Architecture: $arc
#CPU physical: $pcpu
#vCPU: $vcpu
#Memory Usage: 
#Disk Usage: 
#CPU Load: 
#Last Boot: $lboost
#LVM use : 
#Connexions TCP: $co ESTABLISHED
#User log: $user
#Network: $ip ($mac)
#Sudo: $sudo"
`



