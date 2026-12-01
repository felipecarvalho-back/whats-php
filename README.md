# 📱 Whats PHP — Chat Mobile Nativo em Tempo Real

Aplicativo mobile nativo (iOS & Android) de mensagens instantâneas desenvolvido com **Laravel 13**, **PHP 8.4** e **NativePHP Mobile v4**, projetado com arquitetura **Offline-First** em SQLite local e sincronização contínua com o backend **NestJS + Socket.IO (`api-mobile`)**.

Além da experiência clássica de mensagens estilo WhatsApp (agrupamento por data, envio otimista e confirmação de leitura com *double check* azul), o aplicativo incorpora um fluxo de **solicitações de conversa estilo Instagram Direct**, permitindo aceitar, recusar ou bloquear contatos antes de liberar o chat mútuo.

---

## ✨ Funcionalidades Implementadas

- **Autenticação JWT Flexível (`Login` & `Register`)**:
  - Login por **e-mail** ou **`@username`** (com resolução automática de perfil na API).
  - Cadastro de conta com nome, `@username`, e-mail e senha.
  - Sessão única persistida localmente na tabela `auth_sessions` e limpeza integral do cache local (mensagens, conversas e contatos) ao realizar logout para proteção de privacidade.
  - **Configuração dinâmica de servidor na própria tela**: permite alterar a URL da API em tempo de execução (útil para alternar entre `localhost`, emulador Android `10.0.2.2` ou IP da rede local).
- **Arquitetura Offline-First & Outbox Pattern (`ChatSyncService`)**:
  - Histórico completo salvo em **SQLite embarcado**, garantindo abertura instantânea do aplicativo sem telas de carregamento.
  - **Envio otimista**: novas mensagens são gravadas imediatamente no banco local com `temp_id` e status `pending`, atualizando a interface na hora antes mesmo da resposta HTTP.
  - **Reenvio automático (`retryPendingMessages`)**: mensagens enviadas sem conexão (`Native\Mobile\Facades\Network`) permanecem na fila local e são despachadas em ordem cronológica assim que a rede é restabelecida.
- **Confirmação de Leitura e Ciclo de Status (Double Check Azul)**:
  - Suporte completo aos estados `PENDING` (🕒), `SENT` (✔️ cinza), `DELIVERED` (✔️✔️ cinza) e `READ` (✔️✔️ azul `#34B7F1`).
  - Marcação automática de leitura em lote (`PATCH /conversations/:id/read`) ao abrir ou sincronizar a conversa, zerando o contador de não lidas (`unread_count`).
- **Solicitações de Mensagem Estilo Instagram Direct (`Requests`)**:
  - Banner dedicado na tela inicial indicando solicitações pendentes (`PENDING`).
  - Rodapé de decisão dentro do chat para **Aceitar**, **Recusar** ou **Bloquear usuário** (`POST /users/:id/block`).
- **Busca Global de Contatos e Usuários (`Contacts`)**:
  - Pesquisa em tempo real no cache local e na API remota (`GET /users/search` com fallback exato em `GET /users/by-username/:username`) para iniciar novas conversas rapidamente.
- **Interface 100% Nativa com NativePHP Edge Components**:
  - Construída com componentes nativos (`<native:top-bar>`, `<native:list>`, `<native:scroll-view scroll-anchor="bottom">`, `<native:fab>`, `<native:bottom-bar>`) e atualização reativa via atributo `#[Poll]` (`2.5s` no chat ativo, `3s` na lista de conversas e `3.5s` nas solicitações).
  - Divisores cronológicos automáticos de mensagens em português (`Hoje`, `Ontem`, `27 de agosto`, etc.).

---

## 🏗️ Arquitetura e Integração (`api-mobile`)

```text
┌──────────────────────────────────────────────────────────────┐
│                 APP MOBILE (whats-php)                       │
│  • UI Nativa: NativePHP Mobile v4 + Edge Components (Blade)  │
│  • Persistência Offline-First: SQLite Local + Eloquent ORM   │
│  • Sincronização: ChatSyncService + #[Poll] + Outbox Queue   │
└──────────────────────────────┬───────────────────────────────┘
                               │ REST HTTP (Bearer JWT)
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                BACKEND API (api-mobile / NestJS)             │
│  • Autenticação JWT (/auth/login, /auth/register)            │
│  • Conversas, Solicitações Direct e Bloqueio de Usuários     │
│  • Mensagens, Status de Entrega/Leitura e WebSockets/FCM     │
└──────────────────────────────────────────────────────────────┘
```

### Principais Endpoints Consumidos pelo `ApiService`
| Método | Endpoint | Finalidade |
| :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Autenticação do usuário e obtenção do token JWT |
| `POST` | `/api/auth/register` | Criação de nova conta com suporte a `@username` |
| `GET` | `/api/conversations` | Listagem de conversas aceitas e contador `unreadCount` |
| `POST` | `/api/conversations` | Criação de conversa direta com um contato |
| `GET` | `/api/conversations/:id/messages` | Sincronização de mensagens e status da conversa |
| `POST` | `/api/conversations/:id/messages` | Envio de mensagem com conciliação via `tempId` |
| `PATCH` | `/api/conversations/:id/read` | Marcação de todas as mensagens recebidas como lidas |
| `GET` | `/api/conversations/requests` | Consulta de solicitações de conversa pendentes |
| `POST` | `/api/conversations/request` | Envio de solicitação inicial por `@username` |
| `PATCH` | `/api/conversations/:id/accept` | Aceite de solicitação de conversa |
| `PATCH` | `/api/conversations/:id/reject` | Recusa de solicitação de conversa |
| `GET` | `/api/users/contacts` | Sincronização da lista de contatos |
| `GET` | `/api/users/search?q=...` | Busca de usuários por nome ou `@username` |
| `GET` | `/api/users/by-username/:username` | Resolução de usuário exato por `@username` |
| `POST` | `/api/users/:id/block` | Bloqueio de contato/remetente |
| `POST` | `/api/users/fcm-token` | Registro do token do dispositivo para Push Notifications |

---

## 🛠️ Tecnologias Utilizadas

- **PHP 8.4** & **Laravel 13**
- **NativePHP Mobile v4** (`nativephp/mobile`)
- **NativePHP Mobile UI** (`nativephp/mobile-ui` — Edge Native Components)
- **NativePHP Mobile Network & Browser** (`nativephp/mobile-network`, `nativephp/mobile-browser`)
- **Enhanced Splash Screen** (`unloc/nativephp-enhanced-splash`)
- **SQLite** (banco embarcado no dispositivo com índices otimizados para leitura instantânea)
- **PestPHP v5** (testes automatizados)

---

## 📂 Estrutura Relevante do Projeto

```text
whats-php/
├── app/
│   ├── Icons/                      # Mapeamento de ícones nativos (iOS SF Symbols / Android Material)
│   ├── Models/                     # AuthSession, Contact, Conversation e Message (SQLite local)
│   ├── NativeComponents/           # Telas e componentes reativos (Conversations, Chat, Contacts, Requests, Login, Register)
│   └── Services/
│       ├── ApiService.php          # Cliente HTTP Bearer JWT integrado à api-mobile (NestJS)
│       ├── AuthService.php         # Gestão de sessão única local e limpeza segura no logout
│       └── ChatSyncService.php     # Sincronização bidirecional, Outbox Pattern e leitura em lote
├── config/
│   └── services.php                # Configuração de CHAT_API_BASE_URL
├── database/migrations/            # Criação das tabelas locais de chat e índices de performance
├── resources/views/native/         # Views Blade com componentes nativos (<native:*>)
├── routes/web.php                  # Rotas nativas (Route::native)
├── projeto.md                      # Proposta de arquitetura e roadmap do ecossistema
└── INTEGRACAO-VISUALIZACAO-LEITURA.md # Especificação técnica do Double Check Azul com NestJS
```

---

## 🚀 Como Instalar e Executar

### Pré-requisitos
- **PHP 8.4+** e **Composer**
- **Node.js & NPM**
- Ambiente mobile configurado (**Android Studio / SDK** para Android ou **Xcode** no macOS para iOS)
- Backend **`api-mobile`** (NestJS) em execução para sincronização online

### Passo a passo

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com/felipecarvalho-back/whats-php.git
   cd whats-php
   composer install
   npm install
   ```

2. **Configure o ambiente e o banco SQLite local:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   touch database/database.sqlite
   php artisan migrate
   ```

3. **Defina o endereço da API no `.env` (ou diretamente pelo botão de servidor na tela de Login do app):**
   ```env
   # Exemplo para Emulador Android apontando para o host local:
   CHAT_API_BASE_URL="http://10.0.2.2:3000/api"

   # Exemplo para Simulador iOS / Localhost:
   # CHAT_API_BASE_URL="http://127.0.0.1:3000/api"
   ```

4. **Instale e execute o projeto com NativePHP Mobile:**
   ```bash
   php artisan native:install
   php artisan native:run
   ```

---

## 👤 Autor

Desenvolvido por **Felipe Oropeza**  
GitHub: [@felipecarvalho-back](https://github.com/felipecarvalho-back)
