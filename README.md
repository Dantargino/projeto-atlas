# Projeto Atlas 🌎

O **Projeto Atlas** é uma aplicação web desenvolvida em **.NET 10**, focada em escalabilidade e manutenção simplificada. Ele utiliza os princípios de **Clean Architecture** e **SOLID** para garantir um código desacoplado e testável.

## 🚀 Tecnologias e Ferramentas

### Backend
- **Linguagem:** C# [.NET 10.0]
- **Framework Web:** ASP.NET Core MVC
- **Acesso a Dados:** Entity Framework Core (ORM)
- **Banco de Dados:** SQL Server
- **Testes:** xUnit

### Frontend
- **Linguagem:** TypeScript / JavaScript
- **Estilização:** LESS / UIkit
- **Manipulação de DOM:** jQuery
- **Build & Bundling:** Webpack / npm

### DevOps & Infraestrutura
- **Containerização:** Docker & Docker Compose
- **CI/CD:** GitHub Actions
- **Versionamento:** Git (Seguindo o padrão Gitflow)

---

## 🏛️ Arquitetura do Projeto

A solução segue o padrão de camadas para separação de responsabilidades:

- **Atlas.Web**: Camada de apresentação (Controllers, Views e ViewModels).
- **Atlas.Core**: Camada de domínio (Entidades, Interfaces e Regras de Negócio).
- **Atlas.Data**: Camada de infraestrutura e persistência (Contexto do EF Core e Repositórios).
- **Atlas.Tests**: Projetos de testes unitários e de integração.

---

## 🛠️ Como Executar o Projeto

### Pré-requisitos
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Node.js & npm](https://nodejs.org/)

### Passo a Passo

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/Dantargino/projeto-atlas.git](https://github.com/Dantargino/projeto-atlas.git)
   cd projeto-atlas