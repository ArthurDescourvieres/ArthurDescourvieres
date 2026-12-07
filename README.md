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

Développeur web passé au DevOps, j'aime faire le lien entre ceux qui écrivent le code et ceux qui le font tourner : des déploiements sans stress, une infra que toute l'équipe comprend.

🎯 **Je cherche un CDI DevOps / SRE à partir de l'été 2027 — Marseille, PACA ou télétravail.**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=for-the-badge" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&style=for-the-badge" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge" alt="Linux" />
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge" alt="Go" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&style=for-the-badge" alt="Prometheus" />
</p>

## Projet phare : [ci-cd-kube](https://github.com/ArthurDescourvieres/ci-cd-kube)

Un push sur `main` va jusqu'au cluster Kubernetes sans intervention. Si une étape échoue, rien ne part en production. · [Voir l'application en ligne](https://etudiant-01-ci-cd.development.atelier.ovh)

```mermaid
flowchart LR
  A[git push] --> B[Tests<br/>unitaires, intégration, e2e]
  B --> C[Build de l'image<br/>publication GHCR]
  C --> D[Scan Trivy]
  D --> E[Déploiement<br/>Kubernetes]
  E --> F[Notification]
```

## Autres projets

| Projet | Ce qu'il montre | Stack |
|---|---|---|
| [mycli](https://github.com/ArthurDescourvieres/plateforme-mycli) | Un outil Go publié en binaires et sur npm à chaque release | Go · GoReleaser |
| [memo](https://github.com/ArthurDescourvieres/memo) | Une application déployée en continu sur un VPS, avec sauvegardes et procédures de restauration | Docker Compose · Caddy |
| [devops-foundations](https://github.com/ArthurDescourvieres/devops-foundations) | Une infrastructure où tout passe par Traefik en HTTPS, sans port exposé | Traefik · Docker |
| [BenchLab](https://github.com/ArthurDescourvieres/BenchLab) | REST contre gRPC, mesuré sous charge | Go · gRPC · k6 |
| [TaskForge](https://github.com/ArthurDescourvieres/TaskForge) | Métriques Prometheus, sondes de santé et logs structurés | NestJS · Prometheus |

## Parcours

La Plateforme, Marseille : **DWWM** (2024-2025) → **CDA** (2025-2026) → **Expert en informatique et SI, option DevOps**, bac+5 en alternance (2026-2027).
