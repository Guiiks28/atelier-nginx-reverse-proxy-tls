# Atelier nginx — Serveur web de production, reverse proxy et TLS

Atelier réalisé le 21/12/2026 dans le cadre de ma formation Administrateur d'Infrastructures Sécurisées (AIS), école O'clock.

## Objectif

Mettre en production deux applications web derrière un reverse proxy nginx, sur une seule machine : plusieurs sites, des applications non exposées directement, du TLS fonctionnel et des journaux séparés par site.

## Architecture

- Conteneur LXC Debian 13 « Nginx-GG », adresse 10.0.0.100/24.
- Deux applications de démonstration en services systemd, appli1 sur 127.0.0.1:8081 et appli2 sur 127.0.0.1:8082. Elles n'écoutent que sur la boucle locale : injoignables depuis le réseau, nginx est le seul point d'entrée.
- Deux hôtes virtuels nginx, appli1.test et appli2.test, en reverse proxy vers les applications locales.
- HTTPS sur les deux sites avec redirection 301 du HTTP, certificat fourni par le script de l'atelier (autorité racine, intermédiaire et certificat serveur pour les deux noms).
- Hôte par défaut qui refuse les noms inconnus avec le code 444.
- En-têtes de sécurité, server_tokens désactivé, journaux d'accès et d'erreurs séparés par site.

## Déroulement

### 1. Conteneur et applications locales

Configuration réseau du conteneur, services appli1 et appli2 actifs, écoute vérifiée sur 127.0.0.1:8081 et 8082 uniquement, réponses locales contrôlées par curl.

![Configuration réseau](captures/01-configuration-reseau.png)
![Services applications](captures/02-services-applications.png)
![Applications locales](captures/03-applications-locales.png)

### 2. Deux sites, une seule machine

Noms appli1.test et appli2.test résolus vers 10.0.0.100 dans le fichier hosts, hôtes virtuels créés, les deux sites répondent dans le navigateur. Même machine, même adresse, même port : c'est l'en-tête Host qui permet à nginx de choisir le site.

![Fichier hosts](captures/04-virtual-hosts-nginx.png)
![Sites fonctionnels](captures/05-sites-fonctionnels.png)

### 3. Le piège du nom inconnu

Sans hôte par défaut, un nom inconnu ou l'adresse IP brute étaient servis par le premier hôte virtuel chargé. Correction avec un hôte par défaut en return 444 : après rechargement, les requêtes vers un nom inconnu et vers l'IP reçoivent une réponse vide, les vrais sites continuent de fonctionner.

![Gestion de l'hôte inconnu](captures/06-gestion-hote-inconnu.png)

### 4. Dire la vérité aux applications

Sans en-têtes transmis, l'application voyait toutes les requêtes venir de 127.0.0.1, sans X-Forwarded-For et avec un Host local. Ajout des en-têtes Host, X-Real-IP, X-Forwarded-For et X-Forwarded-Proto dans la configuration du reverse proxy : l'application voit ensuite l'adresse réelle du client et le nom demandé. Un en-tête peut se falsifier, il ne doit être accepté que venant de ses propres proxys.

![En-têtes reverse proxy](captures/07-entetes-reverse-proxy.png)

### 5. TLS

Certificats générés par le script fourni, clé privée en 600. Passage des deux sites en HTTPS avec redirection 301 du HTTP. Premier essai avec le certificat serveur seul : échec de validation, unable to get local issuer certificate, car la chaîne intermédiaire manquait. Correction en servant la chaîne complète : les deux sites répondent en HTTPS validé par l'autorité racine.

![Certificats TLS](captures/08-certificats-tls.png)
![Configuration HTTPS](captures/09-configuration-https.png)
![Chaîne complète](captures/10-chaine-complete.png)
![Tests HTTPS](captures/11-tests-https-redirection.png)

### 6. Durcissement et journaux séparés

En-têtes X-Content-Type-Options, X-Frame-Options et Referrer-Policy, server_tokens off, protocoles TLS 1.2 et 1.3. Journaux d'accès et d'erreurs séparés par site, vérifiés : chaque site écrit dans son propre journal.

![Durcissement nginx](captures/12-durcissement-nginx.png)
![Journaux séparés](captures/13-journaux-separes.png)

## Contenu du dépôt

- `captures/` : captures des étapes et des vérifications.
- `configuration/` : exemples de configuration des deux sites et de l'hôte par défaut, sans certificat ni clé privée.

## Limites

- Certificat d'atelier émis par une autorité locale, pas par une autorité publique : la validation suppose de fournir l'autorité racine au client.
- Noms en .test résolus par le fichier hosts, pas par un DNS.
- La limitation de débit, proposée en prolongement de l'atelier, n'a pas été mise en place.
