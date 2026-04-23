# devops-vibe-coding

## Contexte du projet

Projet école — **Développement d'une application complète en mode Agent-First**.

L'IA intervient du cadrage (génération du Product Backlog) jusqu'à l'implémentation et le déploiement. Les agents IA sont considérés comme des membres de l'équipe : ils doivent avoir un cadre clair (prompts, responsabilités, limites) pour bien fonctionner.

**Deadline**: 14h30 — Début présentation: 14h45.

---

## Thème choisi

> **À figer avant d'ouvrir le premier ticket.** Les deux options imposent le même back (ASP.NET Core Web API) et le même provider IA (Azure AI Foundry). Seul le front change.

### Option 1 — Site de réservation de camping (Web)
- **Front** : ASP.NET Razor
- **Fonctionnalités MUST** :
  - Carte monde des campings géolocalisés
  - Consultation disponibilités / informations
  - Présentation dynamique d'un camping **générée par IA** (pour donner envie de réserver)
  - Back-office CRUD des campings

### Option 2 — Application mobile de liste de courses
- **Front** : .NET MAUI
- **Fonctionnalités MUST** :
  - Gestion d'une liste de courses avec prix par magasin
  - Affichage des ingrédients (lipides, glucides, protéines, allergènes, additifs…)
  - Génération d'une recette à partir de la liste **par IA**
  - Back-office CRUD des produits

---

## Stack technique (imposée)

| Couche | Techno |
|--------|--------|
| Front | ASP.NET Razor **(Option 1)** ou .NET MAUI **(Option 2)** |
| Back | API ASP.NET Core |
| Stockage | JSON (recommandé), texte, SQL ou NoSQL — à trancher |
| IA conversationnelle | **Azure AI Foundry** (modèle minimal, peu onéreux) |
| Cloud | Azure (Resource Groups identifiés) |
| IaC | **Terraform** ou **Bicep** (à trancher) |
| CI/CD | Azure Pipelines YAML |
| Contrôle de source | **Azure DevOps Repos** (pas GitHub) |
| Backlog | Azure Boards, User Stories générées via **Azure DevOps MCP** |

---

## Approche Agent-First

### Règles du jeu

- **Tout** passe par un agent (ou un humain qui documente ce qu'il a modifié). Pas d'IA invisible.
- **Traçabilité obligatoire** : chaque commit, chaque User Story, chaque bout de YAML doit pouvoir être attribué à *agent vs humain* et *généré vs modifié*. Convention : le message de commit reste humain (pas de "Co-Authored-By AI"), mais la PR description liste les fichiers dont la première version a été générée par l'IA.
- **Le code produit doit être compris et maîtrisé** — si un agent produit un fichier que personne ne peut expliquer à l'oral, on le refait.
- **Cadre d'agent** : chaque agent a un rôle précis, des outils limités, et un format de sortie attendu. Pas d'agent "fourre-tout".

### Outils IA à mobiliser

| Outil | Usage |
|-------|-------|
| Azure DevOps MCP | Générer et organiser les User Stories dans le Product Backlog |
| Copilot Coding Agent (local) | Assistance à l'implémentation |
| Azure AI Foundry | Assistant conversationnel intégré au produit |
| Agents Claude Code (ce repo) | Planning, dev, tests, git, pipelines, IaC |

### Roster d'agents prévu (à créer)

Inspiré des projets `C:/Users/donic/Roguelite Auto-Battler 2D` et `C:/Users/donic/RiderProjects/backM2I`, adapté à l'Agent-First Azure DevOps. **Front/back séparés**, **pas d'agent review** (review = humain), git conservé pour le travail en CLI avec Azure Repos.

| Agent | Modèle | Rôle |
|-------|--------|------|
| `leaddev-front` | opus | Architecture & plan front (Razor ou MAUI selon thème). N'écrit pas de code. |
| `leaddev-back` | opus | Architecture & plan API ASP.NET Core + stockage. N'écrit pas de code. |
| `dev-front` | opus | Implémente le plan front. |
| `dev-back` | opus | Implémente le plan back. |
| `test-integration` | opus | Tests d'intégration de l'API (WebApplicationFactory + vraie DB/fichier). |
| `git-azure` | haiku | Branches, commits Conventional, PRs via `az repos`, squash merge. |
| `azure-boards` | sonnet | CRUD Work Items (Epic/Feature/User Story) via `az boards`. Décomposition de features. |
| `devops-azure` | sonnet | Pipelines YAML CI/CD + IaC (Terraform/Bicep) + service connections. |
| `brainstorm` | opus | Exploration d'options quand un choix technique est ouvert. N'implémente pas. |

> **Ce qu'on NE fait PAS** : pas d'agent `review-*` (revue humaine uniquement), pas d'agent séparé pour docker / docs (intégrés dans devops-azure et les dev-*).

---

## Règles de code (toutes couches)

- **SOLID, KISS, DRY, YAGNI**. La solution la plus simple qui marche.
- Code et identifiants en **anglais**. Pas de commentaires sauf nécessité absolue (`TODO:` critique uniquement).
- Un fichier = une classe, nom de fichier = nom de classe.
- Modificateurs d'accès explicites. Pas de champs publics mutables.
- `async/await` pour tout I/O. Jamais `.Result` ni `.Wait()`.
- Injection de dépendances par constructeur. Pas de service locator.
- Early returns plutôt que nesting profond.
- Nullable reference types activés.
- Pas de magic numbers ni magic strings — constantes, config, ou enums.

### Conventions de nommage

- Classes / méthodes / propriétés / enums : `PascalCase`
- Champs privés : `_camelCase`
- Variables locales / paramètres : `camelCase`
- Interfaces : `IName`
- DTOs : `{Action}{Resource}RequestDto`, `{Resource}ResponseDto`
- Booléens : préfixe `is/has/can/should`

---

## Git & branches

- Remote : **Azure DevOps** (`origin` → `ssh.dev.azure.com`)
- `main` = branche protégée — **jamais de commit direct**
- Feature branches : `<type>/<work-item-id>-<short-desc>` (ex : `feature/12-camping-map`)
- Types : `feature` | `fix` | `refactor` | `chore` | `docs`
- Conventional Commits : `<type>(<scope>): <description>`
- PR ciblent toujours `main`, toujours liées à un Work Item via `--work-items <id>`
- Merge = **squash** + delete source branch
- `.claude/` est **local only** — jamais commité

---

## Livrables (rappel notation)

| Livrable | Points |
|----------|--------|
| Azure DevOps (User Stories, repo, pipelines YAML, README.md) | 5 |
| Azure Cloud (IaC Terraform/Bicep, Resource Groups nommés, ressources déployées) | 3 |
| Document Word (description, idées backlog IA, archi technique, bilan critique IA, captures) | 4 |
| Support de présentation (slides, démo, mise en avant agents IA) | 4 |
| Présentation orale (10 min + 5–10 min Q&R) | 4 |

---

## Critères d'évaluation

- Qualité des User Stories (INVEST, critères d'acceptation, maquette)
- Qualité fonctionnelle de l'application
- CI/CD YAML en place et fonctionnel
- Prise de recul sur l'Agent-First (gains, limites, difficultés)
- Compréhension du code produit (défense orale)
- Organisation d'équipe + temps de parole équilibré

---

## État actuel

- Dossier vide, `devops-vibe-coding.sln` créé par le scaffold Rider.
- **À faire en premier** : trancher le thème (Option 1 ou 2), puis créer les agents à partir des templates des deux projets de référence, puis générer le backlog initial via `azure-boards`.
