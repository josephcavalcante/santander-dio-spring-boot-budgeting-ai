# DIO Spring Boot Learning Track - Desafio Final (Spring AI)

Este repositório contém a minha entrega para o projeto final da trilha **DIO Spring Boot (Santander Bootcamps)**. O projeto principal foca na construção de uma API inteligente de orçamento utilizando **Spring Boot** e **Spring AI**.

## 🚀 O Projeto Principal: Assistente Financeiro AI (`05-spring-ai`)

O módulo principal deste repositório é o `05-spring-ai`. Nele, evoluí a API de orçamento base para processar comandos de voz e responder de forma inteligente utilizando a OpenAI. 

### ✨ Melhorias Implementadas no Desafio
Além da base do projeto, desenvolvi as seguintes evoluções:

- **Nova Funcionalidade via IA (Tool Calling)**: Implementei o caso de uso `CalculateTotalSpentByCategoryUseCase`, que permite à Inteligência Artificial consultar e somar todos os gastos de uma categoria específica (ex: *"Quanto gastei com mercado?"*).
- **Novo Endpoint REST**: Expus a funcionalidade de totalização também via API REST clássica (`GET /transactions/{category}/total`).
- **Interface Web de Testes**: Criei uma interface frontend simples em HTML/JS servida pelo próprio Spring Boot (porta 8081) para facilitar o teste prático de envio de áudio e reprodução da resposta da IA diretamente no navegador.
- **Ajustes de Infraestrutura**: Ajustes em `application.properties` para suportar uploads maiores e garantir a fluidez no envio dos áudios.

Para ver os detalhes de execução e testar, acesse o README do projeto principal: **[👉 05-spring-ai](05-spring-ai/README.md)**

---

## 📚 Módulos de Estudo da Trilha

Este repositório também contém o histórico dos módulos práticos construídos ao longo do bootcamp, que serviram de base arquitetural (Clean Architecture / DDD) para o projeto final:

- **[00-domain-driven-design](00-domain-driven-design/README.md)**: Fundamentos de DDD.
- **[01-spring-web](01-spring-web/README.md)**: Design de APIs REST.
- **[02-spring-data](02-spring-data/README.md)**: Acesso a múltiplos bancos de dados (MySQL, MongoDB, Redis, PostgreSQL).
- **[03-spring-security](03-spring-security/README.md)**: Autenticação e autorização.
- **[04-spring-cloud-openfeign](04-spring-cloud-openfeign/README.md)**: Integração com serviços externos (KYC/AML).

## 🛠️ Arquitetura Compartilhada

Todos os módulos, incluindo o projeto de IA, seguem os mesmos princípios consolidados:

1. **Arquitetura em Camadas (DDD)**: Divisão estrita entre `domain`, `application` e `infrastructure`.
2. **Uso estratégico de Records e Classes**: `class` para agregados e entidades mutáveis, `record` para DTOs e Value Objects imutáveis.
3. **Identificadores Fortemente Tipados**: Uso de wraps (ex: `TransactionId`) no lugar de tipos primitivos para segurança em tempo de compilação.
4. **Repository Pattern**: A inversão de dependência isolando regras de banco de dados do core da aplicação.
