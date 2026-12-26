# Medical Scheduling API

> **Em construção / In progress** — definição técnica e roadmap; código será publicado incrementalmente. / Technical definition and roadmap; code will be published incrementally.

**PT** — API de agendamento de consultas com prevenção de conflitos, agenda recorrente e autenticação por papéis.
**EN** — Medical appointment scheduling API with conflict prevention, recurring schedules and role-based authentication.

Java 21 · Spring Boot · PostgreSQL · Flyway · JUnit/Testcontainers · Docker · OpenAPI

## Problema · Problem

**PT** — Dois pacientes disputando o mesmo horário, cancelamento liberando vaga, agenda recorrente com exceções e privacidade entre pacientes: são essas regras que o projeto concentra.
**EN** — Two patients racing for the same slot, cancellations freeing time, recurring schedules with exceptions, and privacy between patients: those rules are the focus.

## Arquitetura planejada · Planned architecture

- Conflito garantido no banco (unicidade médico + horário), não só na aplicação / Conflict enforced by a database constraint, not only in app code
- JWT com papéis (paciente, médico, admin) e autorização por dono do recurso / JWT roles with per-owner authorization
- Agenda recorrente com exceções explícitas (feriados, folgas) / Recurring schedules with explicit exceptions
- Cancelamento como mudança de estado com histórico, nunca exclusão / Cancellation as a state change with history, never deletion
- Horários em UTC, convertidos na borda / Times stored in UTC, converted at the edge

## Roadmap

- [ ] Domínio e migrações / Domain model and migrations
- [ ] Médicos, especialidades e agendas / Doctors, specialties and schedules
- [ ] Agendamento anti-conflito + testes de concorrência / Conflict-safe booking + concurrency tests
- [ ] JWT e papéis / JWT and roles
- [ ] Cancelamento, remarcação e lembretes / Cancellation, rescheduling and reminders

Arthur Henrique — [LinkedIn](https://www.linkedin.com/in/arthur-henrique-lopes/) · [arthurhenrique.tech](https://arthurhenrique.tech/)
