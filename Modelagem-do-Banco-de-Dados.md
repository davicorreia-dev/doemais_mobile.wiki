# 🗄️ Modelagem do Banco de Dados

Esta página descreve a estrutura do banco de dados do sistema **Doe+ Mobile**, incluindo entidades, relacionamentos e responsabilidades de cada tabela.

O banco utiliza **PostgreSQL** como SGBD e **Prisma ORM** como camada de mapeamento objeto-relacional.

---

## 📌 Visão Geral

O modelo de dados foi projetado para representar o fluxo completo de doação de sangue, contemplando:

- Cadastro de doadores  
- Agendamento de doações  
- Avaliação de elegibilidade  
- Histórico clínico  
- Registro de doações  
- Controle de estoque de sangue  
- Gerenciamento de autenticação (refresh tokens)

---

## 👤 Doador

Representa o usuário do sistema que realiza doações.

**Principais campos:**
- `id` (PK)
- `nome`
- `email` (único)
- `cpf` (único)
- `senha`
- `data_nascimento`
- `peso_kg`
- `genero`
- `tipo_sanguineo`
- `telefone`
- `criado_em`

**Relacionamentos:**
- 1:N com **Agendamento**
- 1:N com **Formulario_Elegibilidade**
- 1:N com **Historico_Clinico**
- 1:N com **RefreshToken**

---

## 🏥 Hemocentro

Representa os locais onde as doações são realizadas.

**Principais campos:**
- `id` (PK)
- `nome`
- `endereco`
- `telefone`
- `avaliacao`
- `criado_em`

**Relacionamentos:**
- 1:N com **Agendamento**

---

## 📅 Agendamento

Representa o agendamento de uma doação por um doador em um hemocentro.

**Principais campos:**
- `id` (PK)
- `doador_id` (FK)
- `hemocentro_id` (FK)
- `data_hora`
- `status`
- `criado_em`

**Relacionamentos:**
- N:1 com **Doador**
- N:1 com **Hemocentro**
- 1:1 opcional com **Doacao**

---

## 📝 Formulario_Elegibilidade

Armazena as respostas do formulário de triagem de saúde do doador.

**Principais campos:**
- `id` (PK)
- `doador_id` (FK)
- `data_preenchimento`
- Indicadores de saúde (ex: `teve_resfriado`, `esta_gravida`, `fez_tatuagem`, `teve_hepatite`)
- Datas associadas às condições (ex: `data_tatuagem`, `data_parto`)
- `status_aprovacao`

**Relacionamentos:**
- N:1 com **Doador**

---

## 🩺 Historico_Clinico

Armazena o histórico médico do doador.

**Principais campos:**
- `id` (PK)
- `doador_id` (FK)
- `data_avaliacao`
- Indicadores clínicos (ex: hepatite, HIV, HTLV, Chagas)
- `detalhes_adicionais`
- `apto_doacao`

**Relacionamentos:**
- N:1 com **Doador**

---

## 🩸 Doacao

Representa a realização efetiva de uma doação a partir de um agendamento.

**Principais campos:**
- `id` (PK)
- `agendamento_id` (FK, único)
- `data_realizacao`
- `quantidade_ml`
- `criado_em`

**Relacionamentos:**
- 1:1 com **Agendamento**
- 1:1 opcional com **Estoque_Sangue**

---

## 🧪 Estoque_Sangue

Controla as bolsas de sangue disponíveis após a doação.

**Principais campos:**
- `id` (PK)
- `doacao_id` (FK, único)
- `tipo_sanguineo`
- `data_validade`
- `status`
- `criado_em`

**Relacionamentos:**
- 1:1 com **Doacao**

---

## 🔐 RefreshToken

Gerencia tokens de autenticação para renovação de sessão.

**Principais campos:**
- `id` (PK)
- `token` (único)
- `expiresAt`
- `doadorId` (FK)
- `createdAt`

**Relacionamentos:**
- N:1 com **Doador**

---

## 🔗 Diagrama Lógico (Resumo)

- **Doador** → possui muitos → **Agendamento**
- **Hemocentro** → possui muitos → **Agendamento**
- **Agendamento** → gera uma → **Doacao**
- **Doacao** → gera um → **Estoque_Sangue**
- **Doador** → possui muitos → **Formulario_Elegibilidade**
- **Doador** → possui muitos → **Historico_Clinico**
- **Doador** → possui muitos → **RefreshToken**

---

## 🎯 Objetivos da Modelagem

- Garantir integridade referencial
- Facilitar auditoria e rastreabilidade
- Suportar regras de elegibilidade
- Permitir controle de estoque
- Separar dados clínicos, operacionais e de autenticação

---

Esta modelagem permite evolução futura do sistema com baixo acoplamento entre módulos e mantém o domínio da aplicação bem definido.