# Bem-vindo ao LevelRH 🏆

O **LevelRH** é uma plataforma web gamificada para **engajamento de colaboradores**.  
Ela combina metas, PDI, kudos, DISC e ranking em um **Mapa de Carreira** que transforma a rotina em
uma experiência de evolução contínua.

---

## 🎮 Funcionalidades Principais

- **Autenticação segura** com Firebase Auth (login por e-mail/senha).
- **Metas**: acompanhamento de metas atribuídas, status (“em andamento”, “concluída”) e XP por conclusão.
- **Gamificação de XP**: ações como metas concluídas, kudos, feedbacks, missões diárias e PDI geram pontos.
- **Mapa de Carreira (Career)**: mostra nível, progresso até o próximo nível, streaks, missões do dia e conquistas.
- **Kudos**: envio de reconhecimentos entre colegas com mensagem, valor e impacto no XP.
- **PDI integrado**: plano de desenvolvimento com itens de ação e cálculo automático de progresso.
- **DISC**: questionário comportamental e exibição do perfil dentro do Mapa de Carreira.
- **Ranking e relatórios**: visão de colaboradores com mais pontos e apoio à gestão da equipe.

---

## 🛠️ Stack Tecnológica

- **Frontend:** React.js (SPA) + CSS modular.
- **Backend:** Firebase **Cloud Functions** (Node.js) para regras sensíveis e ajustes de XP.
- **Banco de Dados:** Firebase **Firestore** (coleções: `users`, `goals`, `kudos`, `pdiPlans`, `pdiItems`, `xpLog`, etc.).
- **Autenticação:** Firebase **Auth** (e-mail/senha).
- **Hospedagem:** Firebase Hosting (aplicação web).
- **CI/CD:** GitHub Actions rodando testes e build a cada push na branch principal.

---

## 🎥 Vídeo de demonstração

> 🔗 **[Clique aqui para ver a demonstração](https://www.youtube.com/watch?v=H-6urKKgx8c)**  


---

## 🧭 Navegação

- **[Guia de Instalação](https://github.com/gustavoKutzke/tcc/wiki/Guia-de-Instala%C3%A7%C3%A3o-e-Execu%C3%A7%C3%A3o)** – Como rodar o frontend localmente.
- **[Arquitetura da Aplicação](https://github.com/gustavoKutzke/tcc/wiki/ARQUITETURA)** – Diagrama e descrição das camadas (Frontend, Services, Firebase, Cloud Functions).  
- **[Testes](https://github.com/gustavoKutzke/tcc/wiki/TESTES)** – Como executar e interpretar os testes automatizados (frontend e Cloud Functions).
- **[Regras de Negócio e Gamificação](docs/regras-gamificacao.md)** – Detalhes sobre XP, níveis, missões e conquistas.
- **[Repositório do Backend (Cloud Functions)](functions/README.md)** – Documentação específica das funções de backend.

