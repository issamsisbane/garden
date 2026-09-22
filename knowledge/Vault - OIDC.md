---
created: "2026-09-09"
---

# Vault - OIDC

Configuration via Keycloak.

Pour l'instant la configuration est faite à la main. Il faut suivre les étapes suivantes : 

## 1 - Créer le client sur Keycloak et récupèrer le client-id et le client-secret

![alt text](../ASSETS/1788968959266.png)

## 2 - Créer l'authentication method oidc sur vault

On ajoutera les éléments suivants : 

 - cocher la case "Use as preferred UI login method"
 - mettre token type en mode "default-service"
 - Ensuite on clique sur enable method et on clique sur configure

Ici on configurera les éléments suivants : 

 - Bound Issuer : "https://<keycloak-url>/realms/myrealm"
 - Default Role : "reader"
 - oidc client id : "<client-id-récupéré-sur-keycloak>"
 - oidc client secret : "<client-secret-récupéré-sur-keycloak>"
 - oidc discovery url : "https://<keycloak-url>/realms/myrealm"
 - oidc response mode : query

On clique sur save.

## 3 - Création des policies

Ensuite on va créer les policies suivantes : 

reader

```json
# Read permission on the k/v secrets
path "/secret/cubbyhole/*" {
    capabilities = ["read", "list"]
}
```

manager

```json
# admin-policy.hcl
path "*" {
  capabilities = ["create", "read", "update", "delete", "list", "sudo"]
}
```

## 4 - Création des rôles
Enfin il faut créer les rôles associés à ces policies. On ne peut pas créer de roles via l'UI de vault. Il faut donc utiliser le terminal intégré et lancer les commandes suivantes :

```bash
vault write auth/oidc/role/reader \
    allowed_redirect_uris="https://<vault-fqdn>/ui/vault/auth/oidc/oidc/callback" \
    allowed_redirect_uris="https://<vault-fqdn>/v1/auth/oidc/oidc/callback" \
    user_claim="sub" \
    groups_claim="groups" \
    role_type="oidc" \
    policies="reader" \
    ttl=1h
``` 

```bash
vault write auth/oidc/role/manager \
    allowed_redirect_uris="https://<vault-fqdn>/ui/vault/auth/oidc/oidc/callback" \
    allowed_redirect_uris="https://<vault-fqdn>/v1/auth/oidc/oidc/callback" \
    user_claim="sub" \
    groups_claim="groups" \
    role_type="oidc" \
    policies="manager" \
    ttl=1h
```

## 5 - Test de connexion

On peut maintenant se connecter à Vault via oidc, il faudra cependant spécifier le rôle que l'on veut utiliser `manager`.
