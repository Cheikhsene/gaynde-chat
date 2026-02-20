# Gaynde Chat - Defis Techniques

**Projet** : Gaynde Chat - Plateforme de messagerie unifiee
**Equipe** : Gainde Byte
**Date** : Fevrier 2026

---

## Table des matieres

1. [Vue d'ensemble du projet](#vue-densemble-du-projet)
2. [Architecture technique](#architecture-technique)
3. [Defis rencontres et solutions](#defis-rencontres-et-solutions)
4. [Decisions techniques](#decisions-techniques)
5. [Stack technique](#stack-technique)

---

## Vue d'ensemble du projet

Gaynde Chat est une plateforme de messagerie unifiee construite pour le marche senegalais. Elle a ete adaptee avec :

- **Identite visuelle** : Logo Gaynde (lion), palette orange (#FF4D00)
- **Localisation** : Francais par defaut, support Wolof (wo), timezone Africa/Dakar
- **Configuration** : Defaults senegalais (pays SN, monnaie XOF)
- **Deploiement** : Docker Compose optimise pour auto-hebergement

---

## Architecture technique

```
gaynde-chat/
├── app/                          # Rails 7.1 (backend)
│   ├── controllers/              # API REST + controllers web
│   ├── models/                   # ActiveRecord models
│   ├── javascript/               # Frontend Vue.js 3
│   │   ├── dashboard/            # App principale (agents/admins)
│   │   ├── widget/               # Widget client embeddable
│   │   └── survey/               # Module CSAT/sondages
│   └── views/                    # Templates ERB (layouts, mailers)
├── config/
│   ├── locales/                  # i18n backend (YAML) - fr, wo, en...
│   └── installation_config.yml   # Configuration white-label
├── docker/                       # Dockerfiles et entrypoints
├── enterprise/                   # Overlay Enterprise Edition
└── theme/                        # Tailwind + tokens couleurs
```

**Services Docker** :
| Service | Image | Port |
|---------|-------|------|
| Rails (Puma) | gaynde-chat-rails | 3000 |
| Sidekiq | gaynde-chat-rails | - |
| Vite Dev Server | gaynde-chat-vite | 3036 |
| PostgreSQL + pgvector | pgvector/pgvector:pg16 | 5432 |
| Redis | redis:alpine | 6379 |
| MailHog | mailhog/mailhog | 8025 |

---

## Defis rencontres et solutions

### 1. Systeme de couleurs multi-couches

**Probleme** : Le theming utilise 3 systemes de couleurs superposes :

1. **Tailwind tokens** (`theme/colors.js`) — utilise `@radix-ui/colors` pour generer les palettes
2. **CSS Custom Properties** (`--iris-*`) — variables CSS pour light/dark mode dans 3 fichiers SCSS differents
3. **Variables SCSS legacy** (`$color-woot`, `$blue`) — dans le module super_admin (Administrate)

**Solution** : Modification de chaque couche individuellement :

```javascript
// theme/colors.js - Tailwind
woot: { ...orange }  // palette orange via @radix-ui/colors
brand: '#FF4D00'
```

```scss
// _next-colors.scss, woot.scss, super_admin/index.scss
// 12 tokens --iris-1 a --iris-12 pour light ET dark mode
--iris-9: 255 77 0;   // #FF4D00
--iris-10: 230 69 0;  // hover state
```

```scss
// Variables SCSS legacy
$color-woot: #FF4D00;
$color-primary-light: #FFD4BF;
```

---

### 2. Localisation Wolof (wo) - Langue non standard

**Probleme** : Le Wolof n'est pas une locale standard dans la plupart des frameworks. Il fallait :
- Creer les fichiers i18n pour 4 contextes (dashboard, widget, survey, backend)
- Integrer le Wolof dans le systeme de chargement i18n existant
- Traduire les termes techniques de messagerie en Wolof

**Solution** :
- Creation de 5 fichiers de locale Wolof :
  - `config/locales/wo.yml` (backend Rails - 280+ cles)
  - `app/javascript/dashboard/i18n/locale/wo/login.json`
  - `app/javascript/dashboard/i18n/locale/wo/general.json`
  - `app/javascript/widget/i18n/locale/wo.json`
  - `app/javascript/survey/i18n/locale/wo.json`
- Enregistrement dans les 3 fichiers `index.js` i18n
- Traductions adaptees au contexte senegalais :
  - "Conversations" -> "Yeewteefu yi"
  - "Boite de reception" -> "Boite bi ngeen jot yi"
  - "Bienvenue" -> "Dalal jamm"

---

### 3. Docker : orchestration multi-services

**Probleme** : L'orchestration Docker implique plusieurs services interdependants :
- Le build multi-stage est long (~10 min) : Alpine, Ruby, Node, pnpm, bundle install (366 gems), pnpm install
- Les services rails et vite ont besoin d'une image de base commune
- PostgreSQL doit etre pret avant que Rails puisse demarrer

**Solutions** :
- Build sequentiel : base -> rails + vite -> up
- Entrypoints avec health-check PostgreSQL integre
- Mot de passe PostgreSQL avec valeur par defaut pour simplifier le dev local

```yaml
# docker-compose.yaml
base:
  image: gaynde-chat:development  # Image de base partagee

rails:
  image: gaynde-chat-rails:development  # Herite de base
  depends_on: [postgres, redis, vite, mailhog, sidekiq]

vite:
  image: gaynde-chat-vite:development   # Herite de base
```

---

### 4. Preservation des contrats SDK et API

**Probleme** : Le widget JavaScript expose des constantes et evenements utilises par les integrations clients :

```javascript
window.chatwootConfig
window.chatwootSettings
CHATWOOT_SET_USER
CHATWOOT_RESET
'chatwoot:error'
'chatwoot:ready'
```

**Solution** : Decision deliberee de conserver les identifiants SDK/API internes pour la compatibilite :
- Variables `window.chatwoot*` conservees
- Constantes `CHATWOOT_*` conservees
- Evenements `chatwoot:*` conserves
- Variables d'environnement `CHATWOOT_*` conservees

Le branding visible (UI, textes, logos) est entierement Gaynde Chat, tandis que les contrats techniques internes restent stables.

---

### 5. Namespace Ruby interne

**Probleme** : Le namespace Ruby `Chatwoot::` est utilise dans 120+ fichiers comme module interne :

```ruby
Chatwoot.config[:version]
Chatwoot.mfa_enabled?
Chatwoot.redis_ssl_verify_mode
```

**Solution** : Le module Ruby est preserve tel quel. Il est purement interne et invisible pour l'utilisateur final. Le renommer impliquerait de modifier 120+ fichiers Ruby, les migrations, et l'overlay Enterprise — un risque disproportionne pour zero benefice utilisateur.

---

### 6. Configuration white-label

**Probleme** : Comment adapter la plateforme au marche senegalais sans modifier la logique metier ?

**Solution** : Utilisation du systeme de configuration `installation_config.yml` :

```yaml
INSTALLATION_NAME: 'Gaynde Chat'
BRAND_NAME: 'Gaynde Chat'
BRAND_URL: 'https://www.gayndechat.sn'
```

Combinee avec les variables d'environnement :
```env
DEFAULT_LOCALE=fr
DEFAULT_TIMEZONE=Africa/Dakar
DEFAULT_COUNTRY=SN
```

Cette approche permet une personnalisation complete sans toucher au code source.

---

## Decisions techniques

### Pourquoi `#FF4D00` comme couleur primaire

- Orange vif qui evoque la chaleur et l'energie du Senegal
- Contraste suffisant sur fond blanc (WCAG AA)
- Se distingue clairement dans le paysage des apps de messagerie
- Coherent avec l'identite visuelle du lion (Gaynde)

### Pourquoi Francais par defaut et non Wolof

- Le Wolof n'a pas de standard d'ecriture universellement adopte dans le numerique
- Les interfaces professionnelles au Senegal sont majoritairement en francais
- Le Wolof est disponible comme option pour les utilisateurs qui le preferent

### Pourquoi PostgreSQL avec pgvector

- Support natif de la recherche vectorielle pour les fonctionnalites IA (Captain AI)
- Compatible avec pg_search pour la recherche full-text
- Un seul moteur de base de donnees a gerer en production

---

## Stack technique

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Backend | Ruby on Rails | 7.1.5 |
| Frontend | Vue.js 3 (Composition API) | 3.x |
| CSS | Tailwind CSS | 3.x |
| Bundler JS | Vite | 5.4 |
| Base de donnees | PostgreSQL + pgvector | 16 |
| Cache/Queue | Redis | Alpine |
| Background Jobs | Sidekiq | 7.3 |
| Serveur Web | Puma | 6.4 |
| Containerisation | Docker Compose | v2 |
| Package Manager | pnpm | 10.2 |
| Ruby | MRI | 3.4.4 |

---

*Gaynde Chat par Gainde Byte - Solutions numeriques pour l'Afrique de l'Ouest.*
