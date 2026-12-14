<div align="center"><img src="kurumi-cloud-neon-title.gif" alt="KURUMI CLOUD — Animated Neon Banner" width="100%">💜 KURUMI CLOUD

Your Bots. Your Cloud. Your Control.

Plataforma moderna de gestão e futura hospedagem de bots.

""STATUS" (https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-ff2d91?style=for-the-badge)" (#-project-status)
""Next.js" (https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js)" (https://nextjs.org/)
""React" (https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react)" (https://react.dev/)
""TypeScript" (https://img.shields.io/badge/TypeScript-Ready-3178c6?style=for-the-badge&logo=typescript)" (https://www.typescriptlang.org/)
""Firebase" (https://img.shields.io/badge/Firebase-Integrated-ffca28?style=for-the-badge&logo=firebase)" (https://firebase.google.com/)
""Docker" (https://img.shields.io/badge/Docker-Hosting%20Technology-2496ed?style=for-the-badge&logo=docker)" (https://www.docker.com/)
""License" (https://img.shields.io/badge/LICENSE-MIT-bb5cff?style=for-the-badge)" (LICENSE)
""WhatsApp" (https://img.shields.io/badge/WhatsApp-CONTACT-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)" (https://wa.me/258870508082)
""Author" (https://img.shields.io/badge/AUTHOR-Dev%20%3CD%2FR%3E-9b5cff?style=for-the-badge)" (#-author)

</div>---

🌌 Welcome to KURUMI CLOUD

A KURUMI CLOUD é uma plataforma em desenvolvimento criada para simplificar a gestão de bots e preparar o caminho para uma infraestrutura própria de hospedagem.

O projeto combina uma interface moderna, autenticação de utilizadores e integrações cloud, com uma identidade visual inspirada em anime, tecnologia e neon roxo.

📌 Current Status

<kbd>IN DEVELOPMENT</kbd>

A aplicação possui uma estrutura inicial e integrações em desenvolvimento. A hospedagem real de bots depende de um Hosting Agent separado, que ainda precisa de ser implementado e validado.

---

📑 Table of Contents

- "✨ Features" (#-features)
- "🧰 Technologies" (#-technologies)
- "🏗️ Project Architecture" (#️-project-architecture)
- "🚀 Getting Started" (#-getting-started)
- "🔑 Environment Variables" (#-environment-variables)
- "🐳 Docker & Hosting" (#-docker--hosting)
- "🔌 API Reference" (#-api-reference)
- "🗺️ Roadmap" (#️-roadmap)
- "🔐 Security" (#-security)
- "🤝 Contributing" (#-contributing)
- "👨‍💻 Author" (#-author)
- "📜 License" (#-license)

---

✨ Features

Feature| Status
Modern Web Dashboard| Estrutura inicial
User Authentication| Integração Firebase
Google Login| Configuração presente
Instance Management| API inicial
Application Health API| Rota disponível
AI Integration| Configuração Gemini
VPS Infrastructure| Planeada
Docker Hosting Engine| Por implementar
Hosting Agent| Por implementar
Automated Bot Deployment| Planeado

---

🧰 Technologies

<div align="center">""Next.js" (https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js)" (https://nextjs.org/)
""React" (https://img.shields.io/badge/React-149eca?style=for-the-badge&logo=react)" (https://react.dev/)
""TypeScript" (https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript)" (https://www.typescriptlang.org/)
""Firebase" (https://img.shields.io/badge/Firebase-ffca28?style=for-the-badge&logo=firebase)" (https://firebase.google.com/)
""Docker" (https://img.shields.io/badge/Docker-2496ed?style=for-the-badge&logo=docker)" (https://www.docker.com/)

</div>- Next.js 15 — Aplicação web e rotas de API.
- React 19 — Interface e componentes.
- TypeScript — Tipagem e manutenção do código.
- Firebase — Autenticação e Firestore.
- Google Gemini — Integração de inteligência artificial.
- Docker — Tecnologia prevista para a infraestrutura de hospedagem.

---

🏗️ Project Architecture

A arquitetura da KURUMI CLOUD está organizada em componentes que serão integrados progressivamente.

KURUMI-CLOUD/
│
├── app/
│   └── api/
│       └── v1/
│
├── lib/
├── public/
├── assets/
├── docs/
│
├── package.json
├── .env.example
├── .gitignore
├── LICENSE
└── README.md

Nota: Esta é uma representação conceptual das áreas do projeto. Os serviços de VPS, Docker Hosting e Hosting Agent ainda precisam de implementação própria.

---

🚀 Getting Started

Requirements

Antes de executar o projeto, prepara:

- Node.js
- npm
- Projeto Firebase configurado, para as funcionalidades que dependem dele.

Installation

1. Clone the repository

git clone https://github.com/SEU-USUARIO/kurumi-cloud.git

2. Enter the project directory

cd kurumi-cloud

3. Install dependencies

npm install

4. Configure environment variables

Cria um ficheiro ".env.local" com base no ".env.example".

5. Start development server

npm run dev

Abre no navegador:

http://localhost:3000

Production Build

npm run build
npm run start

---

🔑 Environment Variables

O projeto disponibiliza um modelo de configuração com as seguintes variáveis:

Variable| Description
"GEMINI_API_KEY"| Chave da API Gemini
"APP_URL"| Endereço da aplicação
"HOSTING_AGENT_URL"| Endereço do futuro Hosting Agent
"HOSTING_AGENT_TOKEN"| Token de comunicação com o agente

Important: Nunca publiques chaves privadas, passwords ou tokens no repositório.

---

🐳 Docker & Hosting

A KURUMI CLOUD prevê utilizar Docker para a execução isolada de instâncias de bots.

A infraestrutura planeada inclui:

- Containers independentes por instância.
- Limites de CPU e memória.
- Gestão de processos.
- Comunicação segura com o Hosting Agent.
- Integração com servidores VPS.
- Monitorização das instâncias.

Nota: A infraestrutura completa de Docker Hosting e o Hosting Agent ainda não estão implementados. A configuração atual do painel web não deve ser confundida com um motor de hospedagem de bots.

---

🔌 API Reference

Rotas iniciais identificadas no código:

Method| Endpoint| Description
GET| "/api/v1/health"| Verificação do estado da aplicação
POST| "/api/v1/instances/action"| Encaminhamento inicial de ações de instâncias

Antes de ligar estas ações a uma VPS pública, é necessário implementar autenticação, autorização, validação da propriedade das instâncias e limites de utilização no servidor.

---

🗺️ Roadmap

O desenvolvimento será realizado progressivamente.

- [x] Initial Next.js application.
- [x] React interface.
- [x] Initial Firebase integration.
- [x] Initial API routes.
- [ ] Melhorar o painel de utilizador.
- [ ] Rever autenticação e autorização.
- [ ] Desenvolver o Hosting Agent.
- [ ] Implementar execução isolada de bots.
- [ ] Integrar infraestrutura VPS.
- [ ] Implementar gestão real de containers Docker.
- [ ] Configurar domínio e HTTPS.
- [ ] Implementar monitorização e backups.
- [ ] Validar o período de teste gratuito de 14 dias.

---

🔐 Security

A segurança será uma prioridade fundamental da KURUMI CLOUD.

- Autenticação e autorização no servidor.
- Verificação da propriedade de cada instância.
- Isolamento de containers.
- Limites de CPU e memória.
- Proteção de credenciais e tokens.
- Comunicação segura entre serviços.
- HTTPS e firewall.
- Backups e monitorização.
- Proibição de comandos arbitrários enviados diretamente pelo navegador.

Para comunicar vulnerabilidades, utiliza um canal privado com os mantenedores.

---

🤝 Contributing

Queres contribuir para a KURUMI CLOUD?

1. Faz um Fork do repositório.
2. Cria uma nova Branch.
3. Realiza as tuas alterações.
4. Testa o código.
5. Envia um Pull Request com uma descrição clara.

Todas as contribuições devem respeitar a licença e os direitos dos recursos utilizados.

---

👨‍💻 Author

<div align="center">""Developer" (https://img.shields.io/badge/DEVELOPER-Dev%20%3CD%2FR%3E-9b5cff?style=for-the-badge&logo=github)" (https://github.com/)

Dev <D/R>

Founder & Developer of KURUMI CLOUD

Technology • Programming • Cloud • Innovation

""WhatsApp" (https://img.shields.io/badge/CONTACT%20ME-WHATSAPP-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)" (https://wa.me/258870508082)

</div>---

📜 License

Este projeto está disponibilizado sob a MIT License.

Consulta o ficheiro "LICENSE" (LICENSE) para conhecer os termos completos de utilização, modificação e distribuição.

---

<div align="center">💜 KURUMI CLOUD

Your Bots. Your Cloud. Your Control.

Built for the next generation of bot hosting.

Technology • Cloud • Creativity

Made with dedication by Dev <D/R>

""WhatsApp" (https://img.shields.io/badge/WhatsApp-258870508082-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)" (https://wa.me/258870508082)

</div>
