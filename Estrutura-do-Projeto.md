# Backend

O projeto UniRoute é uma solução modular desenvolvida em .NET 8, organizada em múltiplos projetos para promover separação de responsabilidades, escalabilidade e manutenção facilitada.

## Visão Geral dos Projetos

| Projeto                  | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| UniRoute.API             | Camada de apresentação (Web API REST).                                    |
| UniRoute.Application     | Camada de aplicação (serviços, regras de negócio).                        |
| UniRoute.Domain          | Camada de domínio (entidades, DTOs, interfaces, validações, mensagens).   |
| UniRoute.Infrastructure  | Camada de infraestrutura (acesso a dados, repositórios, EF Core).         |
| UniRoute.CrossCutting    | Componentes e serviços compartilhados (IoC, extensões, integrações).      |

---

## Detalhamento dos Projetos

### UniRoute.API

- Responsável por expor os endpoints REST.
- Contém controllers, filtros, mapeamentos (AutoMapper), validações e configuração do pipeline HTTP.
- Depende das camadas Application, Domain e CrossCutting.

### UniRoute.Application

- Implementa a lógica de negócio e orquestra as operações entre domínio e infraestrutura.
- Contém serviços (ex: StudentService, AddressService).
- Depende da camada Domain.

### UniRoute.Domain

- Define as entidades do domínio, DTOs, interfaces de repositórios e serviços, mensagens e validações.
- Não possui dependências de outras camadas do projeto.

### UniRoute.Infrastructure

- Implementa o acesso a dados (repositórios, Entity Framework Core, configurações de entidades).
- Depende da camada Domain.

### UniRoute.CrossCutting

- Contém componentes reutilizáveis e configurações compartilhadas, como injeção de dependência (IoC), extensões e integrações.
- Depende das camadas Application e Infrastructure.

---

## Fluxo de Dependências

```
UniRoute.API
   ├──> UniRoute.Application
   │       └──> UniRoute.Domain
   ├──> UniRoute.CrossCutting
   │       ├──> UniRoute.Application
   │       └──> UniRoute.Infrastructure
   └──> UniRoute.Infrastructure
           └──> UniRoute.Domain
```

---

## Observações

- O projeto segue boas práticas de arquitetura em camadas, facilitando testes, manutenção e evolução.
- O uso de DTOs, validações e mensagens centralizadas garante padronização e robustez.
- A separação clara entre domínio, aplicação e infraestrutura permite fácil adaptação a novas tecnologias ou requisitos.

---
# FrontEnd

Este projeto é uma aplicação web desenvolvida em React + Vite para o sistema de rotas universitárias UniRoute. Abaixo está uma explicação da estrutura dos principais diretórios e arquivos do projeto.

## Raiz do Projeto
- **index.html**: Arquivo HTML principal que serve como ponto de entrada da aplicação.
- **package.json**: Gerencia as dependências, scripts e metadados do projeto.
- **vite.config.js**: Configuração do Vite para build e desenvolvimento.
- **eslint.config.js**: Configuração do ESLint para padronização e qualidade do código.
- **README.md**: Documentação inicial do projeto.
- **EXEMPLOS_SQL.md**: (Reservado para exemplos de SQL, atualmente vazio).

## Diretórios Principais

### public/
- Contém arquivos estáticos acessíveis diretamente, como imagens e ícones (ex: `vite.svg`).

### src/
Contém todo o código-fonte da aplicação.

#### src/components/
Componentes React reutilizáveis, incluindo:
- **AddressForm.jsx**: Formulário para cadastro/edição de endereço do usuário.
- **BusStopPopup.jsx**: Popup com informações do ponto de ônibus.
- **BusStops.jsx**: Lista e detalhes dos pontos de ônibus.
- **Dashboard.jsx**: Tela principal do usuário autenticado, com mapa e funcionalidades.
- **ErrorBoundary.jsx**: Componente para tratamento global de erros.
- **FloatingMenu.jsx**: Menu flutuante com ações do usuário.
- **Login.jsx**: Tela de login.
- **ProtectedRoute.jsx**: Protege rotas que exigem autenticação.
- **Register.jsx**: Tela de cadastro de usuário.

#### src/constants/
- **index.js**: Constantes globais, como endpoints de API e mensagens de erro.

#### src/services/
Serviços para comunicação com a API:
- **authService.js**: Autenticação e gerenciamento de usuário.
- **busStopService.js**: Consumo dos endpoints de pontos de ônibus.

#### src/store/
Gerenciamento de estado global usando Zustand:
- **authStore.js**: Estado de autenticação e usuário.

#### src/utils/
Funções utilitárias:
- **mapUtils.js**: Cálculos de distância, localização e utilidades para mapas.

#### src/assets/
Imagens e SVGs utilizados na interface.

#### src/styles/
Arquivos CSS organizados por contexto:
- **auth.css**: Estilos para telas de autenticação.
- **dashboard.css**: Estilos para o dashboard e componentes relacionados.
- **map.css**: Estilos para o mapa e popups.
- **modal.css**: Estilos para modais e formulários.

#### src/App.jsx
Componente principal que define as rotas da aplicação.

#### src/main.jsx
Ponto de entrada do React, renderiza o App e o ErrorBoundary.

#### src/index.css
Estilos globais e variáveis CSS.
