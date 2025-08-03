# BackEnd
# Guia de Configuração e Execução do Projeto UniRoute

## Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [PostgreSQL](https://www.postgresql.org/download/)
- [Git](https://git-scm.com/) (opcional, para clonar o repositório)

---

## 1. Clonando o Repositório

```sh
git clone https://github.com/[diego-targino/pi-uni-route-api](https://github.com/diego-targino/pi-uni-route-api)
cd UniRoute
```

---

## 2. Configuração do Banco de Dados

O projeto utiliza o PostgreSQL como banco de dados padrão.

### 2.1. Crie um banco de dados

Acesse o PostgreSQL e crie um banco de dados, por exemplo:

```sql
CREATE DATABASE uniroute_db;
```

### 2.2. Configure a string de conexão

No arquivo `UniRoute.API/appsettings.json`, localize a seção de conexão com o banco de dados e ajuste conforme seu ambiente:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=uniroute_db;Username=seu_usuario;Password=sua_senha"
  }
}
```

> **Atenção:** Altere `seu_usuario` e `sua_senha` para os dados do seu PostgreSQL.

---

## 3. Aplicando as Migrations

No diretório do projeto `UniRoute.API`, execute:

```sh
dotnet ef database update
```

Isso criará as tabelas no banco de dados conforme o modelo da aplicação.

---

## 4. Executando o Projeto

No diretório raiz do projeto, execute:

```sh
dotnet build
dotnet run --project UniRoute.API/UniRoute.API.csproj
```

A API estará disponível em `http://localhost:80` (ou outra porta configurada).

---

## 5. Testando a API

Acesse a documentação Swagger em:

```
http://localhost:80/swagger
```

Lá você pode testar todos os endpoints disponíveis.

---


# FrontEnd

Este guia explica como preparar o ambiente, instalar dependências e executar o projeto UniRoute Web, uma aplicação React + Vite para rotas universitárias.

## Pré-requisitos

- [Node.js](https://nodejs.org/) (versão 18 ou superior recomendada)
- [npm](https://www.npmjs.com/) (geralmente já incluso com o Node.js)

## Passos para Configuração

1. **Clone o repositório** (se ainda não fez):
   ```sh
   git clone https://github.com/diego-targino/pi-uni-route-web
   cd pi-uni-route-web
   ```

2. **Instale as dependências:**
   ```sh
   npm install
   ```

3. **Instale as dependências do Leaflet e Geocoder:**
   ```sh
   npm install leaflet leaflet-control-geocoder
   ```

4. **Configure o arquivo `.env`:**
   - Crie um arquivo `.env` na raiz do projeto.
   - Adicione a variável `API_URL` com a URL do backend, por exemplo:
     ```env
     API_URL=https://sua-url-do-backend.com
     ```

## Executando o Projeto em Ambiente de Desenvolvimento

Execute o comando abaixo para iniciar o servidor de desenvolvimento:

```sh
npm run dev
```

O Vite irá iniciar a aplicação e exibir o endereço local (geralmente `http://localhost:5173`).
