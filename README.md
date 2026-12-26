# Medical Scheduling API

> **Status: em construção** — definição técnica e roadmap. O código será publicado incrementalmente; nada aqui é apresentado como sistema já entregue.

API de agendamento de consultas médicas com controle de horários, prevenção de conflitos e autenticação com papéis (paciente, médico e administração).

## Problema

Agendamento parece simples até aparecerem os casos reais: dois pacientes tentando o mesmo horário ao mesmo tempo, cancelamento liberando vaga, médico com agenda recorrente e exceções, e paciente que não pode ver dados de outro paciente. O projeto concentra-se nessas regras.

## Arquitetura planejada

- **API REST** com Spring Boot: especialidades, médicos, agendas, consultas e cancelamentos
- **Prevenção de conflito** garantida no banco (constraint de unicidade por médico + horário), não só na aplicação
- **Autenticação JWT** com autorização por papel e por dono do recurso
- **Agenda recorrente** com exceções (feriados, folgas) modeladas explicitamente
- **Notificações** de confirmação e lembrete como eventos internos desacoplados da requisição

## Stack

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot, Spring Data JPA, Spring Security |
| Banco | PostgreSQL, Flyway (migrações) |
| Testes | JUnit 5, Mockito, Testcontainers |
| Infra local | Docker Compose |
| Documentação | OpenAPI / Swagger |

## Decisões técnicas

- Concorrência tratada na camada certa: a constraint do banco decide quem fica com o horário; a API traduz a violação para `409 Conflict`
- Horários armazenados em UTC e convertidos na borda, com fuso do médico explícito na agenda
- Cancelamento é mudança de estado com histórico, nunca exclusão física da consulta
- Dados pessoais mínimos e nenhum dado real de paciente no repositório

## Roadmap

- [ ] Modelo de domínio e migrações iniciais
- [ ] Cadastro de médicos, especialidades e agendas
- [ ] Agendamento com prevenção de conflito e testes de concorrência
- [ ] Autenticação JWT e papéis
- [ ] Cancelamento, remarcação e histórico
- [ ] Lembretes e CI

## Autor

Arthur Henrique — Desenvolvedor Java Pleno · [LinkedIn](https://www.linkedin.com/in/arthur-henrique-lopes/) · [arthurhenrique.tech](https://arthurhenrique.tech/)
