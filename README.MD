<img src="docs/imagens/banner.webp" alt="CasteloWebDocker" width="100%">

![Docker Compose](https://img.shields.io/badge/Docker_Compose-211A3D?style=flat-square&logo=docker&logoColor=2496ED)
![WordPress](https://img.shields.io/badge/WordPress-211A3D?style=flat-square&logo=wordpress&logoColor=3858E9)
![MySQL](https://img.shields.io/badge/MySQL-211A3D?style=flat-square&logo=mysql&logoColor=4479A1)

# CasteloWebDocker

Este projeto consiste na orquestração de uma stack Web completa utilizando **Docker Compose** como laboratório de estudo (não está pronta para produção: não inclui HTTPS nem backup, por exemplo).

## 🚀 O que este laboratório faz:
*   Sobe uma stack **WordPress** integrada a um banco de dados **MySQL/SQL**.
*   Configura **redes isoladas** para garantir a comunicação segura entre os containers.
*   Implementa **volumes persistentes** para garantir que os dados do site e do banco não sejam perdidos.

## 🛠️ Como usar:
1.  Clone o repositório.
2.  Copie o arquivo de exemplo: `cp .env.example .env`.
3.  Edite o `.env` e troque as senhas (`MYSQL_PASSWORD` e `WORDPRESS_DB_PASSWORD` precisam ser iguais).
4.  Execute `docker compose up -d`.
5.  Acesse `localhost:8080` no seu navegador.