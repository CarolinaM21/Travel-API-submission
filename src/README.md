# Travel API — Sistema de Destinos de Viagem

Este projeto implementa uma API REST desenvolvida com Java e Spring Boot para gerenciar destinos de viagem em uma agência fictícia.  
A proposta consiste em disponibilizar operações básicas como cadastro, listagem, pesquisa, avaliação e exclusão de destinos, mantendo a estrutura da aplicação organizada em camadas.

---

## 🚀 Objetivo da Aplicação

O sistema foi criado para permitir que parceiros ou aplicações externas consultem informações sobre destinos e realizem ações relacionadas a avaliações e reservas fictícias.  
A API funciona inteiramente em memória, sem banco de dados, conforme solicitado na atividade acadêmica.

---

## 📦 Tecnologias Utilizadas

- **Java 17+**
- **Spring Boot**
- **Maven**
- **Spring Web**

A escolha das tecnologias segue o padrão recomendado para desenvolvimento de APIs simples e bem estruturadas.

---

## ▶️ Como Executar o Projeto

Antes de rodar, certifique-se de ter o Java configurado corretamente.

### 1. Build do projeto
Dentro da pasta raiz do projeto:

```bash
mvn clean install

##Executar a aplicação

http://localhost:8080


##Edpoints

POST /destinos

GET /destinos

GET /destinos?nome=Paris
GET /destinos?localizacao=Brasil

GET /destinos/{id}

PATCH /destinos/{id}/avaliar

DELETE /destinos/{id}

