
# Serviços do Firebase

O Firebase oferece uma ampla gama de serviços para ajudar no desenvolvimento de aplicativos. Aqui estão os principais serviços que utilizaremos neste projeto:

---

## 🔑 Firebase Authentication (Auth)

### O que é?
O Firebase Authentication fornece um sistema seguro e fácil de implementar para autenticação de usuários. Ele suporta:
- Login por email e senha
- Login por redes sociais como Google, Facebook, Apple, etc.
- Autenticação anônima para testes e acesso inicial
- Integração com APIs seguras para proteger os dados

### Como utilizaremos no projeto?
1. Configuraremos autenticações por:
   - **Email e Senha**
   - **Google**
   - **Facebook**
2. Usaremos o Firebase Auth para gerenciar sessões de usuário e tokens JWT.

---

## 🌐 Firebase Hosting

### O que é?
Firebase Hosting é uma solução de hospedagem para aplicativos da web, que fornece:
- Hospedagem segura via HTTPS
- Suporte para Progressive Web Apps (PWAs)
- Integração com o Firebase CLI para implantações rápidas

### Como utilizaremos no projeto?
- Hospedaremos a interface web do **AgendaPro**.
- Usaremos redirecionamentos para integração com APIs e autenticação.

---

## 📊 Firebase Realtime Database

### O que é?
O Firebase Realtime Database é um banco de dados baseado em JSON que sincroniza os dados em tempo real para todos os clientes conectados.

### Recursos principais:
- Sincronização em tempo real
- Banco de dados offline (os dados são armazenados localmente e sincronizados quando a conexão é restaurada)
- Estrutura simples baseada em JSON

### Como utilizaremos no projeto?
- Armazenaremos e sincronizaremos dados do usuário, como:
  - Agendamentos
  - Informações dos serviços
  - Dados temporários para notificações e interações em tempo real

---

## 📦 Firebase Cloud Storage

### O que é?
O Firebase Storage é usado para armazenar e servir arquivos, como imagens, vídeos e outros tipos de mídia.

### Recursos principais:
- Upload e download seguro de arquivos
- Otimizado para conteúdo dinâmico e estático
- Permissões baseadas em regras de segurança

### Como utilizaremos no projeto?
- Armazenaremos:
  - Imagens de perfil dos usuários
  - Fotos dos serviços (ex.: imagens de lava-jato)
  - Outros arquivos relacionados ao app

---

## ⚙️ Como configurar cada serviço no Firebase

### 1. Criação do Projeto Firebase
1. Acesse o [console do Firebase](https://console.firebase.google.com/).
2. Clique em **Adicionar Projeto** e siga as instruções.
3. Ative os serviços necessários:
   - **Authentication**
   - **Hosting**
   - **Realtime Database**
   - **Storage**

### 2. Configuração do Firebase Authentication
- Navegue até **Authentication** > **Métodos de Login**.
- Ative os provedores de login desejados (Google, Facebook, etc.).
- Configure as chaves e IDs necessárias.

### 3. Configuração do Hosting
- Use o Firebase CLI para implantar:
  ```bash
  firebase init hosting
  firebase deploy
  ```

### 4. Configuração do Realtime Database
- Navegue até **Realtime Database** no console do Firebase.
- Configure as regras para leitura/escrita:
  ```json
  {
    "rules": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
  ```

### 5. Configuração do Cloud Storage
- Navegue até **Storage** e ative-o.
- Configure regras de segurança semelhantes às do Realtime Database:
  ```json
  rules_version = '2';
  service firebase.storage {
    match /b/{bucket}/o {
      match /{allPaths=**} {
        allow read, write: if request.auth != null;
      }
    }
  }
  ```

---

## 🔍 Recursos adicionais

### Documentação oficial do Firebase
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Firebase Hosting](https://firebase.google.com/docs/hosting)
- [Firebase Realtime Database](https://firebase.google.com/docs/database)
- [Firebase Cloud Storage](https://firebase.google.com/docs/storage)

🚀 **Pronto! Com esses serviços configurados, o projeto estará preparado para um funcionamento robusto e seguro!**
