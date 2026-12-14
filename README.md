<div align="center">

<img src="kurumi-cloud-neon-title.gif" alt="KURUMI CLOUD — animated neon banner" width="100%">

# 💜 KURUMI CLOUD

### Your Bots. Your Cloud. Your Control.

**Plataforma de gestão e futura hospedagem de bots.**

[![Status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-ff2d91?style=for-the-badge)](#-estado-do-projeto)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178c6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Integrated-ffca28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)
[![Docker](https://img.shields.io/badge/Docker-Panel%20Container-2496ed?style=for-the-badge&logo=docker)](https://www.docker.com/)
[![License: MIT]
https://img.shields.io/badge/WhatsApp-Contato-25D366?style=for-the-badge&logo=whatsapp&logoColor=white
(https://img.shields.io/badge/License-MIT-bb5cff?style=for-the-badge)](LICENSE)

</div>

---

## 🌌 Welcome to KURUMI CLOUD

A **KURUMI CLOUD** é um projeto de plataforma web pensado para simplificar a gestão de bots e preparar o caminho para uma infraestrutura própria de hospedagem.

O projeto combina uma interface moderna, autenticação de utilizadores e integrações cloud, com uma identidade visual inspirada em anime, tecnologia e neon roxo.

> **Estado atual:** em desenvolvimento. O painel web e integrações iniciais estão presentes no código. A execução real de bots requer um serviço Hosting Agent separado, que ainda precisa de ser implementado e validado.

## 📑 Índice

- [✨ Funcionalidades](#-funcionalidades)
- [🧰 Tecnologias](#-tecnologias)
- [🖥️ Estrutura do projeto](#️-estrutura-do-projeto)
- [🚀 Começar](#-começar)
- [🔑 Variáveis de ambiente](#-variáveis-de-ambiente)
- [🐳 Docker](#-docker)
- [🔌 API](#-api)
- [🗺️ Roadmap](#️-roadmap)
- [🔐 Segurança](#-segurança)
- [🤝 Contribuir](#-contribuir)
- [📜 Licença](#-licença)

---

## ✨ Funcionalidades

| Área | Situação |
|---|---|
| Aplicação web Next.js | Estrutura presente |
| Interface React | Estrutura presente |
| Firebase Authentication / Firestore | Integração inicial no código |
| Login Google | Configuração presente no código |
| API de estado da aplicação | Rota presente |
| Ações de instâncias | Rota inicial presente; requer revisão de segurança |
| Hosting Agent para executar bots | Por implementar |
| Infraestrutura VPS de produção | Por configurar |
| Gestão real de containers de bots | Por implementar e testar |

## 🧰 Tecnologias

<div align="center">

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-ffca28?logo=firebase)](https://firebase.google.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker)](https://www.docker.com/)

</div>

- **Next.js 15** — aplicação web e rotas de API.
- **React 19** — componentes da interface.
- **TypeScript** — tipagem e manutenção.
- **Firebase** — autenticação e Firestore.
- **Docker** — empacotamento do painel web.

## 🖥️ Estrutura do projeto

```text
kurumi-cloud/
├── app/                 # Páginas e rotas da aplicação
│   └── api/             # Endpoints da API
├── lib/                 # Integrações e bibliotecas
├── public/              # Recursos públicos
├── docs/                # Documentação do projeto
├── assets/              # Banner e recursos do README
├── Dockerfile           # Imagem do painel web
├── compose.yaml         # Execução do painel com Docker
├── package.json         # Dependências e scripts
├── .env.example         # Modelo de configuração
├── .gitignore
├── LICENSE
└── README.md
```

*A estrutura acima representa as áreas principais esperadas; confirma os nomes reais das pastas no teu repositório.*

## 🚀 Começar

### Requisitos

- Node.js compatível com a versão do projeto.
- npm.
- Projeto Firebase configurado, caso uses autenticação e Firestore.

### Instalação

```bash
git clone https://github.com/SEU-USUARIO/kurumi-cloud.git
cd kurumi-cloud
npm install
```

### Configuração

Cria um ficheiro `.env.local` a partir do modelo:

```bash
cp .env.example .env.local
```

No Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Preenche apenas as variáveis necessárias no teu ambiente local. Não publiques os valores secretos.

### Executar em desenvolvimento

```bash
npm run dev
```

Abre `http://localhost:3000`.

### Build de produção

```bash
npm run build
npm run start
```

## 🔑 Variáveis de ambiente

O projeto inclui um `.env.example` com estas variáveis de referência:

| Variável | Finalidade |
|---|---|
| `GEMINI_API_KEY` | Chave da integração Gemini |
| `APP_URL` | URL público da aplicação |
| `HOSTING_AGENT_URL` | Endereço do futuro Hosting Agent |
| `HOSTING_AGENT_TOKEN` | Token de comunicação com o agente |

**Nunca** coloques chaves reais, passwords ou tokens no README, em commits ou em capturas de ecrã públicas.

## 🐳 Docker

O Dockerfile e o Compose destinam-se a empacotar e executar **o painel web Next.js**.

```bash
docker compose -f compose.yaml up -d --build
```

Ver logs:

```bash
docker compose -f compose.yaml logs -f
```

Parar:

```bash
docker compose -f compose.yaml down
```

> Isto não é ainda o motor de hospedagem de bots. O Hosting Agent será um serviço separado e deverá ser desenvolvido com autenticação, isolamento e limites de recursos.

## 🔌 API

Rotas identificadas no código atual:

| Método | Rota | Observação |
|---|---|---|
| GET | `/api/v1/health` | Estado da aplicação e integrações |
| POST | `/api/v1/instances/action` | Encaminhamento inicial de ações de instâncias |

A rota de ações precisa de autenticação e autorização no servidor, validação da propriedade da instância e limites de utilização antes de ser ligada a uma VPS pública.

## 🗺️ Roadmap

- [x] Base inicial Next.js / React.
- [x] Integração inicial Firebase.
- [x] Rotas iniciais de API.
- [x] Docker para o painel web.
- [ ] Rever autenticação e autorização das rotas.
- [ ] Desenvolver o Hosting Agent.
- [ ] Implementar isolamento e quotas por instância.
- [ ] Testar ciclo de vida dos bots numa VPS de testes.
- [ ] Configurar domínio, HTTPS, backups e monitorização.
- [ ] Validar o período de teste de 14 dias no fluxo completo.

## 🔐 Segurança

A segurança é requisito fundamental antes de qualquer lançamento público.

- Proteger endpoints com autenticação no servidor.
- Verificar que cada utilizador só controla as próprias instâncias.
- Não aceitar comandos shell arbitrários enviados pelo browser.
- Não expor o socket Docker do host ao painel web.
- Aplicar isolamento, quotas de CPU/RAM e limites por utilizador no Hosting Agent.
- Guardar segredos em variáveis de ambiente ou gestor de segredos.
- Configurar HTTPS, firewall, atualizações e backups.

Para reportar uma vulnerabilidade, contacta os mantenedores de forma privada. Não publiques credenciais nem detalhes exploráveis numa issue pública.

## 🤝 Contribuir

Contribuições, sugestões e relatórios de erros são bem-vindos.

1. Faz um fork do repositório.
2. Cria uma branch para a tua alteração.
3. Mantém as alterações pequenas e documentadas.
4. Abre um Pull Request com uma descrição clara.

Antes de contribuir, confirma que tens direito de partilhar o código e os recursos enviados.

## 📜 Licença

Este projeto é distribuído sob a **MIT License**. Consulta o ficheiro [`LICENSE`](LICENSE) para os termos completos.

---

<div align="center">

### 💜 KURUMI CLOUD

**Built for the next generation of bot hosting.**

*Technology • Cloud • Creativity*

</div>
