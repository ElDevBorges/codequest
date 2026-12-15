# CodeQuest — estudo de caso

Plataforma de **jornada guiada para carreiras em tecnologia**: em vez de deixar quem está começando (ou migrando de área) sozinho diante de uma lista infinita de cursos, a CodeQuest guia a pessoa do diagnóstico até a prática.

> O código-fonte deste projeto é privado. Este repositório público é o estudo de caso: problema, solução, funcionalidades e aprendizados.

## O problema

Quem tenta entrar em tecnologia sem ninguém guiando costuma travar antes de começar: não sabe por onde começar, estuda na ordem errada, desanima e desiste. Isso gera perda para a pessoa, para as empresas que não encontram profissionais e para as instituições que formam sem conseguir reter o aluno.

## A solução

Uma jornada guiada em quatro etapas:

1. **Diagnóstico** — entender o ponto de partida e o objetivo de carreira.
2. **Trilha** — caminho de estudos organizado, com Árvore de Carreiras mostrando para onde cada passo leva.
3. **Mentoria** — apoio humano ao longo do caminho, inclusive dentro dos exercícios ("pedir ajuda à mentoria").
4. **Prática** — desafios guiados passo a passo, com correção e feedback imediato a cada etapa.

A experiência é apoiada em **gamificação** (progresso por etapas, exercícios que desbloqueiam em sequência) e **sistema social** (aprender junto, não sozinho).

## Funcionalidades em destaque

- **Desafios de lógica guiados**: o exercício é quebrado em passos pequenos (ler os registros → definir o contador → percorrer a lista → verificar os limites → enviar a solução), cada um com resumo, exemplo e o que fazer.
- **Editor de pseudocódigo em português** integrado à plataforma, para quem está começando focar na lógica antes da sintaxe de uma linguagem.
- **Correção com feedback explicativo**: a resposta não é só "certo/errado" — a plataforma explica o que faltou (ex.: "o pseudocódigo não inicia a contagem em momento específico... falta definir o momento inicial").
- **Progresso visível**: etapas concluídas, disponíveis e bloqueadas, para a pessoa sempre saber onde está e qual é o próximo passo.

## A plataforma

![Desafio de lógica guiado passo a passo, com editor de pseudocódigo](assets/desafio-logica.png)

*Desafio quebrado em passos, com resumo, exemplo e editor de pseudocódigo em português.*

![Correção com feedback explicativo](assets/feedback-correcao.png)

*Correção que explica o que faltou, não só marca errado.*

## Stack

- **Back-end:** Java, Spring Boot
- **Front-end:** TypeScript, Vue.js, React Flow
- **Banco de dados:** PostgreSQL, Flyway (migrações versionadas)
- **Infra:** Docker

  ## Aprendizados

- Quebrar um problema em passos pequenos e guiados reduz o travamento de quem está começando — a pessoa avança um passo de cada vez, sem precisar enxergar a solução inteira de uma vez.
- Feedback que explica o erro ensina mais do que só marcar errado.
- Apresentar o produto (pitch final) exigiu traduzir a plataforma em uma história simples: quem perde sem orientação, e como a jornada guiada resolve.

## Equipe

- [@FilipeRosar](https://github.com/FilipeRosar) — tech leader
- [@ElDevBorges](https://github.com/ElDevBorges) — backend
- [@Potito232](https://github.com/Potito232) — frontend
- [@Thalys98](https://github.com/Thalys98) — frontend
- [@Pietro530](https://github.com/Pietro530) — PO (Product Owner)

## Autor

**Luiz Felipe Borges** — desenvolvedor back-end Java/Spring Boot, formado em Análise e Desenvolvimento de Sistemas e técnico em Desenvolvimento de Sistemas (Firjan SENAI).

[LinkedIn](https://www.linkedin.com/in/luizfelipeborgesb) · [GitHub](https://github.com/ElDevBorges)
