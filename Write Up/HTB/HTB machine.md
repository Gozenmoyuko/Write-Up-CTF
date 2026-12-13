


Il faut exploiter la faille Openssh 1.6 qui est de se connecter en tant qu'utilisateur alpine sur le serveur ssh. 

Il faut envoyer plus de 300 byte en mdp pour que l'authentification ce fasse.

Pour cela je vais générer les 300 byte en faisant : 
```python
python3 -c 'print("A"*300)'; 
```

Ceci va nous générer une chaîne de caractère de 300 A. Par la suite on copie colle et on se connecte : 

```bash
ssh alpine@ip_du_serv
```

Et on arrive bien en tant qu'utilisateur alpine.

![](Write%20Up/img/Pasted%20image%2020261213214543.png)


Essayons de listé les fichiers disponible sur cet utilisateur.

![](../img/Pasted%20image%2020261213214657.png)

Essayons de voir ce qu'il y a dans le fichier .mozilla


![](../img/Pasted%20image%2020261213214733.png)

Essayons de voir ce qu'il y a dans profiles.ini

![](../img/Pasted%20image%2020261213214843.png)

On peut voir que cela va chercher des profils dans zentara.default. Allons investiguez un peu.

![](../img/Pasted%20image%2020261213214933.png)

On peut remarquer qu'il y a plusieurs logins.json sans accès restreint. Essayer de voir ce que contient le logins.json puisqu'on peut le lire grâce aux droits. 


![](../img/Pasted%20image%2020261213215143.png)

On peut remarquer qu'il y a un encrypted Username et encryptedPassword. Il est plus simple de voir que le password est sur la forme de base64 avec le == à la fin qui est signe d'en encodage en base64.

Essayons de le décoder : 


Username : 

![](../img/Pasted%20image%2020261213215355.png)


Password : 

![](../img/Pasted%20image%2020261213215318.png)


Maintenant essayons de ce connecter avec ses logins sur l'utilisateur en ssh (bob) : 

![](../img/Pasted%20image%2020261213215459.png)

Bingo ! Essayons de lire le user.txt maintenant : 

![](../img/Pasted%20image%2020261213215521.png)

Parfait on à notre premier flag. 

Maintenant il faut le deuxième
