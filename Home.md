
# Rapport de troubleshooting DNS

- **Étudiant :** Kamga Noubissi Césaire
- **Date :** 27/11/2026
- **Cours :** Réseaux informatiques
- **Usage des IAGs :** Aide à la correction et la conversion en format markdown.

---

# 1. Bug Report

## 1.1 Présentation de l'environnement

Le travail a été réalisé dans un environnement réseau simulé avec GNS3. La simulation représente le réseau d'une entreprise appelée.

L'infrastructure contient plusieurs équipements et serveurs :

- Un routeur et un switch.
- Des ordinateurs clients.
- Un serveur DHCP.
- Un serveur DNS Resolver.
- Un serveur DNS SOA.
- Des serveurs Web et Mail.

Le réseau utilise le sous-réseau `192.168.0.0/24`.

**Figure 1 :** Topologie du réseau dans GNS3.

<img width="452" height="369" alt="519590182-f5b217fe-685f-4973-958c-ab8fae0c0608" src="https://github.com/user-attachments/assets/3f2a464c-6bda-4984-b364-b4e128839edd" />


## 1.2 Description du problème

En utilisant le poste `direction`, j'ai constaté plusieurs problèmes.

Premièrement, le poste ne recevait pas automatiquement d'adresse IP. Ensuite, même après avoir obtenu une adresse IP, il était toujours impossible d'accéder à Internet et à l'intranet de l'entreprise (`www.woodytoys.lab`).

Le but de ce dépannage est donc de comprendre pourquoi ces problèmes se produisent et de trouver les corrections nécessaires pour rétablir le fonctionnement du réseau.

---

# 2. Collecte des symptômes

Pour commencer, j'ai effectué plusieurs tests afin de comprendre d'où venait le problème. J'ai commencé par vérifier la configuration du poste client avant de passer aux différents serveurs.

## 2.1 Vérification de l'adresse IP du poste client

J'ai commencé par exécuter la commande suivante sur le poste `direction` :

```bash
ip addr
```

Cette commande permet de voir les interfaces réseau et les adresses IP configurées sur la machine.

**Résultat obtenu :**

Le poste ne possédait pas d'adresse IP sur son interface réseau.

**Figure 2 :** Vérification de la configuration IP du poste direction.

J'ai donc pensé que le problème pouvait venir du serveur DHCP, puisque c'est lui qui est chargé de distribuer automatiquement les adresses IP aux machines du réseau.

## 2.2 Vérification du serveur DHCP

Je suis ensuite passé sur le serveur DHCP pour vérifier si le service était bien démarré.

Pour cela, j'ai utilisé la commande :

```bash
service isc-dhcp-server status
```

**Résultat obtenu :**

Le service DHCP était arrêté.

**Figure 3 :** État du service DHCP.

![DHCP arrêté](<img width="519" height="48" alt="image" src="https://github.com/user-attachments/assets/d2e31624-1885-4ca8-9cd3-54db03d801d5" />)

Cela explique pourquoi le poste `direction` ne recevait pas d'adresse IP.

J'ai donc démarré le service DHCP, puis je suis retourné sur le poste client pour vérifier s'il avait reçu une adresse IP.

**Figure 4 :** Adresse IP obtenue après le démarrage du DHCP.

![Adresse IP](<img width="1129" height="247" alt="image" src="https://github.com/user-attachments/assets/d25598e0-1369-4182-8365-bfacd3c128f9" />)

Le poste possède maintenant une adresse IP. Le problème d'attribution automatique est donc résolu.

## 2.3 Vérification de la résolution DNS

Après avoir réglé le problème DHCP, j'ai essayé d'accéder à l'intranet de l'entreprise avec la commande :

```bash
ping www.woodytoys.lab
```

**Résultat obtenu :**

La résolution du nom de domaine échouait avec le message :

```text
Temporary failure in name resolution
```

J'ai ensuite vérifié si le poste pouvait communiquer avec le serveur DNS Resolver :

```bash
ping 192.168.0.2 -c 2
```

Cette fois, le ping fonctionnait correctement.

**Figure 5 :** Test de résolution DNS et communication avec le serveur Resolver.

![Test DNS](<img width="667" height="219" alt="image" src="https://github.com/user-attachments/assets/fd32afa3-2f0e-4965-bbe2-bbcf596f6ab2" />)

J'en ai déduit que le problème ne venait pas de la communication entre le poste client et le serveur Resolver, mais plutôt du fonctionnement ou de la configuration du service DNS.

## 2.4 Vérification du service DNS

Je me suis ensuite connecté au serveur DNS Resolver pour vérifier l'état du service.

J'ai utilisé la commande :

```bash
service named status
```

**Résultat obtenu :**

Le service DNS était arrêté.

**Figure 6 :** Vérification du service DNS.

![DNS arrêté](INSERER_IMAGE_6)

J'ai donc démarré le service avec la commande :

```bash
service named start
```

**Figure 7 :** Démarrage du service DNS.

![DNS démarré](INSERER_IMAGE_7)

Après cette opération, j'ai effectué de nouveaux tests. Cependant, le problème de résolution DNS n'était pas encore complètement réglé.

J'ai donc continué les vérifications au niveau de la configuration du serveur DNS.

---

# 3. Identification et description du problème

Après les premières vérifications, j'ai constaté que les services DHCP et DNS n'étaient pas les seuls responsables du problème. Il y avait également des erreurs dans les fichiers de configuration DNS.

## 3.1 Première erreur : mauvaise configuration de la récursion DNS

J'ai commencé par examiner le fichier de configuration du serveur DNS :

```bash
cat /etc/bind/named.conf
```

En regardant la configuration, j'ai remarqué une erreur dans la règle `allow-recursion`.

La configuration autorisait le réseau suivant :

```conf
allow-recursion {
    192.168.1.0/24;
    127.0.0.1/32;
};
```

Le problème est que le réseau utilisé dans notre infrastructure est `192.168.0.0/24` et non `192.168.1.0/24`.

Les machines du réseau n'étaient donc pas autorisées à effectuer des requêtes DNS récursives.

**Figure 8 :** Configuration initiale avec la mauvaise adresse réseau.

![Configuration incorrecte](INSERER_IMAGE_8)

Pour corriger cette erreur, j'ai remplacé l'adresse du réseau par la bonne :

```conf
allow-recursion {
    192.168.0.0/24;
    127.0.0.1/32;
};
```

**Figure 9 :** Configuration corrigée.

![Configuration corrigée](INSERER_IMAGE_9)

Cette modification permet aux machines du réseau d'utiliser le serveur DNS Resolver pour effectuer leurs recherches DNS.

## 3.2 Deuxième erreur : configuration du serveur SOA

Après cette première correction, j'ai effectué de nouveaux tests.

J'ai constaté que le serveur Resolver pouvait communiquer avec le serveur SOA (`192.168.0.3`), mais que la résolution du nom de domaine ne fonctionnait toujours pas.

**Figure 10 :** Test de communication avec le serveur SOA.

![Test SOA](INSERER_IMAGE_10)

J'ai donc décidé de vérifier la configuration du serveur SOA.

En examinant les autorisations, j'ai constaté qu'il fallait adapter la règle `allow-query` pour permettre les requêtes DNS nécessaires.

La configuration présentée après correction dans le rapport est :

```conf
allow-query { any; };
```

**Figure 11 :** Configuration du serveur SOA après modification.

![Configuration SOA](INSERER_IMAGE_11)

Cette modification permet au serveur SOA d'accepter les requêtes DNS des clients autorisés par cette règle, notamment celles provenant du serveur Resolver.

---

# 4. Proposition de solution

Après avoir identifié les différentes erreurs, j'ai appliqué plusieurs corrections pour rétablir le fonctionnement du réseau.

Voici un résumé des problèmes rencontrés et des solutions appliquées :

| Problème rencontré | Solution appliquée |
|---|---|
| Le poste direction ne reçoit pas d'adresse IP. | Démarrage du service DHCP. |
| Le service DNS est arrêté. | Démarrage du service BIND9. |
| Mauvaise adresse réseau dans `allow-recursion`. | Remplacement de `192.168.1.0/24` par `192.168.0.0/24`. |
| Problème d'autorisation des requêtes sur le serveur SOA. | Modification de la règle `allow-query`. |

## 4.1 Vérification finale

Après avoir effectué les corrections, j'ai repris les tests sur le poste `direction`.

L'objectif était de vérifier que :

- Le poste possède bien une adresse IP.
- Le serveur DHCP fonctionne correctement.
- Le serveur DNS est accessible.
- Les noms de domaine internes peuvent être résolus.
- L'accès aux ressources externes fonctionne.

Les derniers tests présentés dans le rapport montrent que la résolution DNS et l'accès aux ressources du réseau sont rétablis.


