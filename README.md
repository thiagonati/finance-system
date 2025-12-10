# Documentação Técnica Completa do Projeto de Finanças para Autônomos

## 📌 Sumário

1. Visão Geral do Projeto
2. Arquitetura Geral
3. Tecnologias e Bibliotecas Utilizadas
4. Estrutura de Pastas
5. Componentes da Arquitetura
6. Modelagem do Banco de Dados
7. Fluxos de Negócio
8. Integração com PIX
9. Estratégia de Geração de PDFs
10. Segurança e Autenticação
11. Estratégia de Testes
12. Mapeamento Geral do Projeto
13. Backlog do Sistema

---

# 1. Visão Geral do Projeto

O sistema tem como objetivo atender autônomos que precisam controlar:

-   Fluxo de caixa (entradas e saídas)
-   Categorias financeiras
-   Relatórios mensais
-   Emissão de cobranças via PIX
-   Exportação de relatórios em PDF

A arquitetura prioriza **escalabilidade, clareza e separação de responsabilidades**, usando uma combinação de **Clean Architecture** com práticas do **DDD Enxuto**.

---

# 2. Arquitetura Geral

A aplicação é dividida em quatro grandes camadas:

### **API Layer**

-   Controllers
-   Requests (validações)
-   Resources (transformers JSON)

### **Application Layer**

-   Serviços de aplicação
-   Use Cases
-   DTOs

### **Domain Layer (separado em `/domain`)**

-   Entities (Models do domínio)
-   Value Objects
-   Regras de negócio puras
-   Eventos de Domínio
-   Interfaces de Repositórios

### **Infrastructure Layer**

-   Repositórios Eloquent
-   Gateways externos (PIX, PDF, E-mail)
-   Jobs
-   Listeners
-   Providers

Essa separação garante baixo acoplamento, facilidade de manutenção e alto nível de testabilidade.

---

# 3. Tecnologias e Bibliotecas Utilizadas

### **Core Laravel**

-   Laravel 11
-   Sanctum (Autenticação)
-   Eloquent ORM

### **Filas e Jobs**

-   Redis
-   Laravel Queues

### **Integrações**

-   Guzzle (HTTP Client)
-   Drivers de PIX (implementação custom via Gateway)

### **PDF**

-   Snappy + wkhtmltopdf

### **Outras Bibliotecas**

-   Spatie/laravel-permission (opcional)
-   Pest ou PHPUnit para testes
-   Larastan para análise estática

---

# 4. Estrutura de Pastas

```
domain/
  Entities/
  ValueObjects/
  Events/
  Exceptions/
  Repositories/

app/
  Application/
    DTOs/
    UseCases/
    Services/

  Infrastructure/
    Persistence/Eloquent/Repositories/
    Gateways/Pix/
    Gateways/Pdf/
    Gateways/Mail/
    Jobs/
    Listeners/
    Providers/

  Http/
    Controllers/
    Requests/
    Resources/

  Support/
```

---

# 5. Componentes da Arquitetura

### **DTOs**

Objetos imutáveis usados para transportar dados entre camadas.

-   Ex: `TransactionDTO`, `InvoiceDTO`

### **Use Cases**

Representam ações do sistema.

-   Ex: `CreateTransactionUseCase`

### **Repositórios**

Interfaces no domínio.
Implementações no `Infrastructure`.

### **Gateways**

Adaptadores externos:

-   PIX
-   PDF
-   E-mail

### **Jobs**

Processos assíncronos:

-   Criar cobrança PIX
-   Gerar PDF
-   Enviar e-mail

### **Eventos**

Eventos de domínio e aplicação.

---

# 6. Modelagem do Banco de Dados

### **Tabelas principais**

-   users
-   wallets
-   transactions
-   categories
-   invoices
-   pix_charges
-   pdfs
-   webhook_logs
-   audit_logs

### **Relacionamentos**

-   User → Wallets → Transactions
-   Invoice → PixCharges

---

# 7. Fluxos de Negócio

### **Fluxo: Criar Transação**

1. Request → FormRequest → DTO
2. Controller chama o Use Case
3. Regras de negócio executadas
4. Repositório persiste
5. Atualização de saldo
6. Evento `TransactionCreated`

### **Fluxo: Criar Cobrança PIX**

1. Invoice criada
2. Use case dispara Job
3. Gateway faz requisição ao PSP
4. Persistência do charge
5. Webhook atualiza status

### **Fluxo: Relatórios + PDF**

1. Use Case consolida dados
2. Geração de HTML
3. Job converte para PDF
4. Armazena arquivo em storage

---

# 8. Integração PIX

### **Gateway**

-   `PixGatewayInterface`
-   Implementação custom

### **Processos PIX**

-   Criação de cobrança
-   Webhook para pagamentos
-   Conciliação diária via job
-   Idempotência

---

# 9. Estratégia de Geração de PDFs

-   Templates Blade
-   Conversão por Snappy
-   Execução via Jobs
-   Armazenamento em storage
-   Registro em tabela `pdfs`

---

# 10. Segurança e Autenticação

-   Autenticação com Sanctum
-   Rate Limiting
-   Validadores estruturados (Form Requests)
-   Assinatura de webhooks
-   Auditoria em ações sensíveis

---

# 11. Estratégia de Testes

### **Unitários**

-   Entidades
-   Value Objects
-   Use Cases
-   Gateways mockados

### **Feature Tests**

-   Endpoints da API

### **Integração**

-   Gateways reais (PIX, PDF)

---

# 12. Mapeamento Geral do Projeto

### O projeto precisará de:

#### **Camada de Domínio**

-   Entidades financeiras
-   ValueObjects (Money, CNPJ, CPF, etc)
-   Regras de negócio isoladas

#### **Camada de Aplicação**

-   Use Cases para:

    -   Criar transação
    -   Gerar relatório
    -   Criar invoice
    -   Criar cobrança PIX

#### **Camada de Infraestrutura**

-   Implementações de repositórios
-   Integração com PSP PIX
-   Geração de PDFs
-   Envio de e-mails
-   Webhooks
-   Jobs

#### **Camada API**

-   Controllers
-   FormRequests
-   API Resources
-   Versionamento futuro

---

# 13. Backlog Geral do Sistema

### **Épicos**

-   Setup e infraestrutura
-   Autenticação
-   Core financeiro
-   Emissão de cobranças PIX
-   Relatórios e PDFs

### **Backlog Prioritário**

1. Setup Laravel + Redis + Storage
2. Criar arquitetura de pastas
3. Criar migrations base
4. Implementar repositórios
5. Criar Use Case: Criar Transação
6. Criar Use Case + Job: Criar Cobrança PIX
7. Webhook de pagamento
8. Relatórios mensais
9. Geração de PDF
10. Conciliação PIX
11. Testes unitários e feature

---

## 14. Commits Padronizados (Conventional Commits)

### Feat

-   **feat: inicializa estrutura base do projeto Laravel**
-   **feat: adiciona arquitetura DDD e camadas (Domain, Application, Infrastructure)**
-   **feat: cria migrations iniciais (users, wallets, transactions)**
-   **feat: implementa entidades e value objects do domínio**
-   **feat: cria interfaces de repositórios no domínio**
-   **feat: implementa repositórios Eloquent na camada Infrastructure**
-   **feat: adiciona DTOs e use cases principais (transações, invoices, PIX)**
-   **feat: adiciona gateway PIX com comunicação via HTTP**
-   **feat: adiciona geração de relatórios e PDFs**
-   **feat: cria endpoint para criação de transações**
-   **feat: cria endpoint para emissão de cobranças PIX**
-   **feat: implementa webhook de retorno PIX**
-   **feat: implementa autenticação com Sanctum**

### Chore

-   **chore: adiciona e configura Docker + docker-compose (Laravel + Redis)**
-   **chore: configura ambiente .env padrão**
-   **chore: adiciona boilerplate das pastas Domain/App/Infrastructure**
-   **chore: instala bibliotecas essenciais (Guzzle, Snappy, Redis, Sanctum)**
-   **chore: adiciona configurações de Providers da arquitetura**
-   **chore: configura storage, logs e permissões básicas**
-   **chore: adiciona Larastan e ajusta configuração de análise estática**
-   **chore: configura Pest ou PHPUnit com estrutura inicial de testes**

### Fix (exemplo, para usar depois)

-   **fix: corrige erro de validação na criação de transação**
-   **fix: ajusta timezone no processamento de cobranças PIX**
-   **fix: corrige template de PDF quebrado**

### Docs

-   **docs: adiciona documentação completa do projeto (arquitetura, setup, backlog)**
-   **docs: adiciona mapeamento de endpoints**

### Refactor

-   **refactor: separa regras de negócio em value objects e entidades**
-   **refactor: melhora clareza dos use cases e tratamento de exceções**

(Fim do documento)
