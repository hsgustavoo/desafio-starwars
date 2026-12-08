# Star Wars Explorer — Integração com API REST (SWAPI)

> **Explorer interativo ao vivo (GitHub Pages):** [https://hsgustavoo.github.io/desafio-starwars/](https://hsgustavoo.github.io/desafio-starwars/)

## Contexto do Projeto
Projeto estruturado para demonstrar integração limpa com API externa (SWAPI), separação entre camada de serviço (`services/swapi.py`) e interface de exploração, com foco em experiência de busca simples e tratamento de indisponibilidade.

## Meu Papel (Arquitetura & Concepção)
- **Desenho da solução:** defini a arquitetura desacoplada (serviço de consulta + interface de filtro por Personagens, Planetas e Naves) e os requisitos de resiliência (timeout e tratamento de erros).
- **Construção assistida por IA:** projetei e validei a implementação em Python/Flask e a versão estática interativa para GitHub Pages com apoio de IA.
