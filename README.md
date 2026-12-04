# Trocabook

Plataforma multiplataforma (**Web e Mobile**) desenvolvida por alunos do curso de **Desenvolvimento de Software Multiplataforma** da **Fatec Diadema**, voltada para a troca e comercialização de livros novos e usados. O projeto busca incentivar o acesso à leitura, prolongar o ciclo de vida dos exemplares e promover práticas de economia circular e consumo sustentável.

## Alinhamento com a ODS 12 (Agenda 2030 da ONU)

<img src="https://github.com/user-attachments/assets/ae96e654-7c43-441f-bb4c-50ed3c802a7d" alt="ODS 12" width="130" height="130">

O **Trocabook** está alinhado ao **Objetivo de Desenvolvimento Sustentável 12 (ODS 12 – Consumo e Produção Responsáveis)** da Agenda 2030 da ONU, contribuindo para a reutilização consciente de bens impressos e redução do descarte precoce de livros.

---

## Demonstração da Plataforma

[![Assistir à demonstração do Trocabook](https://img.youtube.com/vi/zeOTtippiWM/maxresdefault.jpg)](https://youtu.be/zeOTtippiWM)

[Assistir ao vídeo de demonstração no YouTube](https://youtu.be/zeOTtippiWM)

---

## Arquitetura e Ecossistema

O **Trocabook** adota uma arquitetura distribuída orientada a microsserviços, separando a aplicação Web principal (padrão **MVC** com camada de serviços e clientes **OpenFeign**) de serviços especializados de domínio, comunicação em tempo real e inteligência de dados:

- **Aplicação Web Principal (`Trocabook-web`):** Interface Web em Spring Boot + Thymeleaf e JavaScript ES6, responsável pela gestão de usuários, anúncios, negociações e orquestração das chamadas aos microsserviços (com mecanismos de resiliência e fallback).
- **Aplicativo Mobile Android (`Trocabook-mobile`):** Versão nativa Android (Java/XML) integrada ao ecossistema via Firebase.
- **Backend Central & Persistência:** Autenticação e persistência principal com Google Firebase (Auth e Firestore).
- **Microsserviço de Chat em Tempo Real:** Serviço independente em Java/Spring Boot com MongoDB, mensageria assíncrona via RabbitMQ e entrega em tempo real via WebSockets (STOMP/SockJS).
- **Microsserviço de Recomendação Personalizada:** Serviço em Python/FastAPI que calcula recomendações de livros com base em TF-IDF e similaridade do cosseno sobre histórico de interações.
- **Microsserviço de Analytics:** Serviço em Python/FastAPI voltado à análise de indicadores e previsões temporais de anúncios e negociações.
- **Microsserviço Administrativo:** Módulo dedicado à administração e moderação da plataforma.

### Repositórios Relacionados

| Componente | Repositório |
| :--- | :--- |
| **Aplicação Web** | [Viniacamp/Trocabook-web](https://github.com/Viniacamp/Trocabook-web) |
| **Aplicativo Mobile Android** | [Viniacamp/Trocabook-mobile](https://github.com/Viniacamp/Trocabook-mobile) |
| **Microsserviço de Chat** | [PedroAmaralMa/TrocabookChatService](https://github.com/PedroAmaralMa/TrocabookChatService) |
| **Microsserviço de Recomendação** | [PedroAmaralMa/trocabook-recomendacao-service](https://github.com/PedroAmaralMa/trocabook-recomendacao-service) |
| **Microsserviço de Analytics** | [PedroAmaralMa/trocabook-analytics-service](https://github.com/PedroAmaralMa/trocabook-analytics-service) |
| **Microsserviço Administrativo** | [PedroAmaralMa/TrocabookAdminService](https://github.com/PedroAmaralMa/TrocabookAdminService) |
| **Documentação Técnica** | [PedroAmaralMa/trocabook-docs](https://github.com/PedroAmaralMa/trocabook-docs) |

---

## Estrutura do Projeto (`Trocabook-web`)

```text
Trocabook-web/
├── src/
│   ├── main/
│   │   ├── java/com/trocabook/Trocabook/
│   │   │   ├── adapter/            # Adaptadores de integração com APIs externas (ex.: Google Books API)
│   │   │   ├── config/             # Configurações de Spring, Firebase, Cache, Feign e JWT interno
│   │   │   ├── controllers/        # Controladores MVC e endpoints AJAX/REST
│   │   │   │   ├── request/        # Objetos de entrada (Requests) das requisições
│   │   │   │   └── response/       # Objetos de saída e envelopes de resposta (Responses)
│   │   │   ├── model/              # Entidades de domínio (Anúncio, Livro, Negociação, Usuário, Interação)
│   │   │   │   └── dto/            # Data Transfer Objects compartilhados entre camadas e serviços
│   │   │   ├── repository/         # Contratos de acesso a dados
│   │   │   │   └── impl/           # Implementações de persistência integradas ao Firebase Firestore
│   │   │   ├── security/           # Configuração de Spring Security, filtros Firebase e autenticação interna
│   │   │   └── service/            # Interfaces da camada de regras de negócio
│   │   │       ├── feign/          # Clientes OpenFeign para microsserviços (Chat, Analytics, Recomendação) e APIs externas
│   │   │       └── impl/           # Implementações das regras de negócio, integrações e fallbacks
│   │   └── resources/
│   │       ├── static/             # Recursos estáticos do front-end
│   │       │   ├── css/            # Folhas de estilo globais, layout e componentes do chat
│   │       │   ├── img/            # Imagens e ícones estáticos da aplicação
│   │       │   └── js/             # Scripts modulares ES6 (módulos admin/, anuncio/ e chat/)
│   │       └── templates/          # Páginas HTML renderizadas com Thymeleaf (admin/, chat/, email/, negociacao/)
│   └── test/
│       └── java/com/trocabook/Trocabook/
│           ├── controllers/        # Testes unitários dos controladores (JUnit 5 e Mockito)
│           └── service/
│               └── impl/           # Testes unitários da camada de serviço e fallbacks
├── e2e/                            # Suíte de testes End-to-End (Playwright)
├── pom.xml                         # Dependências Maven e configuração do Spring Boot
└── playwright.config.js            # Configuração de execução dos testes E2E
```

---

## Stack Tecnológica

[![Tecnologias do Ecossistema](https://skillicons.dev/icons?i=java,spring,html,css,js,python,fastapi,firebase,mongodb,rabbitmq,androidstudio,azure&theme=light)](https://skillicons.dev)

- **Back-end Web:** Java 21, Spring Boot, OpenFeign, Spring Security
- **Front-end Web:** Thymeleaf, HTML5, CSS3, JavaScript ES6 / Fetch API
- **Mobile:** Android nativo (Java / XML)
- **Microsserviços Analíticos e IA:** Python, FastAPI
- **Bancos de Dados e Mensageria:** Google Firebase (Firestore e Auth), MongoDB, RabbitMQ, WebSockets (STOMP/SockJS)
- **APIs Externas:** Google Books API, Groq API
- **Cloud e Infraestrutura:** Microsoft Azure, Render, Docker
- **Qualidade, Testes e Segurança:** JUnit 5, Mockito, Pytest (`pytest-cov`), Playwright, Snyk, OWASP Top 10, OAuth2 / JWT (RSA), Google reCAPTCHA

---

## Principais Funcionalidades

- **Cadastro Automatizado de Livros:** Busca de metadados literários (título, autores, descrição, capa e categorias) pela **Google Books API** por meio de chamadas assíncronas AJAX (Fetch API), modal de carregamento dinâmico e feedback via Snackbar.
- **Feed com Recomendação Personalizada:** Ranqueamento de obras baseado no histórico de interações do usuário utilizando vetorização **TF-IDF** e **similaridade do cosseno**.
- **Chat em Tempo Real:** Troca, edição e exclusão de mensagens entre compradores e anunciantes via **WebSockets (STOMP/SockJS)** e **RabbitMQ**, com fallback automático entre instâncias em nuvem (Azure e Render).
- **Gestão de Anúncios e Negociações:** Criação, edição, pesquisa e gerenciamento de anúncios de troca ou venda, além do fluxo completo de propostas, aceites, recusas e finalizações dentro do chat.

---

## Inteligência Artificial, Recomendação e Analytics

Com base na documentação técnica e nos serviços especializados do ecossistema, o Trocabook aplica técnicas de Ciência de Dados, Machine Learning e Modelos de Linguagem em diferentes frentes:

- **Sistema de Recomendação Personalizada (`trocabook-recomendacao-service`):**
  - Representação vetorial de categorias e autores via **TF-IDF** com **similaridade do cosseno**, aplicando pesos de **75% para categoria** e **25% para autor**.
  - Ponderação do histórico de interações conforme o grau de interesse do leitor: **Pesquisa (`0.5`)**, **Visualização (`1.0`)** e **Início de Conversa (`3.0`)**.
  - Pré-filtragem de anúncios finalizados, obras já interagidas e anúncios do próprio usuário, além de cache em memória no Spring Boot (Caffeine) e fallback automático para seleção aleatória em caso de indisponibilidade do serviço.
- **Mineração de Dados e Previsão Temporal (`trocabook-analytics-service`):**
  - **AnuncioAnalytics & NegociacaoAnalytics:** Análise de indicadores, temporalidade de anúncios, afinidade entre categorias e ajuste probabilístico **Beta-Binomial** (SciPy).
  - **PrevisaoTemporalAnalytics:** Projeções de novos usuários e anúncios para horizontes de **1, 3, 6 e 12 meses** via **Regressão Linear** (scikit-learn), avaliadas com métricas **MAE** e **RMSE** frente a um baseline de persistência.
- **IA Generativa com Modelos Avançados (Groq):**
  - Documentada na apresentação do projeto para otimizar a descoberta e criação de anúncios por meio de **Busca Semântica Inteligente** (expansão de consultas em linguagem natural com sinônimos, temas e gêneros) e **Geração de Descrições** para anúncios a partir dos metadados do livro.

---

## Segurança da Aplicação

A segurança da aplicação combina diretrizes do **OWASP Top 10**, proteção de borda, autenticação federada e comunicação autenticada entre microsserviços:

- **Autenticação de Usuários e Sessão:** Autenticação via **Google Firebase Authentication** validada no servidor pelo filtro `FirebaseAuthenticationFilter`, com cache seguro de UID e perfil na sessão HTTP (`HttpSession`), proteção de rotas administrativas (`ROLE_ADMIN`) e controle de sessão com cookie `SameSite=Strict`.
- **Comunicação Interna entre Microsserviços (OAuth2 / JWT RSA):** Rotas internas (`/api/internal/**`) protegidas por uma cadeia stateless dedicada (`InternalSecurityConfig`), exigindo tokens **JWT assinados com chave pública RSA** (`InternalJwtConfig`), validação de emissor (`trocabook-admin-service`), audiência (`trocabook-api`) e escopo (`SCOPE_admin:usuarios`).
- **Hardening HTTP e Prevenção OWASP:**
  - Política rigorosa de **Content Security Policy (CSP)**, **HSTS** (`max-age=31536000`), **`X-Frame-Options: SAMEORIGIN`**, **`X-Content-Type-Options`**, **`Referrer-Policy`** e **`Permissions-Policy`**.
  - Proteção contra **Cross-Site Scripting (XSS)**, **Injection** e validação de tokens **CSRF**, além de armazenamento seguro de senhas com **BCrypt** e verificação anti-bot com **Google reCAPTCHA** (`score >= 0.5`).
  - Isolamento de clientes **OpenFeign** para evitar vazamento de credenciais em integrações externas (como a Google Books API).
- **Análise de Dependências:** Monitoramento contínuo de vulnerabilidades nas bibliotecas e pacotes do projeto com **Snyk**.

---

## Estratégia de Qualidade e Testes

A estratégia de validação do Trocabook é guiada pela técnica **Risk Poker** (Matriz de Risco), priorizando cobertura exaustiva nos requisitos críticos como o fluxo de negociação e o chat em tempo real:

- **Testes Unitários e de Integração em Java (`JUnit 5` + `Mockito`):**
  - Suíte robusta para as camadas críticas (`ChatControllerTest` e `ConversaServiceTest`), estruturada no padrão **BDD** (`// DADO`, `// QUANDO`, `// ENTÃO`), utilizando tratamento defensivo de exceções (`try-catch` com `fail` e `assertEquals`), verificação rigorosa de mocks (`verify`) e testes explícitos de resiliência e fallback (**Azure → Render** e indisponibilidade dupla).
- **Testes Automatizados nos Microsserviços Python (`Pytest` + `pytest-cov`):**
  - **Analytics:** 98 testes aprovados com **97% de cobertura geral de código**.
  - **Recomendação:** 22 testes aprovados cobrindo vetorização TF-IDF, similaridade do cosseno e filtragem de anúncios.
- **Testes End-to-End (E2E) com Playwright (`e2e/`):**
  - Executados com `npm run test:e2e` sobre o ambiente real integrado (Spring Boot, microsserviço de chat, MongoDB, RabbitMQ, Firebase Auth e WebSocket SockJS/STOMP sem mocks), validando autenticação real de dois usuários, persistência no histórico, entrega em tempo real, edição/exclusão, concorrência e reconexão automática após queda do WebSocket.
- **Testes Manuais e Avaliação Empírica de Usabilidade:**
  - Testes funcionais manuais nos fluxos principais e avaliação empírica com usuários reais, que orientou a adoção de chamadas assíncronas AJAX (Fetch API) com feedback visual na busca bibliográfica.

---

## Equipe, Membros Anteriores e Auxiliadores

### Equipe
- **Pedro Amaral Machado** — https://github.com/PedroAmaralMa
- **Rafaela Lima Rodrigues** — https://github.com/rafaela-lr
- **Thyago de Sousa Gonçalves** — https://github.com/thyago-sousa
- **Vinicius Soares de Almeida** — https://github.com/Viniacamp

### Membros anteriores
- Maria Clara Cavalcante
- Pedro Lucas de Faria Cardoso *(idealizador do Design System e logotipo da plataforma)*
- Wellington Barbosa da Silva

### Auxiliadores
*Professores e colaboradores que auxiliaram o projeto durante o curso:*
- Bruno Zolotareff dos Santos
- Carlos Ronny de Sousa
- Edson Saraiva de Almeida
- Evandro Francisco Lima Santos
- Leandro Reginaldo
- Lucio Nunes Lira
- Marco Antonio Tomé
- Marcos Vasconcelos de Oliveira
- Patricia Gallo de França
- Rafael Guem Murakami
- Renan Rodrigues Mendes
