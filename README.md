# README

# 📝 Blog App (Rails)

Aplicação web de blog com autenticação obrigatória, onde apenas usuários cadastrados podem acessar e gerenciar posts.

## 📌 Sobre o projeto

Sistema de blog com acesso restrito. A página inicial é a tela de login, e apenas usuários autenticados conseguem acessar a aplicação.

Usuários podem se cadastrar, fazer login e gerenciar seus próprios posts.

## 🚀 Funcionalidades

- Cadastro de usuários
- Login e logout
- Criação de posts
- Edição de posts
- Exclusão de posts
- Acesso restrito (login obrigatório)

## 🔐 Regras de acesso

- Usuários **não autenticados**:
  - não conseguem acessar os posts
  - são redirecionados para a tela de login

- Usuários **autenticados**:
  - acessam o sistema completo
  - podem criar, editar e excluir posts

## ⚙️ Como funciona

1. Usuário acessa a aplicação
2. É redirecionado para a tela de login
3. Pode se cadastrar caso não tenha conta
4. Após login, acessa o sistema
5. Pode gerenciar seus posts

## 🛠️ Tecnologias utilizadas

- Ruby on Rails
- SQLite
- HTML, CSS
- Autenticação com `has_secure_password`

## ▶️ Como rodar o projeto

```bash
git clone https://github.com/seu-usuario/blog-app-rails.git
cd blog-app-rails
bundle install
rails db:create
rails db:migrate
rails server
