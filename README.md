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
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=for-the-badge" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge" alt="Linux" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white&style=for-the-badge" alt="Bash" />
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge" alt="Go" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&style=for-the-badge" alt="Prometheus" />
</p>

Mes projets n'utilisent pas encore Terraform ni Ansible, mais j'ai appris Go et Kubernetes en les mettant en pratique sur projet : je prends un nouvel outil en main vite.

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
