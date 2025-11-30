# Guia de Instalação e Execução ⚙️

Siga estes passos para rodar o projeto **LevelRH** localmente.

---

## Pré-requisitos

- **Node.js** 18 ou superior (recomendado 20+)
- **Git** instalado
- Conta Google com um **projeto Firebase** criado, contendo:
  - Firebase **Auth**
  - Firebase **Firestore**
  - Firebase **Hosting** (opcional, para deploy)
  - Firebase **Cloud Functions** habilitadas
- (Opcional, mas recomendado) **Firebase CLI**:

```bash
npm install -g firebase-tools
```
**1. Clonando o repositório**

```bash
git clone https://github.com/gustavoKutzke/tcc.git
cd tcc
```
## 2. Configurando o Firebase no Frontend
2.1. Criar arquivo de ambiente

Na raiz do projeto, crie o arquivo:

```bash
touch .env.local
```
### 2.2. Preencher com os dados do seu projeto Firebase

Em Configurações do projeto → Seus apps → Configuração Web, copie os dados e preencha:

```bash
REACT_APP_FIREBASE_API_KEY=XXXX
REACT_APP_FIREBASE_AUTH_DOMAIN=XXXX.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=XXXX
REACT_APP_FIREBASE_STORAGE_BUCKET=XXXX.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=XXXX
REACT_APP_FIREBASE_APP_ID=XXXX
```
## 3. Instalando as dependências
### 3.1. Frontend (React)

Na raiz do projeto:

```bash
npm install
```
### 3.2. Backend (Cloud Functions)

Entre na pasta das funções e instale as dependências:

```bash
cd functions
npm install
cd ..
```
## 4. Executando em modo desenvolvimento
### 4.1. Frontend

Na raiz do projeto:

```bash
npm start
```

A aplicação ficará disponível em:

```bash
http://localhost:3000
```
### 4.2. Cloud Functions emuladas (opcional)

Se quiser rodar as Cloud Functions localmente com os emuladores do Firebase:

```bash
cd functions
firebase emulators:start
```
## 5. Rodando os testes automatizados
### 5.1. Testes do frontend

Na raiz do projeto:

```bash
npm test
```
### 5.2. Testes do backend (Cloud Functions)

```bash
cd functions
npm test
cd ..
```
## 6. Build para produção

Para gerar o build otimizado do frontend:

```bash
npm run build
```