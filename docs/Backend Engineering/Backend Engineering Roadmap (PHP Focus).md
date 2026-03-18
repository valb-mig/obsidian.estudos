
Autor: Ivalber  
Objetivo: **Evoluir de Backend Developer para Backend Engineer com foco em arquitetura e sistemas distribuídos.**

---

# Como usar este documento

Para cada tópico:

1. Estude o conceito
    
2. Faça um pequeno experimento ou projeto
    
3. Escreva o que aprendeu
    
4. Marque o check list
    

Use o espaço abaixo de cada item para registrar:

- conceitos importantes
    
- links
    
- problemas encontrados
    
- aprendizados
    

---

# 1. Arquitetura de Software

## Hexagonal Architecture (Ports and Adapters)

-  Entender problema que a arquitetura resolve
    
-  Entender Ports e Adapters
    
-  Criar projeto simples usando essa arquitetura
    
-  Separar domínio de infraestrutura
    
-  Implementar interface de repositório no domínio
    

### O que aprendi

```
- Arquitetura de Ports & Adapters

Objetivo de construir um código desacoplado, independente de serviços externos, lembra bastante clean archtecture mas usa outra lógica (Ports & Adapters)

- Adapters
Programas externos/Codigo que utiliza servicos fora do core da aplicação. 
Para esses adapters conversarem com o core de fato ai ultiliza-se as PORTS, implementa as interfaces de portas

- Ports
Meio de comunicação dos Adapters para o "codigo dominio/core code", Interfaces

Tem também dois tipos de Ports para melhorar a organização, o Driven e o Driving.

- Driven
  A Aplicação chama (Banco de dados...)
- Driving
  Chama a aplicação (API...)

Algo que pode lembrar é o conceito de Repository, crio a interface/port StorageRepository com o metodo store(),
ai crio, SqliteStorageRepository - MysqlStorageRepository, que são Adapters mas ultilizam a interface StorageRepository, então todas tem o metodo store(), logo minha aplicação não fica presa nem ao Mysql nem ao SQLite

```

---

## CQRS (Command Query Responsibility Segregation)

-  Entender separação entre leitura e escrita
    
-  Implementar Command e Command Handler
    
-  Criar Query separada para leitura
    
-  Testar ganho de organização no projeto
    

### O que aprendi

```
Anotações
```

---

# 2. Assincronismo e Mensageria

## RabbitMQ

-  Entender conceito de Message Broker
    
-  Criar Producer simples
    
-  Criar Consumer (Worker)
    
-  Processar tarefas assíncronas
    
-  Implementar retry
    

### O que aprendi

```
Anotações
```

---

## Event Driven Architecture

-  Entender eventos de domínio
    
-  Criar evento simples (UserCreated por exemplo)
    
-  Criar múltiplos consumidores do evento
    
-  Implementar desacoplamento entre serviços
    

### O que aprendi

```
Anotações
```

---

## Kafka (avançado)

-  Entender diferença entre Kafka e RabbitMQ
    
-  Entender Topics e Partitions
    
-  Criar Producer
    
-  Criar Consumer
    

### O que aprendi

```
Anotações
```

---

# 3. Cache e Performance

## Redis

-  Entender armazenamento em memória
    
-  Implementar cache de query
    
-  Implementar TTL
    
-  Implementar cache invalidation
    

### O que aprendi

```
Anotações
```

---

## Cache Distribuído

-  Entender problema de cache em múltiplas instâncias
    
-  Usar Redis como cache central
    
-  Implementar estratégia cache-aside
    

### O que aprendi

```
Anotações
```

---

# 4. Sistemas Distribuídos

-  Entender comunicação entre serviços
    
-  Estudar consistência eventual
    
-  Entender idempotência
    
-  Implementar retries seguros
    
-  Lidar com falhas de rede
    

### O que aprendi

```
Anotações
```

---

# 5. Observabilidade

-  Estruturar logs da aplicação
    
-  Criar métricas básicas
    
-  Implementar tracing de requests
    
-  Monitorar erros da aplicação
    

### O que aprendi

```
Anotações
```

---

# 6. Escalabilidade

-  Entender horizontal scaling
    
-  Criar aplicação stateless
    
-  Implementar load balancing
    
-  Usar cache para reduzir carga no banco
    

### O que aprendi

```
Anotações
```

---

# 7. Infraestrutura Web

## Nginx / Apache

-  Entender workers
    
-  Entender limites de conexão
    
-  Configurar compressão
    
-  Configurar cache headers
    

### O que aprendi

```
Anotações
```

---

# Fundamentos (Dominar no Sangue)

Esses tópicos devem ser constantemente revisitados.

-  POO avançado
    
-  Design Patterns
    
-  Clean Code
    
-  MVC
    
-  Domain Driven Design
    
-  Modelagem de domínio
    
-  Arquitetura de software
    

### Observações

```
Anotações gerais
```

---

# Ideias de projetos para praticar

## Projeto 1 — Sistema de pedidos com mensageria

Arquitetura:

- API PHP
    
- RabbitMQ
    
- Worker de processamento
    
- Redis cache
    

Fluxo:

Pedido criado  
↓  
Evento enviado para fila  
↓  
Worker processa pagamento  
↓  
Worker envia email

---

## Projeto 2 — API com CQRS

Implementar:

- Commands para escrita
    
- Queries para leitura
    
- Redis para cache de queries
    
- MySQL como banco principal
    

---

## Projeto 3 — Sistema orientado a eventos

Eventos:

UserRegistered  
OrderCreated  
PaymentApproved

Cada evento gera processamento independente.

---

# Estrutura recomendada no Obsidian

Sugestão de Vault:

```
Backend Engineering Vault

00 - Roadmap
    backend-roadmap.md

01 - Architecture
    hexagonal-architecture.md
    cqrs.md
    event-driven.md

02 - Infrastructure
    docker.md
    nginx.md
    apache.md

03 - Messaging
    rabbitmq.md
    kafka.md

04 - Performance
    redis.md
    cache-distributed.md

05 - Distributed Systems
    distributed-systems.md

06 - Observability
    logging.md
    metrics.md
    tracing.md

07 - Projects
    project-messaging-system.md
    project-cqrs-api.md
```

Cada nota pode ter:

- conceito
    
- exemplos
    
- código
    
- problemas encontrados
    

---

# Regra de estudo

Sempre seguir este ciclo:

1. Aprender conceito
    
2. Implementar
    
3. Escrever no Obsidian
    
4. Explicar para alguém ou postar
    

Isso fixa o conhecimento.

---