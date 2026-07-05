# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/);
versionamento conforme [SemVer](https://semver.org/lang/pt-BR/).

## [Unreleased]
- Sincronização da documentação com as entregas de produto/plataforma (v1.1, v1.2, notificações
  in-app, redesenho da landing, destroy seguro do dev).

### Atualizado
- **Backend/API:** novos endpoints (`/public/home`, `GET`/`PUT /users/me`, `PUT /books/{id}`,
  `GET /books/mine`, `/actuator/health`); rotas públicas e **CORS externalizado**
  (`APP_CORS_ALLOWED_ORIGINS`) no Spring Security.
- **DDD/Banco:** status padronizados (`BookStatus = AVAILABLE/RESERVED/RENTED`,
  `RentalStatus` com `OVERDUE`); migrations `V3` (notificações), `V4` (padronização de status),
  `V5` (perfil); DER com colunas de perfil.
- **Frontend:** rotas (`/` landing pública, `/app/*` protegida), **design system** (Fraunces +
  paleta creme/verde-floresta em tokens), Home pública com fallback, perfil, edição de livro,
  badges de status e sino de notificações; guarda de 401 em chamada pública + logout para a Home.
- **DevOps:** documentado o descasamento **CI (DockerHub) × runtime (ECR)** e o fluxo real de
  deploy (push no ECR + `start-deployment`, `VITE_API_URL` como build-arg).
- **Operação/Terraform:** runbook do **destroy seguro do DEV** (scripts, confirmação, o que não é
  destruído, `TF_VAR_*` exigido).
- **Roadmap:** v1.1 concluída; v1.2 em andamento; notificações in-app marcadas como entregues.

## [1.0.0] — 2026-07-03
### Adicionado
- Primeira versão pública do `bookloop-docs`.
- Home (manifesto, missão/visão/valores, história).
- Product & Engineering Handbooks, Backend, Frontend, Banco, Cloud, Terraform, DevOps,
  Segurança, Operação, ADRs, Go Live e Roadmap com conteúdo inicial.
- Diagramas Mermaid (C4, fluxos, DDD, deploy, banco).
