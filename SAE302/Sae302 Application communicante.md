

Cette SAÉ est très longue et touche à la programmation orienté objet comme événementielle avec Flask, mais aussi à la mise en place d'un environnement d'entreprise et de sa sécurité.

Le but est de créer une application Web de supervision qui permet de consulter l'état des disques d'un parc de serveur : le fichier `/etc/fstab` va nous fournir la liste des points de montage de chaque machine, la commande `df` va nous fournir quant à elle leurs statistiques d'utilisation telle que les blocs totaux, utilisés et libres etc...


![](doc_techniques/SAÉ3.02%20_%20Solution%20centralisée%20de%20consultation%20de%20statistiques%20disque.pdf)


Toutes les informations techniques sont juste au-dessus dans le PDF. 

Je tiens à remercier Monsieur Eric Würbel pour cette SAÉ qui nous apprend rigueur, patience et d'être méthodique, car oui, si on regarde bien, cette SAÉ reste d'un niveau assez poussé sur la variété des domaines.


Pour cette SAÉ, j'ai pensé à une topologie qui ressemblerait à cela : 

![](img/SAE302_Daniel_JORGE_SILVA.png)

Nous avons au milieu notre serveur avec notre serveur Web Flask qui tourne, mais aussi différents programmes qui vont se lancer qui sont des programmes de fonctions Python, par exemple la gestion d'utilisateur dans un fichier puis un autre, etc... Pour faire en sorte que le code principal ne soit pas trop lourd.

À notre niveau d'étude actuel, il faut savoir faire en sorte de proposer des solutions optimisées et d'avoir un esprit critique, c'est pour cela que j'ai imaginé cette topologie et cette façon de faire, mais il est possible que ce ne soit pas la meilleure. Celle-ci peut être menée à changer si je trouve qu'il manque quelque chose ou si une option, un cheminement de pensée s'avère être une erreur de conception.


Pour ce faire, je vais commencer par configurer nos serveurs qui se situent dans le réseau machine.

Je vais utiliser l'image d'une autre SAÉ qui est la SAÉ203 qui était aussi sur de l'administration système. Nous allons faire la configuration réseau mais aussi la création d'un nouvel utilisateur pour notre SAÉ. 



On va donc changer notre fichier /etc/passwd pour créer notre utilisateur. 


![](img/Pasted%20image%2020261108200217.png)

Comme nous pouvons le voir, à la fin du fichier j'ai rempli les différents champs demandés par le fichier /etc/passwd. Pour ceux qui ne sont pas habitués, ou pour vous rappeler des champs, voici une liste des champs de /etc/passwd : 


```bash
champs1:champs2:champs3:champs4:champs5:champs6:champs7
utilisateur:mot_de_passe:id_util:id_groupe:gecos:repertoire_util:shell
```


***NB** : le champ gecos est un champ qui sert d'information générale sur l'utilisateur, ce champ ne peut pas contenir les caractères ":" même si celui-ci prend la valeur comme une chaîne de caractères*


Maintenant nous allons créer son groupe, mais aussi son répertoire utilisateur. Pour cela, on fait : 

Création du répertoire utilisateur :

```bash
mkdir /home/sae302
```

Création du groupe : 

Pour la création du groupe il faut se rendre dans le fichier : 

```bash
nano /etc/group
```


À la fin du fichier, nous allons rajouter la ligne : 

```bash
sae302:x:1001:sae302
```

Ici je crée le groupe sae302 et à l'intérieur (le dernier champ) je rajoute l'utilisateur qui se nomme sae302.

À NE JAMAIS FAIRE :

Il ne faut pas changer soi-même le /etc/shadow car cela peut poser des problèmes de syntaxe et donc casser l'authentification, et un champ vide peut permettre à quelqu'un de se connecter sans mot de passe. C'est pour cela que nous allons utiliser `passwd`.


Maintenant que nous avons configuré cela, nous allons rajouter le mot de passe pour notre nouvel utilisateur.

```bash
sudo passwd sae302
```


Maintenant, on va changer de type de configuration. Nous allons faire la configuration réseau de nos machines virtuelles.



Avant de continuer, nous allons régler les droits sur notre répertoire, car sinon l'utilisateur sae302 ne pourra tout simplement pas écrire dans son propre répertoire et cela compliquera notre connexion ssh si on souhaite envoyer des données via ssh.


Pour ce faire, nous allons mettre faire : 
```bash
sudo chown sae302:sae302 /home/sae302
```

Maintenant le répertoire appartient bel et bien à l'utilisateur et au groupe sae302. 

Il faut qu'on gère les droits sur le répertoire, on va donc appliquer les droits suivant : 

 ```bash
 sudo chmod 750 /home/sae302
 ```

![](img/Pasted%20image%2020261115161845.png)

On peut remarquer que nos droits se sont bel et bien appliqués.


Voici la configuration du hosts sur notre serveur :

![](img/Pasted%20image%2020261108210228.png)


Nous allons rajouter la résolution DNS dans le fichier `/etc/resolv.conf`

Pour ce faire, on fait : 

```bash
sudo nano /etc/resolv.conf
```

Et nous allons rajouter la ligne suivante : 
```bash
nameserver 192.168.122.1
```


![](img/Pasted%20image%2020261115162448.png)


Voici le contenu des fichiers de configuration du hostname : 

![](img/Pasted%20image%2020261108211323.png)



Voici un type de configuration possible au niveau des adresses IP mais aussi du masque de sous-réseaux et de la passerelle associée.

![](img/Pasted%20image%2020261108211510.png)

Dès lors que vous venez de configurer les différents paramètres IP il faut relancer le service "networking". 


```bash
sudo systemctl restart networking
```

Si vous avez des problèmes lors de la relance du service, regardez le journalctl -xeu pour voir l'erreur et vérifiez les 4 paramètres IP, c'est très important ! 


Maintenant il suffit de cloner la VM pour pouvoir avoir les mêmes configuration. Pour ce faire, je vais utiliser l'option graphique en faisant: 

clique droit puis cloner puis je change le nom : 

Attention pour les cloner il faut que les machines soit arrêter. 

![](img/Pasted%20image%2020261115165726.png)

Voici à quoi ressemble l'interface graphique pour le clonage depuis qemu. Maintenant il faut savoir que vous n'aurez pas à changer d'adresse MAC puisque lors de la création du clone de la VM celui-ci sera fait automatiquement.

Point à noter, il vous faudra, si vous souhaitez modifier les utilisateurs, repasser par les étapes précédentes pour changer leurs mots de passe, par exemple, mais aussi changer l'adresse IP en faisant comme auparavant nano /etc/network/interfaces

Il faut que toutes les machines aient des IP différentes, si ceci n'est pas respecté, il risque d'y avoir des confusions d'adresse IP et donc cela nous posera des gros soucis.

Prenez en note le fait que chaque système embarque un fichier qui s'appelle machine-id et qui se trouve dans : `/etc/machine-id`, puisque nous clonons nos machines celui-ci peut avoir les mêmes valeurs, si c'est le cas alors la séquence de commande suivante doit être faite pour éviter quelconques problèmes.

```bash
sudo rm /etc/machine-id
```
Ceci permet de supprimer le machine-id actuel. 

Par la suite : 

```bash
sudo systemd-machine-id-setup
```

Pour vérifier que celles-ci sont bel et bien différentes, taper la commande : 

```bash
cat /etc/machine-id
```

Sur toutes vos machines, vous devriez voir celles-ci être différentes des autres.


![](img/Pasted%20image%2020261115170704.png)

On peut remarquer qu'après la séquence de commande, les machines-id sont différentes.


Maintenant, il faut savoir que sur nos serveurs, il n'y a pas de serveur ssh qui est déjà configuré ni installé. 

Il va falloir installer sur chacun d'entre eux le serveur ssh pour pouvoir s'envoyer les informations ou même juste pour établir une connexion entre notre serveur central et ceux situés dans la zone des réseaux machines.


Il va falloir donc tout d'abord installer le paquet sur chacun de nos serveurs, mais aussi il va falloir l'installer pour la machine client. Pour ce faire, on fait : 

```bash
sudo apt update && sudo apt install openssh-server
```

Maintenant que le paquet est installé, nous allons créer un utilisateur dédié à la supervision, que nous nommons `supervision`. Il ne détiendra aucun privilège d’administration. Nous nous plaçons en effet dans le contexte d’une entreprise, où les solutions mises en place doivent être sécurisées. Ce compte sera le seul utilisé par le serveur central pour se connecter par clé SSH et lire les informations de disque. Nous procédons ainsi pour limiter les conséquences d’un vol de la clé SSH : l’attaquant qui s’en servirait n’obtiendrait aucun droit d’administration sur le serveur. Il s’agit du principe du moindre privilège, bien connu en cybersécurité et en administration système.

Pour me baser sur le moindre privilège, on va donc restreindre la clé SSH. Par conviction de suivre les recommandations de l'ANSSI, je me suis basé sur leurs PDF open source qui se trouvent sur cette page : https://messervices.cyber.gouv.fr/documents-guides/NT_OpenSSH.pdf

Sinon vous pouvez le suivre sur en dessous. 


![](doc_techniques/NT_OpenSSH.pdf)


Aller dans la rubrique 4.2.2 Séparation des privilèges dans lequel le moindre privilège est rappeler pour le sshd. Pour l'application sur un compte et la clé aller dans la rubrique 4.3.1 et au 4.3.4


Ce que je vais donc faire, c'est de restreindre les actions de la clé SSH pour autorisé seulement le pull du fichier /etc/fstab vers notre serveur central et de pouvoir le traiter en local.

Cela permettra donc d'éviter la redirection de port + le pivoting vers nos autres serveur. 


Je vais continuer à utiliser nos utilisateur sae302 pour le pull et la connexion ssh vers nos serveur distant car nous leurs avons restreint l'accès à la commande sudo comme le demande l'ANSSI en terme de sécurité.


Nous allons générer une clé ssh restreinte comme je l'avais déjà expliquer donc pour ce faire : 

Selon les recommandations de l'ANSSI il faut utiliser une clé du type : ed25519, celle-ci nous allons la créer sans mot de passe. Car oui si on lui met un mot de passe ssh va attendre que quelqu'un tape le mot de passe et donc notre application Flask ne pourra pas se faire automatiquement.

Voici la commande pour la génération de la clé sur le serveur centrale : 

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_supervision -N ""
```

Ici -N permet de mettre automatiquement le mot de passe, j'aurais pu le mettre directement après la commande mais au moins comme ça vous pouvez comprendre ce que je fais en direct.


Maintenant que nous avons fait cela, nous allons préparer les environnements de chaque serveur en leurs passant en premier un script qui va permettre de collecter les données du fichier /etc/fstab et de lancer la commande df.

Pour ce script je vais l'appeler collecte.sh et celui-ci contiendra le code suivant : 

```bash
#!/bin/bash
echo "FSTAB : "
cat /etc/fstab
echo "Commande DF : "
df -P -k
```

Il faut savoir que ce fichier collecte.sh nous allons le mettre dans le fichier réserver au script de développement par un administrateur pour la restriction qui est : /usr/local/bin/collecte.sh 

Maintenant je vais le faire pour chacun des serveurs.

On oublie pas de changer les droits dans le fichier en faisant : 

```bash
chmod 755 /usr/local/bin/collecte.sh
```


Et aussi on fait en sorte que le script soit exécutable : 

```bash
chmod +x /usr/local/bin/collecte.sh
```

Maintenant sur chacun de nos serveur on va créer le dossier .ssh pour pouvoir établir la connexion depuis l'extérieur et pouvoir enfin faire notre clé restreinte dans le authorized_key.

```bash
mkdir .ssh
```

Maintenant avant d'envoyer notre clé on va sur le serveur centrale et on va préparer la clé restreinte avec les commandes.

Il faut savoir qu'en début de ligne de notre clé ssh il est possible de mettre command="nos commande" pour pouvoir restreindre à un type de commande.

Pour avoir une version stable et une version modifier je vais copier notre .pub et modifier la nouvelle version restreinte. 

![](img/Pasted%20image%2020261207204643.png)

Comme on peut le voir, ici je restreint les commande à /usr/local/bin/collecte.sh avec l'option de ne pas pouvoir forward les différentes informations comme le port mais aussi le X11 (graphique) et les agents ni pty qui permet potentiellement à un attaquant de faire spawn un shell sur nos serveur.

Maintenant que la clé restreinte est faite, nous allons la copier sur nos serveur. 

Pour ce faire, on va taper la commande pour les différent serveurs : 

```bash
scp authorized_key_restreinte sae302@192.168.122.10 #On change selon l'ip qu'on souhaite ici je fais pour serveur1
```

Maintenat pour se connecter on va devoir utiliser l'option -i qui permet de spécifier une clé pour l'authentification en ssh. 

```bash
ssh -i .ssh/id_supervision sae302@192.168.122.10
```

On peut voir que la connexion est bien établie, maintenant nous allons faire la même manipulation d'envoie de la clé sur les autres serveurs.

![](img/Pasted%20image%2020261207205748.png)

On peut bel et bien voir que cela lance le script automatiquement et que celui-ci renvoie le résultat qu'on récupérera via subprocess dans python comme on à pu le voir dans les TP Flask et SQLAlchemy.


Maintenant nous allons devoir faire la partie avec python et récupérer tout via sql alchemy.

J'utiliserais subprocess pour la récupération de la sortie de la connexion ssh.

J'ai commencer à faire le script dans site_gestion qui s'appel recup_info.py

J'ai réussi via subprocess à récupérer la sortie maintenant il faut bien la traiter.


Voici le script qui permet de récupérer les informations en ssh. Ce script n'est pas terminer puisqu'il devra être modifier lorsqu'on va configurer nos base de donnée et qu'on va faire en sorte de rajouter des hôtes dynamiquement pour la surveillance : 

```python
#!/bin/env python

import subprocess

class Recuperation : 
    n = 0

    def __init__(self,script_recup) : 
        assert isinstance(script_recup , str) , "Erreur de type, il faut que la récupération se fasse bien"

        self._recup = script_recup
        Recuperation.n += 1
        
        
    def exec_recup(self) : 
        commande = self._recup.split(" ")
        result = subprocess.run(commande,capture_output=True, text=True)

        bon_result = result.stdout.strip()
        bon_result = bon_result.split("Commande DF :",1)
        fstab = bon_result[0]
        df = bon_result[1]
        
        liste_fstab = []
        for ligne in fstab.splitlines() : 
             if ligne.startswith("#") or ligne.startswith("FSTAB") : 
                 continue
             else : 
                 colonnes = ligne.split()
                 liste_fstab.append({
                 "peripherique" : colonnes[0],
                 "point_montage" : colonnes[1],
                 "type_fs" : colonnes[2],
                 "options" : colonnes[3],
                 "dump" : colonnes[4],
                 "pass" : colonnes[5]
                 })

              
        liste_df = []
        for ligne in df.strip().splitlines()[1:] : 
            colonnes = ligne.split()
            if len(colonnes) >= 6 : 
                liste_df.append({
                    "sys_fichier" : colonnes[0],
                    "bloc_totaux" : int(colonnes[1]),
                    "bloc_utilises" : int(colonnes[2]),
                    "bloc_libres" : int(colonnes[3]),
                    "pct_utilise" : colonnes[4]
                 })

        return f"Sortie Fstab : {liste_fstab} \n \n Sortie DF : {liste_df}\n"
        #print(fstab)

#        bon_result = str(result)

 #       bon_result = bon_result.strip()
  #      bon_result.split("{")
#        print(bon_result)

def main() : 

    #Faire depuis un paramètre flask la supervision d'application

    user = "sae302"
    hotes=[f"{user}@192.168.122.10",f"{user}@192.168.122.11",f"{user}@192.168.122.12"] #Veuillez entrer les users ssh et les ip des machines à monitoré leur(s) /etc/fstab


    cle_ssh = f"/home/{user}/.ssh/id_supervision" # Rentrer le chemin vers la clé ssh

    for hote in hotes : 
        script_de_recup = f"ssh -i {cle_ssh} {hote}"
        
        recup = Recuperation(script_de_recup) 
        
        print(recup.exec_recup())

if __name__ == "__main__" :
    main()

```

J'ai rajouter un petit attribut de classe n qui permet de savoir combien de site on supervise à la création d'un objet de la classe Recuperation.

Avant de passer à la conception du site, je vais créer et sécuriser la base de données pour l'utilisateur. 

Pour cela si ce n'est pas déjà le cas on va installer les paquets pour l'installation  de mariadb : 

`sudo apt update && sudo apt install -y mariadb-server libmariadb-dev`


Et pour plus tard nous aurons besoin de flask-sqlalchemy , flask et mariadb. 

Pour ce faire nous allons faire : 

```python
pip install flask flask-sqlalchemy mariadb
```


Maintenant que cela est fait, nous allons initialisé notre base de donnée mariadb. 

Pour une installation sécurisé et rapide on peut taper la commande : 

```bash
sudo mariadb-secure-installation
```
Puis pour le UnixSocket = N et le reste vous appuyez sur Y pour accepter.

Ne perdez pas le mot de passe de l'utilisateur root.

Maintenant nous allons passer à la création de la base de donnée. 

Pour cela on se connecte en tant que root sur le serveur mariadb : 

```bash
mariadb -u root -p
```

Le -p permet de mettre un prompt dans lequel il faut saisir le mot de passe. C'est important de le mettre, car on pourrait mettre le mot de passe directement dans la commande mais n'oubliez pas que les commandes saisie dans le shell peuvent être enregistrer dans le fichier .bash_history et donc voir le mot de passe en clair.

Notre but ici va d'être de créer la table, de restreindre les accès et enlever l'utilisateur 'root'@'localhost' pour éviter que si quelqu'un réussi à s'introduire dans notre serveur central et réussi à faire de l'escalade de privilège celui-ci est un accès total à notre base de donnée mariadb.


```sql
CREATE DATABASE supervision_db ;
CREATE USER 'flask_sae302'@'localhost' IDENTIFIED BY 'mettre_un_mot_de_passe';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX ON supervision_db.* TO 'flask_sae302'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Maintenant nous allons créer notre utilisateur admin et supprimer l'utilisateur root.


```sql
CREATE USER 'dbadmin_sae302'@'localhost' IDENTIFIED BY 'mettre_un_mot_de_passe';
GRANT ALL PRIVILEGES ON *.* TO 'dbadmin_sae302'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;

```

Il est important de mettre  WITH GRANT OPTION sinon notre utilisateur ne pourra pas mettre de droit. 

Avant de supprimé l'utilisateur root nous allons essayer de nous connecter à notre nouvelle utilisateur : 

```
mariadb -u dbadmin_sae302 -p
```

Dès que vous pouvez vous connectez cela veut dire que vous pouvez enlever l'utilisateur root. 


```sql
DROP USER 'root'@'localhost';
```

Pour la SAE, je vais me baser sur le TP flask + sqlalchemy et prendre à peu près la même base.

J'ai donc imaginé quelques choses du genre : 

 ```
 site_gestion/
├-- config.py
├-- run.py
├-- recup_info.py
└-- app/
    ├-- __init__.py
    ├-- droits.py          
    ├-- models/
    │   ├-- __init__.py
    │   └-- supervision.py     
    ├-- auth/                  
    │   ├-- __init__.py
    │   └-- routes.py
    ├-- stats/                 
    │   ├-- __init__.py
    │   └-- routes.py
    ├-- serveurs/              
    │   ├-- __init__.py
    │   └-- routes.py
    ├-- montages/              
    │   ├-- __init__.py
    │   └-- routes.py
    ├-- users/                 
    │   ├-- __init__.py
    │   └-- routes.py
    └-- templates/
        ├-- base.html
        ├-- login.html
        ├-- stats.html
        ├-- serveurs.html
        ├-- montages.html
        └-- users.html
 ```


Explication : 

Le dossier app va être ici notre application web avec les différents services qu'on va mettre à dispositions par la suite j'ai penser à un fichier droits.py comme demander qui sera gérer par le système de bits à bits 1,3,7 pour savoir le droit de l'utilisateur.


- auth va nous permettre de faire la connexion et déconnexion des comptes.
- stats va nous permettre de consulté les disques
- serveur va nous permettre de gérer les serveurs
- montages va nous permettre de gérer les points de montages
- users va nous permettre de gérer les utilisateurs 
- templates va nous permettre de créer nos différentes pages de notre site web



Je vais tout d'abord passer à la conception du config.py. 

config.py va nous permettre de faire la connexion sur notre serveur de base de donnée via SQLALCHEMY. 

Mais un problème se pose, c'est que lorsqu'on souhaite faire la conception d'un site et que l'ont fait une connexion via SQLALCHEMY nous avons souvent le mot de passe en claire dans le SQLALCHEMY_DATABASE_URI. Pour ce faire, je suis aller voir une solution donc pour la connexion à ma base je souhaite avoir une clé cryptographique symétrique pour pouvoir établir la connexion sur la base de donnée mariadb.  Cette solution s'appel fernet et nous allons la voir ensemble.

On va donc stocker générer notre clé cryptographique, l'écrire sur un fichier via python et dans notre config on lira et on déchiffre pour le mettre dans l'url.


Pour la génération de la clé on fait : 

Tout d'abord on installe le module cryptography : 

```python
pip install cryptography
```

Avant de générer on va créer un dossier pour la création de notre clé et pour pouvoir au mieu la restreindre d'accès. 

```bash
mkdir -p /etc/site_gestion
```

Par la suite, nous allons générer notre clé directement dans notre cmd en faisant la chose suivante : 

```python
python3 -c "
from cryptography.fernet import Fernet
cle = Fernet.generate_key()
open('/etc/site_gestion/bdd.key', 'wb').write(cle)
f = Fernet(cle)
print('MDP_CHIFFRE =', f.encrypt(b'MDP_BDD')) #Mettre le mot de passe de connexion au compte flask_sae302
"
```

On restreint maintenant le clé pour que personne ne puisse y avoir accès car cela  donnerais à n'importe qu'elle attaquant la possibilité de récupérer la clé et donc d'accéder à la base de donnée.

```bash
chown -R sae302:sae302 /etc/site_gestion 
chmod 700 /etc/site_gestion 
chmod 600 /etc/site_gestion/bdd.key
```

Maintenant, cela va nous montrer un mot de passe chiffrer que l'ont va mettre dans notre script qui commence par `gAAAAA` qui est le prefix de l'encryptage fernet

Donc c'est partie pour faire le code de notre config.py

Pour voir à quoi ressemble le code, aller sur le repo et regarder le code de config.py. 

Maintenant passons à notre `app/__init__.py`

Celui-ci va nous permettre de relier toute les fonctions de notre site web en enregistrant les blueprints de notre application. 

Pour voir le code, aller dans app puis dans aller dans le `__init__.py` 

Maintenant nous allons faire le code app/droits.py, celui-ci est très simple, sont but est de regarder les droits par rapport à l'accès d'une page, nous allons avoir une fonction qui se nommera verifier_acces, celui-ci prendra en paramètre une page et récupéra les informations de connexion de notre utilisateur.

Par informations je précise rapidement, nous allons récupérer les droits de l'utilisateur actuel et nous allons vérifier s'il se situe dans une liste ou une valeur de droit.

Par exemple, pour ceux qui voudront accéder a une page tel que "stats" alors il suffira que la personne est les droits ayant pour int [1, 3, 7] si c'est le cas alors il pourra accéder à la page. Puis pour gestion, celui-ci devra avoir un int de [3,7] et pour la page admin 7. Si c'est condition de droit ne sont pas réunis alors il ne pourra pas accéder à la page et donc au service dédier.

Pour ce faire, je vais utiliser des noms que je vais mettre dans mon app/models/supervision.py que l'on fera juste après.

Je vous invite à aller voir le code dédier.

Maintenant on fait notre app/models/supervision.py

Celui-ci va permettre d'associé à des class les différentes tables de notre base de donnée mariadb et de pouvoir créer des colonnes, les gérers, ajouter, supprimer, modifier etc...

J'ai déjà développer avec des explications sur les lignes intéressantes, je vous invite à aller la voir.


Puis pour le run.py il y a aussi les explications dédier dans le script lui même.

Maintenant, on va faire nos 5 blueprints.

Pour chacun de nos blueprints (dossier endpoint qui va nous permettre de faire une action) nous allons avoir un `__init__.py` qui va nous servir à exporter notre blueprint en dehors du dossier et de le donner à `app/__init__.py`. Lorsque cela est fait, nous allons faire les fichiers routes.py, pour une facilité de compréhension, ils s'appellent routes.py car pour moi il y a une routes qui mène à chaque service de notre site. Sachant que notre site à plusieurs service, je sais donc que routes.py du dossier stats va être mon code de gestion des statistiques des points de montage, et ainsi de suite.


Voici la structure de nos blueprints pour exporté. 

`les fichier __init__.py des dossiers stats etc...`

```python
from app.[nom_du_dossier].routes import [nom_bp] #Ici le entre [] il faut changer par les noms

blueprints = [nom_bp] #Ici il faut garder les crochets comparer à avant.
```

Attention, il ne faut pas le faire sur le `__init__.py` du models, car celui-ci détient notre supervision et donc le init servira juste à qu'il soit détecter comme un package importable.
Puis qu'il ne gère aucune page web et aucun blueprint.


Après avoir fait nos différents blueprints nous allons faire maintenant la partie sur les scripts. 

Pour le premier script que je vais faire c'est le app/auth/routes.py, celui-ci va permettre de faire nos fonction login et logout. (voir le code source pour mieux comprendre avec des commentaires)

Maintenant passons au routes.py de app/stats puisque lorsque nous nous connecter cela nous renvoie vers la fonction de stats.index que je vais donc développer maintenant. 

Maintenant un problème se pose, c'est que si on souhaite que l'application soit réutilisable pour un autre utilisateur, il faut que celui-ci puisse mettre le sa propre clé ssh mais aussi sont ssh_user par lequel il souhaite se connecter. 

Je vais donc rajouter deux variables dans le config.py pour qu'il puisse se faire et on va importer current_app de la librairie flask qui va nous permettre de récupérer les données que l'ont souhaite qui sont dans le config.py (voir les deux fichiers)

Maintenant que nous avons fait les modifications, nous pouvons simplement continuer à coder nos autre service, nous allons passer au `app/serveurs/routes.py` qui va ajouter un serveur ou d'en supprimé un, nous allons utiliser le module ipaddress qui va nous permettre de gérer facilement les adresse IPs. (voir le code source dédier)

Après avoir fait le serveurs/routes.py nous pouvons maintenant nous attaquer au app/montages/routes.py, celui-ci va permettre d'ajouter des montages que nous souhaitons suivre, en supprimé et récupérer les informations dédier via mon script recup_info.py

Après avoir fini (voir code source dédier). 

Il nous suffit maintenant de faire app/users/routes.py

Celui-ci va nous permettre de faire la gestion des utilisateurs dans la base de donnée, supprimer un utilisateur rajouter tout en vérifiant les droits d'un utilisateur via verifier_acces.

Demain on continuera le app/users/routes.py

Maintenant, terminons avec le script de gestion des utilisateurs. 
	
Pour le script users je vais faire 3 fonctions, une qui se nommera index qui servira à ajouter un utilisateur et de vérifier s'il existe déjà via un try et un except. 

Une fonction qui se nomme edit comme sont nom l'indique on modifie les données d'un utilisateur via notre class User qui se situe dans models/supervision.py et une fonction delete qui va permettre de supprimer un utilisateur.

Pour la facilité de gestion je ferais un menu déroulant dans lequel je vais récupérer les données via User.query.all() et Role.query.all() pour récupérer tout les utilisateurs possibles et leurs rôles pour afficher dans le menu déroulant. Cela permettra facilement de trouver l'utilisateur qu'on souhaite modifier les informations ou supprimer. 


Maintenant que tout cela est fait, nous allons passer rapidement au fichier hml qui seront nos templates pour nos pages html.

Pour les pages html, j'ai décider d'appeler base.html ce qu'on pourrait voir comme index.html pour suivre au mieux le TP3 Python Flask + SQLAlchemy pour me facilité au niveau de la compréhension.


Après avoir fait un peu de HTML, on peu faire le CSS rapidement.

Maintenant passons à la mise en place d'un token CSRF mais aussi de l'anti XSS possible dans notre code. 

Pour cela, on va rajouter deux lignes qui sont : 

```python
SESSION_COOKIE_HTTPONLY = True 
SESSION_COOKIE_SAMESITE = 'Lax'
```

On le rajoute dans  le config.py, cela permet de dire qu'on souhaite protéger les cookies de nos utilisateurs pour que celle-ci ne puisse pas être victime de cookie hijacking, autrement dis, depuis du javascript les cookies ne seront pas renvoyer, personne ne peux accéder au cookie qui se trouve dans le DOM JavaSript comme document.cookie. 

Pour le cookie SAMESITE avec un paramètre de LAX interdit au naviagateur d'envoyer les cookies de session à une source  externe tel que les webhooks etc... 

Après avoir fait cela, nous allons  modifier un peu notre fichier droits.py pour y incorporé deux fonction, generate_csrf() qui va permettre de générer un token anti csrf et une fonction verifier_csrf() qui va  permettre de vérifier le token anti csrf de l'utilisateur.

Pour cela, on va devoir rajouter dans les imports request mais aussi abort qui va permettre de renvoyer un code de page HTML comme 403. Et nous devront csrf_token= generer_csrf() dans le render_template et ajouter un champs caché avec `<input type="hidden" name=csrf_token >` Dans le formulaire POST


Lorsqu'on aura fait cela, il faudra rajouter dans  chacun des fichiers, lorsqu'une request POST est effectué l'appel de verifier_csrf() pour vérifier l'authenticité de l'action.

Pour la sécurisation, je me suis basé sur deux sources de la même organisation qui est l'Owasp. 

Pour le management de session, car oui j 'ai oublier de le dire, mais via la librairie python secrets nous allons créer un jeton, l'Owasp conseil 16 caractère hexadécimaux et 32 si on veut avoir une grande entropie. 

https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

