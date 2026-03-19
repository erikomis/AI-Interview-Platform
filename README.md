# AI Interview Platform

Plataforma de simulação de entrevistas técnicas com inteligência artificial, análise de visão computacional em tempo real, reconhecimento de voz e síntese de fala. Desenvolvida para preparação profissional com feedback detalhado sobre desempenho técnico e comportamental.

---

## Visão Geral

O sistema conduz entrevistas técnicas completas em português (PT-BR) ou inglês, onde um entrevistador de IA chamado **Alex** faz perguntas progressivas ao candidato. O número de perguntas varia conforme o modo de sessão escolhido (5, 10 ou 15 perguntas). Durante a entrevista, a webcam do usuário é analisada continuamente para medir contato visual, nível de estresse, confiança e postura. Ao final, um relatório detalhado é gerado com pontuações e recomendações.

O sistema possui autenticação completa com JWT, histórico persistente de entrevistas por usuário e suporte a múltiplos idiomas (PT-BR / EN).

---

## Arquitetura

O projeto é dividido em serviços orquestrados via Docker Compose:

```
┌─────────────────────────────────────────────────────┐
│                     Frontend                        │
│           Next.js 15 + React 19 (porta 3000)        │
└────────────────────┬────────────────────────────────┘
                     │ WebSocket + HTTP
┌────────────────────▼────────────────────────────────┐
│                     Backend                         │
│           NestJS + Clean Architecture (porta 8080)  │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │  Presentation → Application → Domain →       │   │
│  │  Infrastructure                              │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  Integra com serviços externos:                     │
│  • Ollama (LLM local)         porta 11434           │
│  • Whisper ASR (STT)          porta 9000            │
│  • Coqui TTS PT (voz PT-BR)   porta 5002            │
│  • Coqui TTS EN (voz EN)      porta 5003            │
│  • PostgreSQL (dados)         porta 5432            │
│  • Redis (sessões ativas)     porta 6379            │
│  • Vision Service             porta 8002            │
└────────────────────┬────────────────────────────────┘
                     │ HTTP
┌────────────────────▼────────────────────────────────┐
│                  Vision Service                     │
│        FastAPI + MediaPipe + OpenCV (porta 8002)    │
└─────────────────────────────────────────────────────┘
```

### Backend — Clean Architecture (4 camadas)

| Camada | Responsabilidade |
|--------|-----------------|
| **Presentation** | WebSocket Gateway e REST Controllers |
| **Application** | Use Cases (Auth, StartInterview, ProcessAnswer, GenerateFeedback) |
| **Domain** | Entidades, interfaces e regras de negócio |
| **Infrastructure** | Integrações externas (AI, TTS, STT, Vision, PostgreSQL, Redis, Mail) |

---

## Funcionalidades

### Autenticação

- Registro e login com email/senha (bcrypt)
- JWT com refresh token rotation (access 15min / refresh 7 dias)
- Verificação de email via link
- Esqueci minha senha / redefinição de senha
- Rate limiting e proteção contra brute force
- Sessões protegidas por cookie httpOnly + `session_hint`

### Entrevista com IA

- Modos de sessão: **Practice** (5 perguntas), **Full** (10 perguntas), **Intensive** (15 perguntas)
- Entrevistador "Alex" adaptado ao cargo e nível de experiência (junior / mid / senior)
- Suporte a idioma da entrevista: **PT-BR** ou **EN**
- Campo opcional de resumo do CV para personalizar as perguntas
- Avaliação contextual de cada resposta antes da próxima pergunta
- Suporte a respostas por texto ou áudio
- Interface disponível em **PT-BR e inglês** (i18n)

### Análise de Visão Computacional

- **MediaPipe Face Mesh**: detecção de 468 pontos faciais em tempo real
- **Contato visual**: rastreamento da posição da íris dentro dos olhos
- **Postura da cabeça**: estimativa 3D via solvePnP (yaw/pitch)
- **Nível de estresse**: análise de sobrancelhas, lábios e razão de aspecto dos olhos
- **Pontuação de confiança**: baseada em postura + contato visual
- **Suavização temporal**: filtro EMA por sessão

### Áudio

- **STT**: Whisper (modelo base, multilíngue) — transcrição automática
- **TTS**: Coqui TTS com voz portuguesa (`tts_models/pt/cv/vits`) e inglesa (`tts_models/en/ljspeech/vits`) — AI fala as perguntas
- **Gravação**: MediaRecorder API no navegador

### Histórico e Feedback

- Histórico persistente de entrevistas por usuário (PostgreSQL)
- Replay de entrevistas anteriores
- Pontuações em 4 dimensões: Técnica, Comunicação, Confiança, Clareza
- Pontos fortes e áreas de melhoria identificados pela IA
- Heatmap comportamental com timeline das métricas de visão
- Análise baseada tanto nas respostas quanto no comportamento não-verbal

---

## Tecnologias

### Frontend
- **Next.js 15.2.3** com React 19 e App Router
- **next-intl v4** (i18n PT-BR / EN com rotas `[locale]`)
- **TailwindCSS 3** + Radix UI (componentes acessíveis)
- **Framer Motion** (animações)
- **Socket.io-client 4.6** (comunicação em tempo real)
- **TypeScript 5**

### Backend
- **NestJS 10** com TypeScript
- **Socket.IO** (WebSocket gateway)
- **Drizzle ORM** + **PostgreSQL** (dados persistentes: usuários, entrevistas, mensagens, feedback)
- **Redis 7** (sessões de entrevista ativas)
- **@nestjs/jwt** + **Passport** (autenticação JWT)
- **bcrypt** (hash de senhas)
- **Nodemailer** (envio de emails)
- **class-validator / class-transformer** (validação de DTOs)
- **Jest** (testes unitários e integração)

### Vision Service
- **FastAPI 0.111** + Uvicorn
- **MediaPipe 0.10** (face mesh, landmarks)
- **OpenCV 4.9** headless
- **NumPy 1.26** + Pydantic 2.7

### Infraestrutura
- **Docker + Docker Compose** (stack completa)
- **Ollama** com modelo `llama3.1:8b` (LLM local, sem dependência de cloud)
- **Whisper ASR** (OpenAI, self-hosted)
- **Coqui TTS** PT + EN (self-hosted)
- **PostgreSQL 16** (persistência de dados)
- **Redis** (sessões de entrevista em andamento)

---

## Fluxo da Entrevista

```
1. Usuário se registra/faz login
2. Candidato informa nome, cargo, nível, idioma e modo de sessão
3. Backend cria entidade Interview e armazena no Redis (sessão ativa)
4. AI gera primeira pergunta (TTS → áudio enviado ao frontend)
5. Loop de perguntas (5 / 10 / 15 conforme modo):
   a. Candidato responde por texto ou áudio
   b. Se áudio: Whisper transcreve → texto enviado ao backend
   c. AI avalia a resposta e gera próxima pergunta
   d. Webcam envia frames → Vision Service analisa métricas
   e. Métricas influenciam dificuldade e tom do entrevistador
6. Após última pergunta: AI gera relatório completo
7. Entrevista persistida no PostgreSQL (histórico do usuário)
8. Frontend exibe FeedbackPanel com scores e heatmap
```

---

## Eventos WebSocket

### Cliente → Servidor
| Evento | Payload | Descrição |
|--------|---------|-----------|
| `start_interview` | `{ candidateId, role, language?, experienceLevel?, sessionMode?, cvSummary? }` | Inicia a entrevista |
| `user_answer` | `{ interviewId, answer, visionMetrics? }` | Resposta em texto |
| `audio_answer` | `{ interviewId, audioBase64, mimeType?, language?, visionMetrics? }` | Resposta em áudio (base64) |
| `vision_metrics` | `{ interviewId, frameBase64?, metrics? }` | Frame ou métricas de visão |

### Servidor → Cliente
| Evento | Payload | Descrição |
|--------|---------|-----------|
| `ai_question` | `{ interviewId, question, audioBase64? }` | Nova pergunta da IA |
| `ai_response` | `{ interviewId, response }` | Avaliação da resposta |
| `transcript` | `{ interviewId, text }` | Transcrição do áudio |
| `vision_result` | `{ eyeContact, stress, confidence, ... }` | Resultado da análise |
| `final_feedback` | `{ scores, strengths, improvements }` | Relatório final |
| `error` | `{ message }` | Mensagem de erro |

> **Autenticação WebSocket**: a conexão requer cookie `access_token` válido (JWT). Conexões sem token são recusadas.

---

## Modos de Sessão e Níveis

| sessionMode  | Perguntas |
|--------------|-----------|
| `practice`   | 5         |
| `full`       | 10        |
| `intensive`  | 15        |

| experienceLevel | Perfil                                               |
|-----------------|------------------------------------------------------|
| `junior`        | Fundamentos e conceitos básicos                      |
| `mid`           | Boas práticas, arquitetura e projetos reais          |
| `senior`        | Design de sistemas, performance e decisões complexas |

---

## Progressão de Perguntas

| Fase            | Foco                                    |
|-----------------|-----------------------------------------|
| Introdução      | Apresentação e experiência geral        |
| Básico          | Projetos e tecnologias utilizadas       |
| Intermediário   | Conceitos técnicos específicos          |
| Intermediário+  | Arquitetura e boas práticas             |
| Avançado        | Problemas complexos e trade-offs        |
| Avançado        | Cenários reais e decisões difíceis      |
| Sênior          | Performance e escalabilidade            |
| Sênior          | Design de sistemas ou edge cases        |
| Expert          | Tópico técnico avançado                 |
| Expert          | Pergunta desafio final                  |

---

## Estrutura de Pastas

```
projeto/
├── backend/
│   ├── src/
│   │   ├── domain/              # Entidades, interfaces, value objects
│   │   ├── application/
│   │   │   └── use-cases/       # auth (register, login, logout, refresh, verify-email,
│   │   │                        #       forgot-password, reset-password, get-profile)
│   │   │                        # interview (start-interview, process-answer, generate-feedback)
│   │   ├── infrastructure/
│   │   │   ├── ai/              # AIService (Ollama)
│   │   │   ├── audio/           # STTService (Whisper), TTSService (Coqui/Edge)
│   │   │   ├── vision/          # VisionService (cliente HTTP para Vision Service)
│   │   │   ├── auth/            # JwtStrategy, JwtRefreshStrategy, guards, TokenService
│   │   │   ├── database/        # DrizzleService (PostgreSQL), RedisService, schema
│   │   │   └── mail/            # MailService (Nodemailer)
│   │   └── presentation/
│   │       ├── controllers/     # AuthController, InterviewController
│   │       ├── gateways/        # InterviewGateway (WebSocket /interview)
│   │       └── decorators/      # @CurrentUser()
│   ├── drizzle.config.ts
│   ├── Dockerfile
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   └── [locale]/        # Rotas com i18n (pt / en)
│   │   │       ├── page.tsx     # Home (form de início)
│   │   │       ├── login/
│   │   │       ├── register/
│   │   │       ├── verify-email/
│   │   │       ├── forgot-password/
│   │   │       ├── reset-password/
│   │   │       ├── interview/   # Página principal da entrevista
│   │   │       └── history/     # Histórico e analytics
│   │   ├── components/
│   │   │   ├── auth/            # AuthForm
│   │   │   ├── interview/       # InterviewClient, Chat, Feedback, Heatmap, Replay
│   │   │   ├── audio/           # AudioRecorder
│   │   │   ├── video/           # VideoPreview com overlay de métricas
│   │   │   ├── avatar/          # AIAvatarScene (3D avatar)
│   │   │   └── ui/              # shadcn/ui components
│   │   ├── contexts/            # AuthContext (JWT state, token refresh)
│   │   ├── hooks/               # useWebSocket, useWebcam, useMicrophone
│   │   ├── i18n/                # Configuração next-intl (routing, request, navigation)
│   │   ├── messages/            # Traduções pt/ e en/ (namespaces por feature)
│   │   ├── services/            # auth.ts, socket.ts, api.ts
│   │   ├── middleware.ts        # Proteção de rotas + locale handling
│   │   └── types/               # Definições TypeScript
│   ├── Dockerfile
│   └── .env.local.example
│
├── vision/
│   ├── main.py                  # FastAPI + DI composition root
│   ├── domain/                  # entities.py, ports.py
│   ├── application/             # AnalyzeFrameUseCase, ClearSessionUseCase
│   ├── infrastructure/          # MediaPipeFaceAnalyzer, InMemorySessionRepository
│   ├── presentation/            # router.py (POST /analyze, DELETE /session/{id}, GET /health)
│   ├── requirements.txt
│   └── Dockerfile
│
└── docker-compose.yml
```

---

## Repositórios

Este projeto é um monorepo que utiliza **git submodules**. Cada serviço tem seu próprio repositório:

- **Backend** → [AI-Interview-Platform-backend](https://github.com/erikomis/AI-Interview-Platform-backend)
- **Frontend** → [AI-Interview-Platform-frontend](https://github.com/erikomis/AI-Interview-Platform-frontend)
- **Vision** → [AI-Interview-Platform-vision](https://github.com/erikomis/AI-Interview-Platform-vision)

### Clonar o projeto completo

```bash
git clone --recurse-submodules git@github.com:erikomis/AI-Interview-Platform.git
```

Se já clonou sem os submodules:

```bash
git submodule update --init --recursive
```

### Atualizar submodules para o commit mais recente

```bash
git submodule update --remote --merge
```

---

## Como Executar

### Pré-requisitos
- Docker e Docker Compose instalados
- ~10GB de RAM disponível (Ollama + Whisper + PostgreSQL + outros)
- GPU opcional (melhora performance do Whisper e Ollama)

### 1. Configurar variáveis de ambiente

```bash
# Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.local.example frontend/.env.local
```

### 2. Subir o stack completo

```bash
docker compose up --build
```

### 3. Baixar o modelo LLM (primeira execução)

```bash
docker exec -it ollama ollama pull llama3.1:8b
```

### 4. Acessar

| Serviço | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8080 |
| Vision Service | http://localhost:8002 |

---

## Variáveis de Ambiente

### Backend (`backend/.env`)

```env
# App
PORT=3000
NODE_ENV=development

# Ollama (local LLM)
OLLAMA_URL=http://ollama:11434
OLLAMA_MODEL=llama3.1:8b

# PostgreSQL
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/interviews

# Redis
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_ACCESS_SECRET=seu_secret_aqui
JWT_REFRESH_SECRET=seu_refresh_secret_aqui
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Whisper STT
WHISPER_API_URL=http://whisper:9000
WHISPER_MODEL=base

# TTS (Coqui)
TTS_PROVIDER=coqui
TTS_API_URL=http://coqui-pt:5002
TTS_API_URL_EN=http://coqui-en:5003

# Vision
VISION_API_URL=http://vision:8001

# Mail (Nodemailer)
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USER=
MAIL_PASS=
MAIL_FROM=noreply@example.com

# CORS
CORS_ORIGIN=http://localhost:3000
```

### Frontend (`frontend/.env.local`)

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:8080
NEXT_PUBLIC_WS_URL=http://localhost:8080
```

---

## Armazenamento de Dados

O sistema usa **dois mecanismos de armazenamento**:

### PostgreSQL (persistente)

- Usuários, tokens de refresh, entrevistas, mensagens e feedbacks
- Dados preservados entre reinicializações

### Redis (sessões ativas)

- Entrevistas em andamento com TTL de **1 hora**
- Cache de sessão para baixa latência durante a entrevista
- Dados perdidos em caso de reinicialização do Redis (entrevista concluída já foi persistida no PostgreSQL)

### Schema PostgreSQL

```text
users               → id, name, email, passwordHash, emailVerified, createdAt
refreshTokens       → id, userId, tokenHash, expiresAt, revokedAt
interviews          → id, userId, role, status, language, experienceLevel, createdAt
messages            → id, interviewId, role, content, createdAt
feedback            → id, interviewId, scores (JSON), strengths, improvements, createdAt
```

---

## Privacidade

O sistema foi projetado para operar **majoritariamente local**:

- LLM rodando via Ollama (sem OpenAI ou APIs externas de IA)
- Whisper e Coqui TTS self-hosted
- Apenas envio de emails usa serviço externo (SMTP configurável)

---

## Limitações Conhecidas

- Dados de sessão Redis perdidos em caso de reinicialização (entrevistas concluídas são salvas no PostgreSQL)
- Requer hardware significativo para rodar todos os serviços localmente
- 3D avatar desabilitado no SSR (carregado dinamicamente no cliente)
