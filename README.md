# API de Agendamento de Tarefas

## Sobre o Projeto

Esta API faz parte de um sistema de gerenciamento e agendamento de tarefas desenvolvido com Java e Spring Boot. É responsável pela criação, gerenciamento e persistência de tarefas agendadas, integrando-se aos demais serviços para compor uma solução backend distribuída.

A aplicação utiliza MongoDB para persistência de dados e Spring Security para implementar mecanismos de segurança baseados em autenticação JWT.

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[BFF]

    B --> C[API de Usuários]
    B --> D[API de Agendamento de Tarefas]
    B --> E[API de Notificações]

    C --> F[(PostgreSQL)]
    D --> G[(MongoDB)]
    E --> H[Envio de E-mails]
```

## Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Web
- Spring Security
- Spring Data MongoDB
- Spring Cloud OpenFeign
- JWT
- MongoDB
- MapStruct

## Arquitetura e Repositórios Relacionados

O sistema é composto por três APIs independentes e uma aplicação BFF (Backend for Frontend), que atua como camada intermediária entre o cliente e os serviços backend.

- **API de Agendamento de Tarefas:** responsável pela criação e gerenciamento de tarefas.
- **API de Usuários:** responsável pelo gerenciamento de usuários.
- **API de Notificações:** responsável pelo envio de notificações por e-mail.
- **BFF:** centraliza e intermedeia a comunicação entre o cliente e os serviços.

### Outros repositórios do sistema

- [API de Usuários](https://github.com/DaviMesquita1908/usuario)
- [API de Notificações](https://github.com/DaviMesquita1908/notificacao)
- [BFF do Agendador](https://github.com/DaviMesquita1908/bff-agendador-tarefas)

**Repositório principal:** [Agendador de Tarefas](https://github.com/DaviMesquita1908/agendador-tarefas)
