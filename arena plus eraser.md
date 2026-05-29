# Arena+ — Diagrama de Arquitetura (Eraser.io)

Cole o conteúdo abaixo em https://app.eraser.io → New Diagram → Cloud Architecture

```
// Arena+ — Arquitetura do Sistema
// Cole isso no Eraser (eraser.io) como "Cloud Architecture Diagram"

title Arena+ - Arquitetura do Sistema

// ──────────────────────────────────────────────
// CLIENTE
// ──────────────────────────────────────────────
Browser [icon: monitor, color: blue] {
  index.html [icon: file]
  index.js [icon: javascript]
  admin_app.js [icon: javascript]
  comunidade_app.js [icon: javascript]
  feed_db.js [icon: javascript]
  style.css [icon: file]
}

// ──────────────────────────────────────────────
// SERVIDOR (Node.js / Express  OU  PHP/MAMP)
// ──────────────────────────────────────────────
Server [icon: server, color: orange] {

  // Node.js layer
  Express [icon: node-js] {
    server.js [icon: javascript, label: "server.js\n(Express + session + multer)"]
    db.js [icon: database, label: "db.js\n(mysql2 pool)"]
  }

  // PHP layer (legacy / alternativo)
  PHP [icon: php] {
    auth.php [icon: lock, label: "auth.php\n(Guard sessão)"]
    conexao.php [icon: database, label: "conexao.php\n(PDO MySQL)"]
    get_user_data.php [icon: user]
    env_loader.php [icon: settings]
    login.php [icon: login]
    logout.php [icon: logout]
    salvar_perfil.php [icon: edit]
    setup_perfil.php [icon: user-plus]
    perfil.php [icon: user]
    chat.php [icon: message-circle]
    config.php [icon: settings]
    openai_client.php [icon: zap, label: "openai_client.php\n(OpenAI SDK)"]
  }

  // APIs REST (PHP)
  APIs [icon: api, color: green] {
    api_posts.php [icon: file-text, label: "api_posts.php\n(feed, criar, curtir, comentar)"]
    api_seguir.php [icon: users, label: "api_seguir.php\n(toggle, contagens, sugestões)"]
    api_usuario.php [icon: user, label: "api_usuario.php\n(perfil do usuário logado)"]
    api_comunidades.php [icon: users, label: "api_comunidades.php\n(entrar, desafios)"]
    api_arena_coach.php [icon: zap, label: "api_arena_coach.php\n(RAG + OpenAI coach)"]
  }

  // Páginas de Comunidade
  Comunidades [icon: users, color: purple] {
    comunidades.php [icon: list]
    comunidade.php [icon: home]
    comunidade_admin.php [icon: shield]
    comunidade_membros.php [icon: users]
    comunidades_descobrir.php [icon: search]
  }

  // Arena+
  ArenaPlus [icon: star, color: yellow] {
    arena+.php [icon: star]
  }
}

// ──────────────────────────────────────────────
// BANCO DE DADOS
// ──────────────────────────────────────────────
MySQL [icon: database, color: teal] {
  usuarios [icon: table]
  configuracoes_usuario [icon: table]
  posts [icon: table]
  curtidas [icon: table]
  comentarios [icon: table]
  seguidores [icon: table]
  comunidades [icon: table]
  membros_comunidade [icon: table]
  desafios [icon: table]
  usuarios_desafios [icon: table]
  arena_coach_base [icon: table]
}

// ──────────────────────────────────────────────
// SERVIÇOS EXTERNOS
// ──────────────────────────────────────────────
OpenAI [icon: zap, color: green, label: "OpenAI API\n(Arena Coach)"]
Upload [icon: folder, color: gray, label: "upload/\n(fotos e mídias)"]

// ──────────────────────────────────────────────
// CONEXÕES
// ──────────────────────────────────────────────
Browser.index.js --> Server.APIs.api_posts.php : "fetch /api_posts.php"
Browser.index.js --> Server.APIs.api_seguir.php : "fetch /api_seguir.php"
Browser.index.js --> Server.APIs.api_usuario.php : "fetch /api/usuario"
Browser.index.js --> Server.APIs.api_comunidades.php : "fetch /api_comunidades.php"
Browser.comunidade_app.js --> Server.Comunidades.comunidade.php
Browser.admin_app.js --> Server.Comunidades.comunidade_admin.php
Browser.feed_db.js --> Server.APIs.api_posts.php

Server.Express.server.js --> Server.Express.db.js : "mysql2 pool"
Server.Express.db.js --> MySQL : "TCP 8889"
Server.PHP.conexao.php --> MySQL : "PDO TCP 8889"

Server.APIs.api_arena_coach.php --> Server.PHP.openai_client.php
Server.PHP.openai_client.php --> OpenAI : "HTTPS"

Server.APIs.api_posts.php --> Upload : "move_uploaded_file"
Server.PHP.salvar_perfil.php --> Upload : "foto_perfil"

Server.PHP.auth.php --> MySQL : "SELECT usuarios"
Server.PHP.login.php --> MySQL : "SELECT / INSERT usuarios"
```

-----

## Legenda das Tabelas (Banco de Dados)

|Tabela                 |Descrição                                |
|-----------------------|-----------------------------------------|
|`usuarios`             |Cadastro, autenticação e perfil esportivo|
|`configuracoes_usuario`|Privacidade e notificações por usuário   |
|`posts`                |Publicações do feed (texto + mídia)      |
|`curtidas`             |Relacionamento post ↔ usuário (like)     |
|`comentarios`          |Comentários em posts                     |
|`seguidores`           |Grafo de seguir/seguido                  |
|`comunidades`          |Grupos esportivos                        |
|`membros_comunidade`   |Relacionamento usuário ↔ comunidade      |
|`desafios`             |Desafios vinculados a comunidades        |
|`usuarios_desafios`    |Progresso do usuário em desafios         |
|`arena_coach_base`     |Base de conhecimento RAG do coach        |

-----

## Fluxo de Autenticação

```
Browser → POST /login (email + senha)
  → login.php → PDO → SELECT usuarios
  → password_verify() → session_start()
  → $_SESSION[usuario_id] → redirect /feed

Toda página protegida → require auth.php
  → session_start() → check $_SESSION[usuario_id]
  → sem sessão: redirect /login
```