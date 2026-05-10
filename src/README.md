# 💬 Fórum Hub - API REST

## 🎯 Objetivo do Projeto
Este projeto é uma API REST desenvolvida durante o curso da Alura. Ele simula o funcionamento de um fórum de dúvidas (inspirado no próprio fórum da Alura), onde os usuários podem criar tópicos, responder e interagir.

O foco principal desta etapa do projeto é a **Segurança da API (Stateless)**, garantindo que apenas usuários autenticados possam interagir com o fórum.

## 🔒 Como a Segurança Funciona Aqui?
Em um fórum real, não podemos permitir que visitantes anônimos criem tópicos ou apaguem mensagens de outras pessoas. Para resolver isso, implementamos:
* **Spring Security:** Protege as rotas da API.
* **Autenticação Stateless com JWT:** O usuário faz login (autentica) e recebe um Token JWT. Para cada nova ação no fórum (como postar uma dúvida), o usuário deve enviar esse token no Header da requisição. A API valida a assinatura do token antes de liberar o acesso.

## 🛠️ Tecnologias Utilizadas
* **Java 17+**
* **Spring Boot 3** (Web, Data JPA, Security)
* **JWT (JSON Web Token)** para controle de acesso
* **MySQL** (Rodando via Docker)
* **Flyway** (Migrations para criação automatizada das tabelas)
* **Maven** (Gerenciador de dependências)

## 🚀 Como rodar o projeto localmente

1. **Suba o banco de dados via Docker:**
   Execute o comando abaixo no seu terminal para iniciar um container MySQL configurado para o projeto:
   ```bash
   docker run --name mysql-forum -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -d mysql:8.0