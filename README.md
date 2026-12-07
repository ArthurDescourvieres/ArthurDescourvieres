<h1 align="center">Arthur Descourvieres</h1>

<p align="center">
  <strong>Ingénieur DevOps en alternance</strong> · CI/CD, conteneurs, Kubernetes · Marseille
</p>

<p align="center">
  <a href="https://derroce.com"><img src="https://img.shields.io/badge/Portfolio-derroce.com-0A0A0A?style=flat-square" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/arthur-descourvieres-b37290315/"><img src="https://img.shields.io/badge/LinkedIn-Arthur%20Descourvieres-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:arthur.descourvieres@gmail.com"><img src="https://img.shields.io/badge/Email-me%20contacter-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Disponible-été%202027-2EA44F?style=flat-square" alt="Disponible été 2027">
</p>

---

J'ai 23 ans et je prépare le titre **Expert en informatique et systèmes d'information** (RNCP niveau 7, bac+5), option **DevOps**, en alternance à La Plateforme à Marseille.

Je suis passé du développement web au DevOps : je sais donc ce qu'un développeur attend d'une pipeline. Ce qui me plaît, c'est qu'un `git push` aille jusqu'en production sans intervention manuelle, avec des tests, un scan de sécurité et un retour arrière possible.

**Je cherche un CDI DevOps / SRE / Platform Engineer à partir de l'été 2027**, à Marseille, en région PACA ou en télétravail.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,linux,bash,nginx,prometheus,git&theme=dark" alt="Outils DevOps" />
</p>
<p>
  <img src="https://skillicons.dev/icons?i=go,ts,nodejs,py,postgres,redis,react,nestjs,prisma&theme=dark" alt="Langages et bases de données" />
</p>

| Domaine | Ce que j'utilise |
|---|---|
| CI/CD | GitHub Actions, GoReleaser, GHCR, publication npm avec provenance |
| Conteneurs et orchestration | Docker, Docker Compose, Kubernetes (Deployment, Service, Ingress) |
| Réseau et exposition | Traefik, Caddy, nginx, TLS (mkcert en local) |
| Sécurité de la chaîne | Trivy, gitleaks, govulncheck, sommes SHA-256, secrets hors dépôt |
| Observabilité | Métriques Prometheus, sondes liveness / readiness, logs JSON structurés |
| Exploitation | Déploiement sur VPS par SSH, sauvegarde et restauration PostgreSQL, rotation des logs, runbooks |
| Performance | k6, ghz, benchmarks reproductibles |

## Projets phares

### [ci-cd-kube](https://github.com/ArthurDescourvieres/ci-cd-kube) — de `git push` à Kubernetes

Pipeline GitHub Actions en sept jobs chaînés : tests unitaires, tests d'intégration sur PostgreSQL, tests end-to-end Playwright, build de l'image, publication sur GHCR, scan Trivy, déploiement sur un cluster Kubernetes puis notification. Rien n'est construit si les tests échouent, rien n'est déployé si l'image n'est pas scannée.
`GitHub Actions` `Docker` `Kubernetes` `Trivy` `Playwright` · [voir en ligne](https://etudiant-01-ci-cd.development.atelier.ovh)

### [mycli](https://github.com/ArthurDescourvieres/plateforme-mycli) — un outil livré comme un vrai produit

Client en ligne de commande en Go pour un stockage compatible S3 (MinIO). Chaque release produit un binaire par système avec GoReleaser, des sommes de contrôle, et un paquet npm publié par la CI avec attestation de provenance. Lint, `govulncheck` et tests contre un MinIO en conteneur.
`Go` `GoReleaser` `GitHub Actions` `MinIO` `npm`

### [memo](https://github.com/ArthurDescourvieres/memo) — une application full-stack exploitée en production

Application de notes collaborative en temps réel, déployée en continu sur un VPS : build et push des images, scans gitleaks et Trivy, puis déploiement par SSH derrière Caddy. Le dépôt contient les décisions d'architecture (ADR), les runbooks de restauration et la configuration de sauvegarde et de rotation des logs.
`Docker Compose` `Caddy` `PostgreSQL` `Redis` `GitHub Actions` `ADR`

### [devops-foundations](https://github.com/ArthurDescourvieres/devops-foundations) — une infrastructure de référence

Socle conteneurisé où tout passe par Traefik en HTTPS : API Node.js, dashboard React, PostgreSQL, Redis et Mailpit, sans aucun port exposé directement sur l'hôte. Fichiers Compose séparés pour le développement et la production, authentification sur les tableaux de bord d'administration.
`Traefik` `Docker Compose` `TLS` `PostgreSQL` `Redis`

### [BenchLab](https://github.com/ArthurDescourvieres/BenchLab) — REST ou gRPC, mesuré plutôt que supposé

Deux microservices Go sur le même stockage, l'un en REST, l'autre en gRPC, comparés sous charge avec k6 et ghz à plusieurs niveaux de concurrence. Les conditions de test sont collectées par script pour que chaque résultat soit reproductible.
`Go` `gRPC` `Protobuf` `k6` `ghz`

### [TaskForge](https://github.com/ArthurDescourvieres/TaskForge) — l'observabilité dès la conception

Outil de gestion de tickets (React, NestJS, PostgreSQL) instrumenté sans dépendance externe : endpoint `/metrics` au format Prometheus, sondes `/health/live` et `/health/ready`, logs JSON avec un `request_id` propagé de la requête jusqu'à la réponse.
`NestJS` `Prometheus` `Docker` `GitHub Actions`

## Parcours

| | |
|---|---|
| **2026 – 2027** | Titre RNCP 7 *Expert en informatique et SI*, option DevOps — La Plateforme, Marseille (alternance) |
| **2025 – 2026** | Titre RNCP 6 *Concepteur Développeur d'Applications* — La Plateforme |
| **2024 – 2025** | Titre RNCP 5 *Développeur Web et Web Mobile* — La Plateforme |

## Contact

Le plus simple : [LinkedIn](https://www.linkedin.com/in/arthur-descourvieres-b37290315/) ou [arthur.descourvieres@gmail.com](mailto:arthur.descourvieres@gmail.com). Mon portfolio est sur [derroce.com](https://derroce.com).
