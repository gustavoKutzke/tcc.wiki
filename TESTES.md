# Estratégia de Testes e Qualidade ✅

Para garantir a robustez do sistema **LevelRH**, foi adotada uma estratégia de testes automatizados focada principalmente:

- nas regras de negócio da **gamificação de XP** (backend com Cloud Functions);  
- na integridade básica do **frontend React** (build e testes com Jest);  
- no uso de **CI/CD** para rodar tudo a cada alteração na branch principal.

---

## Ferramentas Utilizadas 🧪

- **Framework de testes:** Jest  
- **Frontend:**  
  - Jest + Testing Library (testes de componentes React)  
- **Backend (Cloud Functions):**  
  - Jest com **mocks** de `firebase-functions` e `firebase-admin`  
- **Integração Contínua:** GitHub Actions  
  - Executa `npm test` e `npm run build` no frontend  
  - Executa `npm test` dentro de `functions/` para o backend

---

## Cobertura de Testes 🔍

### 1. Regras de XP no Backend (`functions/__tests__/xp.test.js`)

Testes automatizados da Cloud Function responsável por conceder pontos de XP.

**Principais cenários cobertos:**

- **Validação de entrada:**  
  - Retorna **HTTP 400** quando faltam campos obrigatórios (`uid` ou `points`).  
  - Garante que nenhuma operação em banco é feita quando os dados são inválidos.

- **Atualização correta de pontos:**  
  - Usa `FieldValue.increment` (mockado) para somar o XP na coleção `users`.  
  - Registra um documento em `xpLog` com:
    - usuário (`uid`)  
    - origem do XP (`source`)  
    - quantidade de pontos (`points`)  
    - data/hora (`serverTimestamp`)

Esses testes asseguram que **o coração da gamificação** (cálculo e registro de XP) está funcionando como esperado.

---

### 2. Testes do Frontend (React)

No frontend, os testes com Jest garantem que a aplicação continua saudável a cada mudança:

- Verificação de renderização das páginas principais.  
- Execução de `npm test` no CI para detectar quebras de componentes ou erros de import.  
- `npm run build` garante que o **bundle de produção** é gerado com sucesso (sem erros de compilação).

Mesmo com uma suíte de testes pequena, o objetivo é garantir que:

- o projeto **builda sem erros**;  
- mudanças quebradas não passam despercebidas no pipeline.

---

### 3. Regras de Segurança e Fluxos Críticos 🔐

Além dos testes automatizados, foram realizados **testes manuais guiados** para validar:

- **Regras do Firestore**  
  - Colaborador acessa apenas seus próprios dados (metas, PDI, XP, DISC).  
  - Gestor consegue visualizar e acompanhar a equipe, sem poder alterar dados críticos indevidos.

- **Fluxos principais do sistema**  
  - Login e criação do perfil de usuário.  
  - Conclusão de metas e impacto no XP.  
  - Envio de kudos e atualização do ranking.  
  - Atualização de itens do PDI e somatória de XP.  
  - Primeira conclusão do DISC gerando bônus de XP.

---

## Como Rodar os Testes 🧾

### 1. Testes do Frontend

Na raiz do projeto:

```bash
npm test
```
### 2. Testes do Backend (Cloud Functions)

Dentro da pasta functions/:
```bash
cd functions
npm test
cd ..
```
## Evidência de Execução 📎
### Exemplo de saída da suíte de testes do backend:


<img width="556" height="259" alt="Screenshot_12" src="https://github.com/user-attachments/assets/7c445c0e-964a-4298-9c91-61b65d4277e9" />

### Exemplo de saída da suíte de testes do Frontend:
<img width="779" height="166" alt="Screenshot_13" src="https://github.com/user-attachments/assets/cf410e16-d33d-4986-a3a2-724923ce45e5" />


