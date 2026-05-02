# 🚀 JSONPlaceholder API — Testes Automatizados com Postman

<p align="center">
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
  <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" />
  <img src="https://img.shields.io/badge/REST_API-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completo-brightgreen?style=for-the-badge" />
</p>

> Collection completa do Postman com **35+ requisições automatizadas** cobrindo todos os 6 recursos da API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com). Cada requisição possui testes automatizados validando status HTTP, estrutura do JSON, tipos de dados, relacionamentos e tempo de resposta.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Recursos Cobertos](#-recursos-cobertos)
- [Estrutura da Collection](#-estrutura-da-collection)
- [Pré-requisitos](#-pré-requisitos)
- [Como Usar](#-como-usar)
- [Testes Automatizados](#-testes-automatizados)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Exemplos de Requisições](#-exemplos-de-requisições)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de praticar e demonstrar **automação de testes de API** utilizando o Postman. A API escolhida foi a [JSONPlaceholder](https://jsonplaceholder.typicode.com), uma REST API pública, gratuita e ideal para estudos, que simula um backend completo com dados fictícios.

A collection cobre todos os verbos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), rotas aninhadas, filtros via query parameters e cenários de erro, com testes automatizados escritos em JavaScript usando a biblioteca `pm.test`.

---

## 📦 Recursos Cobertos

| Recurso | Quantidade de Dados | Métodos Suportados |
|---|---|---|
| `/posts` | 100 posts | GET, POST, PUT, PATCH, DELETE |
| `/comments` | 500 comments | GET, POST |
| `/albums` | 100 albums | GET, POST, PUT, DELETE |
| `/photos` | 5.000 photos | GET, POST |
| `/todos` | 200 todos | GET, POST, PATCH, DELETE |
| `/users` | 10 users | GET, POST, PUT, PATCH, DELETE |

---

## 🗂️ Estrutura da Collection

```
📁 JSONPlaceholder - API Completa
│
├── 📝 Posts
│   ├── GET  - Listar todos os Posts
│   ├── GET  - Buscar Post por ID
│   ├── GET  - Filtrar Posts por userId
│   ├── POST - Criar novo Post
│   ├── PUT  - Atualizar Post completo
│   ├── PATCH - Atualizar Post parcialmente
│   └── DELETE - Excluir Post
│
├── 💬 Comments
│   ├── GET  - Listar todos os Comments
│   ├── GET  - Buscar Comment por ID
│   ├── GET  - Filtrar Comments por postId
│   ├── GET  - Comments de um Post (Rota Aninhada)
│   └── POST - Criar Comment
│
├── 🖼️ Albums
│   ├── GET  - Listar todos os Albums
│   ├── GET  - Buscar Album por ID
│   ├── GET  - Photos de um Album (Rota Aninhada)
│   ├── GET  - Albums de um User (Rota Aninhada)
│   ├── POST - Criar Album
│   ├── PUT  - Atualizar Album
│   └── DELETE - Excluir Album
│
├── 📷 Photos
│   ├── GET  - Listar todas as Photos
│   ├── GET  - Buscar Photo por ID
│   ├── GET  - Filtrar Photos por albumId
│   └── POST - Criar Photo
│
├── ✅ Todos
│   ├── GET  - Listar todos os Todos
│   ├── GET  - Buscar Todo por ID
│   ├── GET  - Filtrar Todos por userId
│   ├── GET  - Filtrar Todos completos
│   ├── GET  - Todos de um User (Rota Aninhada)
│   ├── POST - Criar Todo
│   ├── PATCH - Marcar Todo como completo
│   └── DELETE - Excluir Todo
│
├── 👤 Users
│   ├── GET  - Listar todos os Users
│   ├── GET  - Buscar User por ID
│   ├── GET  - Posts de um User (Rota Aninhada)
│   ├── POST - Criar User
│   ├── PUT  - Atualizar User completo
│   ├── PATCH - Atualizar email do User
│   └── DELETE - Excluir User
│
└── 🔴 Cenários de Erro
    ├── GET  - Post inexistente (404)
    └── GET  - User inexistente (404)
```

---

## ✅ Testes Automatizados

Cada requisição contém testes escritos com `pm.test` cobrindo:

- **Status HTTP** — valida o código de resposta esperado (200, 201, 404)
- **Estrutura do JSON** — confirma que os campos obrigatórios existem
- **Tipos de dados** — verifica se campos são string, number, boolean, etc.
- **Contagem de registros** — ex: 100 posts, 500 comments, 5000 photos
- **Relacionamentos** — ex: todos os comments de um post têm o `postId` correto
- **Formato de e-mail** — valida e-mails com regex
- **Formato de URL** — valida URLs de fotos com regex
- **Tempo de resposta** — garante resposta abaixo de 3000ms
- **Cenários 404** — verifica comportamento para recursos inexistentes

**Exemplo de teste:**
```javascript
pm.test('Cada post tem os campos obrigatórios', function () {
    const json = pm.response.json();
    json.forEach(post => {
        pm.expect(post).to.have.property('id');
        pm.expect(post).to.have.property('userId');
        pm.expect(post).to.have.property('title');
        pm.expect(post).to.have.property('body');
    });
});
```

---

## 🔧 Pré-requisitos

- [Postman](https://www.postman.com/downloads/) instalado (versão desktop ou web)
- Conexão com a internet

Não é necessário instalar nenhuma dependência adicional.

---

## ▶️ Como Usar

### 1. Clone ou baixe o repositório

```bash
git clone https://github.com/SEU_USUARIO/jsonplaceholder-api-tests.git
```

Ou baixe o ZIP diretamente pelo GitHub.

### 2. Importe a Collection no Postman

1. Abra o Postman
2. Clique em **Import** (canto superior esquerdo)
3. Selecione o arquivo `JSONPlaceholder_Collection.postman_collection.json`

### 3. Importe o Ambiente

1. Ainda em **Import**, selecione o arquivo `JSONPlaceholder_Environment.postman_environment.json`
2. No canto superior direito do Postman, selecione o ambiente **"JSONPlaceholder - Ambiente"**

### 4. Execute a Collection completa

1. Clique nos `...` ao lado da collection
2. Selecione **Run collection**
3. Clique em **Run JSONPlaceholder - API Completa**
4. Acompanhe os resultados dos testes em tempo real ✅

---

## 🌐 Variáveis de Ambiente

As variáveis abaixo estão configuradas no arquivo de ambiente e podem ser alteradas conforme necessário:

| Variável | Valor padrão | Descrição |
|---|---|---|
| `base_url` | `https://jsonplaceholder.typicode.com` | URL base da API |
| `post_id` | `1` | ID usado nas requisições de posts |
| `user_id` | `1` | ID usado nas requisições de users |
| `album_id` | `1` | ID usado nas requisições de albums |
| `photo_id` | `1` | ID usado nas requisições de photos |
| `todo_id` | `1` | ID usado nas requisições de todos |
| `comment_id` | `1` | ID usado nas requisições de comments |
| `created_post_id` | *(vazio)* | Preenchido automaticamente após criar um post |

---

## 🔗 Exemplos de Requisições

### Buscar todos os posts de um usuário (rota aninhada)
```
GET https://jsonplaceholder.typicode.com/users/1/posts
```

### Filtrar todos completos
```
GET https://jsonplaceholder.typicode.com/todos?completed=true
```

### Criar um novo post
```http
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "Meu novo post",
  "body": "Conteúdo do post",
  "userId": 1
}
```

### Atualizar apenas o título de um post
```http
PATCH https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json

{
  "title": "Título atualizado"
}
```

---

## 📁 Estrutura de Arquivos

```
📂 jsonplaceholder-api-tests/
├── 📄 README.md
├── 📄 JSONPlaceholder_Collection.postman_collection.json
└── 📄 JSONPlaceholder_Environment.postman_environment.json
```

---

## 📚 Referências

- [JSONPlaceholder — Documentação oficial](https://jsonplaceholder.typicode.com/guide)
- [Postman — Escrevendo testes](https://learning.postman.com/docs/writing-scripts/test-scripts/)
- [Chai Assertion Library](https://www.chaijs.com/api/bdd/) — biblioteca usada nos testes do Postman

---

<p align="center">Feito com 💙 para fins de estudo e portfólio</p>
