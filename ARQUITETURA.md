# Arquitetura do Sistema 🏗️

O **LevelRH** é uma aplicação web focada em engajamento de colaboradores, metas e desenvolvimento de carreira.  
A solução foi construída como uma **Single Page Application (SPA)** em React, integrada ao ecossistema **Firebase** (Auth, Firestore e Cloud Functions), com uma camada de gamificação baseada em XP.

---

## Visão Geral (Contexto)

O sistema é composto por três grandes blocos principais:

1. **Frontend React (Cliente)**  
   Onde o usuário (colaborador ou gestor) acessa o sistema, visualiza metas, envia kudos, responde o DISC e acompanha o Mapa de Carreira.

2. **Serviços Firebase (Backend como serviço)**  
   - **Firebase Auth**: autenticação e controle de sessão.  
   - **Firestore**: armazenamento de dados (users, goals, kudos, PDI, XP, etc.).  
   - **Cloud Functions**: regras de negócio mais sensíveis (ex.: ajuste de XP, validações especiais).

3. **CI/CD com GitHub Actions**  
   Pipeline responsável por rodar os testes (frontend + Cloud Functions) e garantir que o build do projeto está saudável a cada commit na branch principal.

---

## Diagrama de Arquitetura (C4)

<img width="606" height="334" alt="Screenshot_9" src="https://github.com/user-attachments/assets/036a3b13-e630-45d3-b697-855f5a6e8269" />


**Figura 2 – Arquitetura do sistema LevelRH.**  
O usuário acessa o **Frontend React**, que se comunica diretamente com o **Firebase Auth** (autenticação), **Firestore** (banco de dados) e **Cloud Functions** (regras de negócio mais sensíveis). O código é versionado no **GitHub**, onde o **GitHub Actions** executa testes automatizados e o build do frontend.

---

## Padrões de Projeto e Organização

### Frontend (React + Services)

O frontend foi estruturado para separar interface e acesso a dados:

- **Páginas e componentes React**  
  Responsáveis pelas telas principais: Metas, PDI, Kudos, Mapa de Carreira (Career), Ranking, DISC etc.

- **Camada de serviços (`src/services/*.js`)**  
  Contém funções que centralizam o acesso ao Firebase, por exemplo:
  - `userService`: perfil do usuário, pontos, bônus diário etc.
  - `goalsService`: CRUD de metas e sincronização em tempo real.
  - `kudosService`: envio e leitura de kudos.
  - `pdiService`: planos de desenvolvimento e itens de PDI.
  - `xpService`: registro e consulta de eventos de XP.

Essa abordagem facilita **manutenção**, **reuso** e **testes**, pois a lógica de acesso a dados não fica espalhada pelos componentes de interface.

---

### Backend como Serviço (Firebase)

#### Firebase Auth

- Autenticação por **e-mail e senha**.  
- Controle de sessão do usuário logado.  
- Integração com o frontend para proteger rotas e carregar o perfil correto no Firestore.

#### Firestore (Banco de Dados)

Principais coleções utilizadas:

- `users`: dados do colaborador/gestor, pontuação acumulada, perfil DISC, contadores do PDI etc.  
- `goals`: metas cadastradas para cada colaborador.  
- `kudos`: reconhecimentos enviados entre colegas.  
- `pdiPlans` e `pdiItems`: planos de desenvolvimento individual e seus itens de ação.  
- `xpLog`: histórico de eventos de XP (metas concluídas, kudos, feedbacks, missões, PDI, DISC).

O uso de **onSnapshot** em vários serviços permite **atualização em tempo real** das telas (ex.: ranking, metas, Mapa de Carreira).

#### Cloud Functions (Backend)

As Cloud Functions são usadas para:

- Implementar **regras de negócio sensíveis** (ex.: ajustes de XP em lote, lógica centralizada de concessão de pontos).  
- Oferecer um backend Node.js gerenciado pelo Firebase, sem a necessidade de manter um servidor próprio.  
- Possibilitar testes unitários específicos no backend (ex.: `xp.test.js`).

---

### Gamificação e XP

A gamificação do LevelRH é organizada em camadas:

- **Tabela central de valores (`XP_VALUES`)**  
  Define quantos pontos cada ação vale (meta concluída, kudos, feedback, PDI, DISC, missões diárias/semanais etc.).

- **Serviço de XP (`xpService.js`)**  
  - Função `awardXpToUser`: calcula o XP final, aplica multiplicadores (ex.: streaks, metas de temporada) e registra o evento:
    - Atualiza os pontos do usuário em `users.points`.
    - Registra o detalhe do evento em `xpLog`.
  - Funções específicas como:
    - `grantGoalCompletionXp`
    - `grantKudosReceivedXp`
    - `grantPdiCompletedXp`
    - `grantDiscFirstResultXp`, entre outras.

- **Mapa de Carreira (Página `Career`)**  
  - Converte `points` em **níveis** (career levels).  
  - Exibe **streaks**, **missões do dia**, **conquistas (badges)** e **toast de XP** quando o usuário ganha pontos.

Assim, a gamificação não é apenas visual: ela está conectada diretamente às ações reais do colaborador, gerando um histórico de evolução no sistema.

---

### Qualidade, Testes e CI/CD

- **Testes de Cloud Functions**  
  Arquivo `functions/__tests__/xp.test.js` valida a lógica da função de XP (ex.: `grantXp`), utilizando mocks de `firebase-admin` e `firebase-functions`.

- **GitHub Actions (CI/CD)**  
  Workflow configurado para:
  - Rodar testes do **frontend** (`npm test` + `npm run build`).  
  - Rodar testes do **backend** (Cloud Functions).  
  - Garantir que o projeto esteja estável antes de novos deploys.

Essa pipeline ajuda a manter a **confiabilidade** do código e serve como evidência de boas práticas de engenharia de software no TCC.

---
