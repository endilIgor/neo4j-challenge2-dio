<div align="center">
  <img src="https://i0.wp.com/codigosimples.net/wp-content/uploads/2019/11/neo4j-aura-logo-white-1.png?fit=468%2C468&ssl=1" alt="Neo4j Logo" height="160">
  &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://hermes.digitalinnovation.one/assets/diome/logo.svg" alt="DIO Logo" height="80">
</div>

---

# Criando um Algoritmo de Recomendacao de Musicas Com Base Em Grafos

Repositorio do projeto pratico de banco de dados orientado a grafos, desenvolvido durante a formacao na **DIO (Digital Innovation One)**.

Neste desafio, utilizei o **Neo4j Aura DB** (instancia cloud) para modelar conexoes entre usuarios, musicas, artistas e generos musicais. O foco foi aplicar os conceitos de **nos**, **relacionamentos** e **propriedades** para construir a base de um sistema de recomendacao.

---

## Objetivo do Projeto

O grafo foi estruturado para representar um ecossistema de streaming de musica, permitindo consultas para:
* Identificar **artistas** e suas respectivas musicas.
* Mapear os **gostos musicais** dos usuarios (curtidas e historico de reproducao).
* Classificar musicas por **genero**.
* Analisar as **conexoes sociais** entre usuarios (quem segue quem).
* Recomendar musicas com base em **usuarios semelhantes** e **generos preferidos**.

## Tecnologias Utilizadas

* **Banco de Dados:** Neo4j Aura (Cloud DB)
* **Linguagem de Consulta:** Cypher (CQL)
* **Ferramentas:** Neo4j Workspace / Browser

---

## Modelo de Dados (Grafo)

<div align="center">
  <img src="https://github.com/endilIgor/neo4j-challenge2-dio/blob/master/img/graph.png?raw=true" alt="Modelo do Grafo" width="700">
</div>

### Nos (Labels)

* **`User`**: Usuarios da plataforma (ex: *Alice*, *Bob*).
* **`Music`**: Musicas (ex: *Bohemian Rhapsody*, *HUMBLE.*).
* **`Artist`**: Artistas (ex: *Queen*, *Kendrick Lamar*).
* **`Genre`**: Generos musicais (ex: *Rock*, *Hip-Hop*, *MPB*).

### Relacionamentos

* `[:PERFORMED_BY]`: Conecta uma **Music** ao **Artist** que a interpreta.
* `[:BELONGS_TO_GENRE]`: Classifica uma **Music** em um **Genre**.
* `[:PLAYS_GENRE]`: Indica o **Genre** que um **Artist** toca.
* `[:LIKES]`: Representa a curtida de um **User** em uma **Music**.
* `[:LISTENED_TO {play_count}]`: Registra a reproducao de um **User**, armazenando a contagem de plays.
* `[:FOLLOWS]`: Conecta um **User** a outro **User** ou a um **Artist**.

---

## Como Replicar este Projeto

1. Acesse o [Neo4j Aura](https://neo4j.com/cloud/aura/) e crie uma conta gratuita.
2. Abra o **Neo4j Workspace (Query)**.
3. Execute os comandos do arquivo `script.cypher` para criar os nos, constraints e relacionamentos.
4. Execute os comandos do arquivo `queries.cypher` para testar as consultas de recomendacao.
