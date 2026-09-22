# Linux - Sudo

## Sudo

Sudo allow privilege escalation by trusted user for a command in linux.

Configuration is here : `/etc/sudoers` => `visudo` command

Only users listed in `/etc/sudoers` can use `sudo`

We can limit privilege : 

``` 
# Mark can run any command
mark ALL=(ALL:ALL) ALL

# Sarah can only reboot the system
sarah localhost=/usr/bin/shutdown -r now
```

![[Kubernetes_-_CKS_17.png]]

Commands executed using sudo are executed in the used own shell and not in the root shell. Then no need to login as the root user.

We can disable the login of the root user : 

![[Kubernetes_-_CKS_16.png]]

No password to use sudo :
```
jim ALL=(ALL) NOPASSWD:ALL
```

## Visudo

Si on ne veut pas toujours avoir à mettre le mot de passe quand on fait un sudo. On peut pour un utilisateur le desactiver. 


> [!ATTENTION] Risque
> Il faut ajouter dans visudo, à la fin du fichier
> ```
> user ALL=(ALL) NOPASSWD:ALL
>```
>On peut aussi restreindre a certaines commandes :
>```
>monuser ALL=(ALL) NOPASSWD: /usr/sbin/shutdown
>```
