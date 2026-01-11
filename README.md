# EMSI Bot - Chatbot RAG avec Telegram & MCP

---

## 📋 Table des Matières

- [📖 À Propos](#-à-propos)
- [🏗️ Architecture](#️-architecture)
- [🔧 Technologies](#-technologies)
- [📂 Structure du Projet](#-structure-du-projet)
- [🚀 Démarrage Rapide](#-démarrage-rapide)
- [⚙️ Configuration](#️-configuration)
- [📡 API](#-api)
- [🧠 Détails Techniques](#-détails-techniques)
- [📚 Ressources](#-ressources)
- [👤 Auteur](#-auteur)

---

## 📖 À Propos

Projet académique (module J2EE, EMSI) implémentant un chatbot RAG multimodal :
- 🤖 **Bot Telegram** (texte + images via GPT-4o Vision)
- 🌐 **API REST** `/chat`
- 📄 **RAG sur PDF** (CV indexé)
- 🔗 **Serveur MCP** exposant des outils (getEmployee, getAllEmployees, getContext)
- 💾 **Mémoire de conversation** (MessageChatMemoryAdvisor)

Objectifs pédagogiques : Spring AI, RAG + vector store, MCP, bots Telegram, embeddings/vision, manipulation PDF.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         ARCHITECTURE EMSI-BOT                            │
├──────────────────────────────────────────────────────────────────────────┤
│    Telegram User ──▶ Telegram Bot (:8889)                                │
│                    └▶ REST Client /chat                                  │
│                          │                                              │
│                          ▼                                              │
│                    AI Agent (ChatClient + Memory + Tools)                │
│              ┌───────────┼──────────────┬───────────────┐               │
│              ▼           ▼              ▼               ▼               │
│        OpenAI GPT-4o   MCP Server    Chat Memory    Vector Store        │
│                          │              │               │               │
│                 ┌────────┴───────┐ ┌────┴───────┐ ┌─────┴─────┐         │
│                 │ MCP Tools      │ │ RAG/PDF    │ │ Embeddings │        │
│                 └────────────────┘ └────────────┘ └───────────┘         │
└──────────────────────────────────────────────────────────────────────────┘
```

Flux principal : utilisateur → Telegram/REST → AI Agent → OpenAI + MCP (outils/RAG) → Vector Store → réponse contextualisée.

---

## 🔧 Technologies

### Backend & AI
| Technologie | Version | Description |
|-------------|---------|-------------|
| Java | 21 (LTS) | Langage principal |
| Spring Boot | 3.5.9 | Framework backend |
| Spring AI | 1.1.2 | Intégration LLM/OpenAI |
| OpenAI GPT-4o | - | Modèle multimodal |

### RAG & Vector Store
| Technologie | Description |
|-------------|-------------|
| SimpleVectorStore | Persistance embeddings |
| PagePdfDocumentReader | Lecture PDF par page |
| TokenTextSplitter | Découpage en chunks |
| OpenAI Embeddings | Vectorisation |

### MCP
| Technologie | Description |
|-------------|-------------|
| spring-ai-starter-mcp-server-webmvc | Serveur MCP (Streamable HTTP) |
| spring-ai-advisors-vector-store | Outils/Vector store |

### Telegram
| Technologie | Version | Description |
|-------------|---------|-------------|
| telegrambots-spring-boot-starter | 6.9.7.1 | Bot long polling |

### Outils & Build
| Technologie | Description |
|-------------|-------------|
| Maven | Build & dépendances |
| Spring Boot Maven Plugin | Packaging/Run |

---

## 📂 Structure du Projet

```
emsi-bot/
│
├── src/main/java/ma/hamidi/
│   ├── EmsiBotApplication.java        # Entrée principale
│   ├── agents/AIAgent.java            # Agent AI (ChatClient, mémoire, outils)
│   ├── telegram/TelegramBot.java      # Bot Telegram multimodal
│   └── web/ChatController.java        # API REST /chat
│
├── src/main/resources/
│   ├── application.properties         # Config principale
│   └── store/store.json               # Embeddings RAG
│
├── src/test/java/ma/hamidi/
│   └── EmsiBotApplicationTests.java   # Smoke test
│
├── mcp-server/
│   ├── src/main/java/ma/hamidi/mcpserver/
│   │   ├── McpServerApplication.java  # Entrée MCP
│   │   ├── rag/DocumentIndexor.java   # Indexation PDF → store.json
│   │   └── tools/McpTools.java        # Outils exposés
│   ├── src/main/resources/
│   │   ├── application.properties     # Config MCP
│   │   ├── pdfs/cv.pdf                # Document indexé
│   │   └── store/store.json           # Embeddings MCP
│   └── src/test/java/ma/hamidi/mcpserver/McpServerApplicationTests.java
│
├── pom.xml                           # POM principal (groupId: ma.hamidi)
└── mcp-server/pom.xml                # POM MCP (groupId: ma.hamidi)
```

Ports : EMSI Bot 8889, MCP Server 8989.

---

## 🚀 Démarrage Rapide

### Prérequis
| Outil | Version | Vérification |
|-------|---------|--------------|
| Java JDK | 21+ | `java -version` |
| Maven | 3.8+ | `mvn -version` |
| OpenAI API Key | - | https://platform.openai.com/api-keys |
| Telegram Bot Token | - | via @BotFather |

### Variables d'Environnement
```bash
# Windows (PowerShell)
$env:OPENAI_API_KEY="sk-your-openai-api-key"
$env:TELEGRAM_API_KEY="your-telegram-bot-token"

# Linux/macOS
export OPENAI_API_KEY="sk-your-openai-api-key"
export TELEGRAM_API_KEY="your-telegram-bot-token"
```

### Lancer les services
```bash
# 1. Cloner
git clone https://github.com/MokhtarHamidi/emsi-bot.git
cd emsi-bot

# 2. MCP Server (Terminal 1)
cd mcp-server
./mvnw spring-boot:run

# 3. Bot principal (Terminal 2)
cd ..
./mvnw spring-boot:run
```

### Vérification
| Service | URL | Description |
|---------|-----|-------------|
| EMSI Bot | http://localhost:8889 | App principale |
| MCP Server | http://localhost:8989/mcp | Serveur MCP |
| API Chat | http://localhost:8889/chat?query=Hello | Test REST |

### Création du Bot Telegram
1. Ouvrir Telegram, chercher **@BotFather**
2. `/newbot`, suivre les instructions
3. Récupérer le token
4. Définir `TELEGRAM_API_KEY`

---

## ⚙️ Configuration

### application.properties (emsi-bot)
```properties
spring.application.name=emsi-bot
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o
server.port=8889
spring.ai.mcp.client.streamable-http.connections.mcprh.url=http://localhost:8989/mcp
telegram.api.key=${TELEGRAM_API_KEY}
logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

### mcp-server/application.properties
```properties
spring.application.name=mcp-server
spring.ai.mcp.server.protocol=streamable
spring.ai.mcp.server.name=mcp-rh
server.port=8989
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

---

## 📡 API

### EMSI Bot (8889)
| Méthode | Endpoint | Description | Paramètres |
|---------|----------|-------------|------------|
| GET | `/chat` | Question au chatbot | `query` (string) |

Exemples :
```bash
curl "http://localhost:8889/chat?query=Bonjour"
curl "http://localhost:8889/chat?query=Quelles%20sont%20les%20compétences%20dans%20le%20CV"
curl "http://localhost:8889/chat?query=Donne%20moi%20la%20liste%20des%20employés"
```

### MCP Server (8989)
| Endpoint | Description |
|----------|-------------|
| `/mcp` | Entrée MCP Streamable HTTP |

Outils exposés :
| Outil | Description | Paramètres |
|-------|-------------|------------|
| getEmployee | Info d'un employé | `name` |
| getAllEmployees | Liste des employés | - |
| getContext | Recherche RAG dans le CV | `query` |

---

## 🧠 Détails Techniques

### Agent AI (`AIAgent`)
- `ChatClient` (Spring AI) vers OpenAI
- `MessageChatMemoryAdvisor` pour la mémoire de conversation
- `ToolCallbackProvider` pour exposer les outils MCP aux prompts

Pseudo-code :
```java
chatClient = builder
  .defaultSystem("Assistant avec contexte et JE NE SAIS PAS si aucun contexte")
  .defaultAdvisors(MessageChatMemoryAdvisor.builder(memory).build())
  .defaultToolCallbacks(tools)
  .build();
```

### RAG (`DocumentIndexor`)
1. Lecture PDF (`PagePdfDocumentReader`)
2. Split (`TokenTextSplitter`)
3. Embeddings (OpenAI)
4. Persistance (`SimpleVectorStore` → `store.json`)

### Bot Telegram
- Long polling via `TelegramLongPollingBot`
- Support texte + images (media list, GPT-4o Vision)
- Indicateur de frappe (`SendChatAction`) pour UX

---

## 📚 Ressources

### Vidéos
| Titre | Lien | Description |
|-------|------|-------------|
| Chatbot RAG avec Telegram | https://www.youtube.com/watch?v=Q12plqwksxk | Implémentation Telegram |
| Intégration RAG | https://www.youtube.com/watch?v=iIdmOcZcapM | Architecture RAG Spring AI |
| Images & MCP | https://www.youtube.com/watch?v=mOCYursBxtw | Vision AI + MCP |

### Docs
| Ressource | Lien |
|-----------|------|
| Spring AI | https://spring.io/projects/spring-ai |
| MCP Spec | https://modelcontextprotocol.io |
| OpenAI API | https://platform.openai.com/docs |
| Telegram Bot API | https://core.telegram.org/bots/api |

### Concepts
| Concept | Description |
|---------|-------------|
| RAG | Retrieval Augmented Generation (LLM + docs) |
| MCP | Model Context Protocol pour exposer des outils |
| Embeddings | Vecteurs pour similarité sémantique |
| Vector Store | Persistance des vecteurs/chunks |
| Chat Memory | Contexte conversationnel persistant |

---

## 👤 Auteur

<div align="center"> 

**Meryem HAMIDI**

Étudiante en 5ème année Ingénierie Informatique et Réseaux (5IIR)  
École Marocaine des Sciences de l'Ingénieur (EMSI)

[![GitHub](https://img.shields.io/badge/GitHub-MeryemHamidi-181717?style=for-the-badge&logo=github)](https://github.com/MeryemHamidi)

</div>
