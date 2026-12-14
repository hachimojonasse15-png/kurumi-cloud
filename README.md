<div align="center">

<!-- Animação de texto a escrever (neon roxo/rosa) por cima do banner -->
<a href="https://github.com/Dev|<D/R>/kurumi-cloud">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=800&size=28&duration=3200&pause=900&color=BB5CFF&center=true&vCenter=true&width=720&height=70&lines=%F0%9F%92%9C+KURUMI+CLOUD;Your+Bots.+Your+Cloud.+Your+Control.;Gest%C3%A3o+moderna+de+bots+%E2%9C%A8;Hospedagem+pr%C3%B3pria+em+breve+%E2%98%81%EF%B8%8F" alt="KURUMI CLOUD - animação de texto" />
</a>

<img src="kurumi-cloud-neon-title.gif" alt="KURUMI CLOUD — Animated Neon Banner" width="100%">

<br>

### 💜 **KURUMI CLOUD**
**Your Bots. Your Cloud. Your Control.**

*Plataforma moderna de gestão e futura hospedagem de bots.*

<br>

[![Status](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-ff2d91?style=for-the-badge)](#project-status)
[![License](https://img.shields.io/badge/LICENSE-MIT-bb5cff?style=for-the-badge)](LICENSE)
[![Author](https://img.shields.io/badge/AUTHOR-Dev%20%3CD%2FR%3E-9b5cff?style=for-the-badge)](#author)

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Integrated-ffca28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Docker](https://img.shields.io/badge/Docker-Hosting%20Technology-2496ed?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

[![WhatsApp](https://img.shields.io/badge/WhatsApp-CONTACTO-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/258870508082)

</div>

---

<a id="welcome"></a>
## 🌌 Welcome to KURUMI CLOUD

A **KURUMI CLOUD** é uma plataforma em desenvolvimento criada para simplificar a gestão de bots e preparar o caminho para uma infraestrutura própria de hospedagem.

O projeto combina uma interface moderna, autenticação de utilizadores e integrações cloud, com uma identidade visual inspirada em **anime, tecnologia e neon roxo**.

<a id="project-status"></a>

> [!IMPORTANT]
> **Estado atual: em desenvolvimento.**
> A aplicação tem uma estrutura inicial e integrações em desenvolvimento. A hospedagem real de bots depende de um **Hosting Agent** separado, que ainda precisa de ser implementado e validado.

---

## 📑 Índice

| | | |
|---|---|---|
| [✨ Features](#features) | [🧰 Tecnologias](#technologies) | [🏗️ Arquitetura](#architecture) |
| [🚀 Começar](#getting-started) | [🔑 Variáveis de ambiente](#environment-variables) | [🐳 Docker & Hosting](#docker--hosting) |
| [🔌 API](#api-reference) | [🗺️ Roadmap](#roadmap) | [🔐 Segurança](#security) |
| [🤝 Contribuir](#contributing) | [👨‍💻 Autor](#author) | [📜 Licença](#license) |

---

<a id="features"></a>
## ✨ Features

| Funcionalidade | Estado |
|---|---|
| 🖥️ Painel web moderno | 🟡 Estrutura inicial |
| 🔐 Autenticação de utilizadores | 🟡 Integração Firebase |
| 🔑 Login com Google | 🟡 Configuração presente |
| 🤖 Gestão de instâncias | 🟡 API inicial |
| ❤️ API de saúde da aplicação | 🟢 Rota disponível |
| 🧠 Integração com IA | 🟡 Configuração Gemini |
| ☁️ Infraestrutura VPS | 🔵 Planeada |
| 🐳 Motor de hospedagem Docker | 🔴 Por implementar |
| 🛰️ Hosting Agent | 🔴 Por implementar |
| 🚀 Deploy automático de bots | 🔵 Planeado |

> 🟢 Disponível · 🟡 Em desenvolvimento · 🔵 Planeado · 🔴 Por implementar

---

<a id="technologies"></a>
## 🧰 Tecnologias

| Tecnologia | Utilização |
|---|---|
| **Next.js 15** | Aplicação web e rotas de API |
| **React 19** | Interface e componentes |
| **TypeScript** | Tipagem e manutenção do código |
| **Firebase** | Autenticação e Firestore |
| **Google Gemini** | Integração de inteligência artificial |
| **Docker** | Tecnologia prevista para a infraestrutura de hospedagem |

---

<a id="architecture"></a>
## 🏗️ Arquitetura do projeto

A arquitetura da KURUMI CLOUD está organizada em componentes que serão integrados progressivamente.

```text
KURUMI-CLOUD/
├── app/
│   └── api/
│       └── v1/
├── lib/
├── public/
├── assets/
├── docs/
├── package.json
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

> [!NOTE]
> Esta é uma representação conceptual das áreas do projeto. Os serviços de **VPS**, **Docker Hosting** e **Hosting Agent** ainda precisam de implementação própria.

---

<a id="getting-started"></a>
## 🚀 Getting Started

### ⚙️ Requisitos

- Node.js
- npm
- Projeto Firebase configurado (para as funcionalidades que dependem dele)

### 📥 Instalação

**1. Clonar o repositório**

```bash
git clone https://github.com/SEU-USUARIO/kurumi-cloud.git
```

**2. Entrar na pasta do projeto**

```bash
cd kurumi-cloud
```

**3. Instalar as dependências**

```bash
npm install
```

**4. Configurar as variáveis de ambiente**

Cria um ficheiro `.env.local` com base no `.env.example`.

**5. Iniciar o servidor de desenvolvimento**

```bash
npm run dev
```

Abre no navegador: **http://localhost:3000**

### 🏭 Build de produção

```bash
npm run build
npm run start
```

---

<a id="environment-variables"></a>
## 🔑 Variáveis de ambiente

O projeto inclui um modelo de configuração com as seguintes variáveis:

| Variável | Descrição |
|---|---|
| `GEMINI_API_KEY` | Chave da API Gemini |
| `APP_URL` | Endereço da aplicação |
| `HOSTING_AGENT_URL` | Endereço do futuro Hosting Agent |
| `HOSTING_AGENT_TOKEN` | Token de comunicação com o agente |

> [!CAUTION]
> **Nunca** publiques chaves privadas, passwords ou tokens no repositório.

---

<a id="docker--hosting"></a>
## 🐳 Docker & Hosting

A KURUMI CLOUD prevê utilizar Docker para a execução isolada de instâncias de bots.

<details>
<summary><b>📋 Infraestrutura planeada (clica para abrir)</b></summary>

<br>

- 📦 Containers independentes por instância
- ⚡ Limites de CPU e memória
- 🧩 Gestão de processos
- 🔒 Comunicação segura com o Hosting Agent
- 🖧 Integração com servidores VPS
- 📊 Monitorização das instâncias

</details>

> [!WARNING]
> A infraestrutura completa de Docker Hosting e o Hosting Agent **ainda não estão implementados**. A configuração atual do painel web não deve ser confundida com um motor de hospedagem de bots.

---

<a id="api-reference"></a>
## 🔌 API Reference

Rotas iniciais identificadas no código:

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/api/v1/health` | Verificação do estado da aplicação |
| `POST` | `/api/v1/instances/action` | Encaminhamento inicial de ações de instâncias |

> [!WARNING]
> Antes de ligar estas ações a uma VPS pública, é necessário implementar **autenticação**, **autorização**, **validação da propriedade das instâncias** e **limites de utilização** no servidor.

---

<a id="roadmap"></a>
## 🗺️ Roadmap

O desenvolvimento será realizado progressivamente.

**✅ Concluído**

- [x] Aplicação Next.js inicial
- [x] Interface React
- [x] Integração inicial com Firebase
- [x] Rotas de API iniciais

**🚧 Próximos passos**

- [ ] Melhorar o painel de utilizador
- [ ] Rever autenticação e autorização
- [ ] Desenvolver o Hosting Agent
- [ ] Implementar execução isolada de bots
- [ ] Integrar infraestrutura VPS
- [ ] Implementar gestão real de containers Docker
- [ ] Configurar domínio e HTTPS
- [ ] Implementar monitorização e backups
- [ ] Validar o período de teste gratuito de 14 dias

---

<a id="security"></a>
## 🔐 Security

A segurança será uma prioridade fundamental da KURUMI CLOUD.

- 🛡️ Autenticação e autorização no servidor
- 👤 Verificação da propriedade de cada instância
- 📦 Isolamento de containers
- ⚡ Limites de CPU e memória
- 🔑 Proteção de credenciais e tokens
- 🔗 Comunicação segura entre serviços
- 🌐 HTTPS e firewall
- 💾 Backups e monitorização
- 🚫 Proibição de comandos arbitrários enviados diretamente pelo navegador

> [!TIP]
> Para comunicar vulnerabilidades, utiliza um **canal privado** com os mantenedores.

---

<a id="contributing"></a>
## 🤝 Contributing

Queres contribuir para a KURUMI CLOUD?

1. 🍴 Faz um **Fork** do repositório
2. 🌿 Cria uma nova **Branch**
3. ✏️ Realiza as tuas alterações
4. 🧪 Testa o código
5. 📬 Envia um **Pull Request** com uma descrição clara

Todas as contribuições devem respeitar a licença e os direitos dos recursos utilizados.

---

<a id="author"></a>
## 👨‍💻 Author

<div align="center">

[![Developer](https://img.shields.io/badge/DEVELOPER-Dev%20%3CD%2FR%3E-9b5cff?style=for-the-badge&logo=github)](https://github.com/Dev|<D/R>)

**Dev &lt;D/R&gt;**
Founder & Developer of KURUMI CLOUD

*Technology • Programming • Cloud • Innovation*

</div>

---

<a id="license"></a>
## 📜 License

Este projeto está disponibilizado sob a **MIT License**.

Consulta o ficheiro [`LICENSE`](LICENSE) para conhecer os termos completos de utilização, modificação e distribuição.

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=18&duration=4000&pause=1200&color=FF2D91&center=true&vCenter=true&width=600&height=40&lines=%F0%9F%92%9C+KURUMI+CLOUD;Built+for+the+next+generation+of+bot+hosting" alt="KURUMI CLOUD footer" />

**Technology • Cloud • Creativity**

*Made with dedication by Dev &lt;D/R&gt;*

</div>
