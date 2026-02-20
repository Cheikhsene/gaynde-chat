# Gaynde Chat

**Vos conversations, une seule plateforme.**

Gaynde Chat est une solution de messagerie unifiee pensee pour le marche senegalais et ouest-africain, developpee par Gainde Byte. Elle permet de gerer toutes vos conversations clients depuis une seule interface.

> **Documentation technique** : Consultez [TECHNICAL_CHALLENGES.md](TECHNICAL_CHALLENGES.md) pour les defis techniques et les decisions architecturales.

## Fonctionnalites

- **Messagerie omnicanale** : WhatsApp, Facebook Messenger, Instagram, Twitter, Email, Telegram, SMS, Live Chat
- **Interface unifiee** : Gerez toutes vos conversations depuis un seul tableau de bord
- **Automatisation** : Regles d'automatisation, reponses predefinies, macros
- **Equipe** : Gestion des agents, equipes, repartition intelligente des conversations
- **Rapports** : Tableaux de bord analytiques, rapports CSAT, metriques de performance
- **API ouverte** : Integration avec vos outils existants via API REST et Webhooks
- **Multilingue** : Francais (par defaut), Wolof, Anglais et 30+ langues
- **Captain AI** : Assistant IA integre pour augmenter la productivite des agents

## Stack technique

| Composant | Technologie |
|-----------|-------------|
| Backend | Ruby on Rails 7.1 |
| Frontend | Vue.js 3, Tailwind CSS |
| Base de donnees | PostgreSQL (pgvector) |
| Cache / Queue | Redis, Sidekiq |
| Temps reel | ActionCable (WebSocket) |
| Recherche | pg_search |
| Containerisation | Docker, Docker Compose |

## Installation rapide (Docker)

```bash
# Cloner le repo
git clone https://github.com/Cheikhsene/gaynde-chat.git
cd gaynde-chat

# Copier et configurer les variables d'environnement
cp .env.example .env

# Lancer avec Docker Compose
docker compose up -d

# Preparer la base de donnees
docker compose exec rails bundle exec rails db:chatwoot_prepare
```

L'application sera accessible sur `http://localhost:3000`.

## Installation en developpement

```bash
# Prerequis : Ruby 3.4.4, Node.js 24+, PostgreSQL, Redis

# Installer les dependances
bundle install
pnpm install

# Configurer la base de donnees
rails db:create db:migrate db:seed

# Lancer le serveur de developpement
overmind start -f Procfile.dev
```

## Configuration par defaut

- **Langue** : Francais (fr)
- **Fuseau horaire** : Africa/Dakar (GMT+0)
- **Pays** : Senegal (SN)
- **Devise** : Franc CFA (XOF)

## Deploiement en production

Consultez le fichier `docker-compose.yaml` pour une configuration de production pre-configuree avec :
- Application Rails + Sidekiq
- PostgreSQL avec pgvector
- Redis
- Variables d'environnement adaptees au marche senegalais

## Contribution

Les contributions sont les bienvenues ! Veuillez soumettre vos pull requests sur le depot GitHub.

## Licence

MIT License - Gainde Byte.

Voir le fichier [LICENSE](LICENSE) pour plus de details.

---

**Gainde Byte** - Solutions numeriques pour l'Afrique de l'Ouest
