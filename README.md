# Mini-projet : Reverse Proxy avec Nginx, Docker et HTTPS

## 1. Présentation du projet

Ce mini-projet consiste à mettre en place une architecture **Reverse Proxy avec Nginx**, permettant de répartir les requêtes HTTP/HTTPS entre deux serveurs Web Apache.

L'objectif est de comprendre le fonctionnement d'un reverse proxy, de comparer plusieurs méthodes de répartition de charge (Load Balancing), de sécuriser les communications avec HTTPS et de tester la tolérance aux pannes.

L'ensemble de l'infrastructure est déployé à l'aide de Docker Compose.

## 2. Objectifs

- Déployer deux serveurs Web Apache dans des conteneurs Docker.
- Configurer Nginx comme Reverse Proxy.
- Mettre en place différentes stratégies de Load Balancing.
- Sécuriser les communications avec SSL/TLS.
- Rediriger automatiquement les requêtes HTTP vers HTTPS.
- Tester la disponibilité des services.
- Vérifier le comportement du système en cas de panne d'un serveur backend.

## 3. Architecture du projet

L'architecture comprend trois conteneurs :

- **Nginx Proxy** : reçoit les requêtes des clients et les distribue aux serveurs Apache.
- **Apache1** : premier serveur Web backend.
- **Apache2** : deuxième serveur Web backend.

```text
              CLIENT
                 |
                 |
           HTTP / HTTPS
                 |
                 v
          NGINX REVERSE PROXY
             Ports 8080
                 8443
                 |
          Load Balancing
                 |
          +------+------+
          |             |
          v             v
       APACHE1        APACHE2
        Port 80        Port 80
          |             |
          v             v
       index.html    index.html
```

Les trois conteneurs communiquent à travers un réseau Docker de type Bridge.

## 4. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Ubuntu | Environnement de travail |
| Docker | Conteneurisation |
| Docker Compose | Orchestration des conteneurs |
| Nginx | Reverse Proxy et Load Balancer |
| Apache HTTP Server | Serveurs Web backend |
| OpenSSL | Génération des certificats SSL |
| HTTPS / TLS | Sécurisation des communications |
| Git / GitHub | Gestion et versionnement du projet |

## 5. Structure du projet

```text
mini-projet-reverse-proxy/
│
├── apache1/
│   └── index.html
│
├── apache2/
│   └── index.html
│
├── nginx/
│   ├── nginx.conf
│   ├── nginx-round-robin.conf
│   ├── nginx-round-robin-https.conf
│   ├── nginx-least-connections.conf
│   ├── nginx-least-connections-https.conf
│   ├── nginx-least-connections-backup.conf
│   ├── nginx-ip-hash-https.conf
│   └── ssl/
│       ├── nginx.crt
│       └── nginx.key
│
├── rapport/
│
├── docker-compose.yml
└── historique-commandes.txt
```

**Remarque :** `nginx.crt` est le certificat SSL. La clé privée `nginx.key` ne doit jamais être publiée sur GitHub.

## 6. Méthodes de Load Balancing

Trois stratégies de répartition de charge ont été étudiées.

### 6.1 Round Robin

La méthode Round Robin distribue les requêtes successivement entre les serveurs backend.

Exemple :

```nginx
upstream backend_servers {
    server apache1:80;
    server apache2:80;
}
```

Répartition :

- Requête 1 → Apache1
- Requête 2 → Apache2
- Requête 3 → Apache1
- Requête 4 → Apache2

### 6.2 Least Connections

Cette méthode dirige les nouvelles requêtes vers le serveur qui possède le moins de connexions actives.

```nginx
upstream backend_servers {
    least_conn;

    server apache1:80;
    server apache2:80;
}
```

Elle est particulièrement intéressante lorsque les requêtes n'ont pas toutes la même durée de traitement.

### 6.3 IP Hash

La méthode IP Hash utilise l'adresse IP du client pour déterminer le serveur backend auquel ses requêtes seront dirigées.

```nginx
upstream backend_servers {
    ip_hash;

    server apache1:80;
    server apache2:80;
}
```

Elle permet de conserver une certaine persistance des sessions client vers un même serveur.

## 7. Sécurisation HTTPS

La communication entre le client et Nginx est sécurisée avec SSL/TLS.

Un certificat SSL autosigné a été généré avec OpenSSL pour les besoins du projet.

Les ports utilisés sont :

- Port 8080 : HTTP.
- Port 8443 : HTTPS.

Les requêtes HTTP sont redirigées vers HTTPS.

Vérification du certificat :

```bash
openssl s_client -connect localhost:8443
```

Test HTTPS :

```bash
curl -k -I https://localhost:8443
```

Test de redirection HTTP vers HTTPS :

```bash
curl -I http://localhost:8080
```

**Remarque :** le certificat autosigné est destiné à un environnement de laboratoire et nécessite une configuration de confiance spécifique dans un environnement de production.

## 8. Déploiement du projet

### Prérequis

- Ubuntu ou une distribution Linux compatible.
- Docker installé.
- Docker Compose disponible.

### Démarrer les services

Cloner le dépôt :

```bash
git clone https://github.com/sihembarghouda/mini-projet-reverse-proxy.git
```

Accéder au projet :

```bash
cd mini-projet-reverse-proxy
```

Démarrer les conteneurs :

```bash
docker compose up -d
```

Vérifier les conteneurs :

```bash
docker compose ps
```

Vérifier la configuration Nginx :

```bash
docker exec nginx-proxy nginx -t
```

### Accéder au service

HTTP :

```text
http://localhost:8080
```

HTTPS :

```text
https://localhost:8443
```

Le navigateur peut afficher un avertissement de sécurité en raison du certificat autosigné.

## 9. Tests de fonctionnement

Plusieurs tests ont été réalisés :

- Vérification du démarrage des trois conteneurs.
- Vérification de la configuration Nginx.
- Test des requêtes HTTP et HTTPS.
- Vérification de la redirection HTTP vers HTTPS.
- Observation de la répartition des requêtes entre Apache1 et Apache2.
- Consultation des journaux des conteneurs.

Commandes utiles :

```bash
docker compose ps
```

```bash
docker compose logs nginx
```

```bash
docker compose logs apache1 apache2
```

```bash
docker exec nginx-proxy nginx -t
```

## 10. Test de tolérance aux pannes

L'objectif est de vérifier la continuité du service lorsqu'un serveur backend devient indisponible.

### Arrêter Apache1

```bash
docker stop apache1
```

Tester l'accès HTTPS :

```bash
curl -k -I https://localhost:8443
```

### Arrêter Apache2

```bash
docker stop apache2
```

Tester à nouveau l'accès HTTPS lorsque Apache1 est opérationnel.

### Redémarrer les serveurs

```bash
docker start apache1
docker start apache2
```

Vérifier leur état :

```bash
docker compose ps
```

**Remarque technique :** Nginx utilise ici un mécanisme de détection des échecs de connexion aux serveurs backend. Ce test vérifie la continuité de service lorsque le backend disponible peut répondre. Il ne constitue pas une garantie de basculement instantané dans toutes les situations.

## 11. Résultats attendus

À l'issue du projet, les objectifs suivants sont visés :

- Fonctionnement de Nginx comme Reverse Proxy.
- Communication entre Nginx et les deux serveurs Apache.
- Mise en œuvre des trois stratégies de Load Balancing.
- Accès HTTPS avec un certificat SSL.
- Redirection automatique HTTP vers HTTPS.
- Vérification du fonctionnement du service lorsqu'un backend est arrêté.

## 12. Conclusion

Ce mini-projet a permis de mettre en pratique les concepts de Reverse Proxy, de Load Balancing, de conteneurisation et de sécurisation des communications Web.

L'utilisation de Nginx et Docker Compose facilite le déploiement et la gestion d'une architecture composée de plusieurs serveurs backend.

La comparaison entre Round Robin, Least Connections et IP Hash permet de comprendre les différentes stratégies de distribution du trafic et leurs cas d'utilisation.

Enfin, les tests de tolérance aux pannes permettent d'étudier la disponibilité du service lorsqu'un serveur backend devient indisponible.

---

## Auteur

**Sihem Barghouda**

GitHub : [github.com/sihembarghouda](https://github.com/sihembarghouda)

Projet : [mini-projet-reverse-proxy](https://github.com/sihembarghouda/mini-projet-reverse-proxy)
