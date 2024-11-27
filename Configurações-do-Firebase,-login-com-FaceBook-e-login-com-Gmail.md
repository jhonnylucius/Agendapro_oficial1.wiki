# Configuração do Firebase, Facebook e Gmail para Login no Projeto

Este guia explica como configurar o Firebase, o login com Facebook e o login com Gmail para o seu projeto.

---

## 🔥 Configuração do Firebase

1. **Acesse o [Console do Firebase](https://console.firebase.google.com/)**.
2. **Crie um novo projeto**:
   - Clique em "Adicionar projeto".
   - Dê um nome ao projeto.
   - Siga as etapas para configurar o Google Analytics (opcional).
3. **Adicione o aplicativo ao Firebase**:
   - No painel do projeto, clique em "Adicionar app".
   - Escolha a plataforma: Android ou Web.
   - Preencha os detalhes solicitados, como o nome do pacote (Android) ou domínio (Web).
4. **Baixe os arquivos de configuração**:
   - Para Android: Baixe o arquivo `google-services.json` e adicione-o ao diretório `android/app` do projeto.
   - Para iOS: Baixe o arquivo `GoogleService-Info.plist` e adicione-o ao diretório `ios/Runner`.
5. **Ative o Firebase Authentication**:
   - Vá para "Authentication" no painel do Firebase.
   - Clique em "Método de login" e ative os provedores que deseja usar (E-mail/Senha, Google, Facebook, etc.).
6. **Configuração adicional no código**:
   - Certifique-se de que o arquivo `firebase_options.dart` foi gerado corretamente.
   - Configure o Firebase no arquivo `main.dart` do projeto.

---

## 📘 Configuração do Login com Facebook

1. **Crie um aplicativo no [Facebook Developers](https://developers.facebook.com/)**:
   - Clique em "Meus aplicativos" > "Criar Aplicativo".
   - Selecione "Outro" > "Continuar".
   - Preencha as informações básicas e clique em "Criar Aplicativo".
2. **Adicione o Facebook Login**:
   - No painel, clique em "Configurações" > "Adicionar Produto".
   - Escolha "Facebook Login" e configure-o.
3. **Configuração da Plataforma**:
   - Para Android: 
     - Vá para "Configurações" > "Configurações Básicas" e insira o nome do pacote do Android.
     - Gere e registre a chave de hash no Facebook.
   - Para Web:
     - Configure o domínio do site no painel do Facebook.
4. **Obtenha o App ID e a Chave Secreta**:
   - Copie o **App ID** e a **App Secret** para configurar no Firebase e no código.
5. **Integração no Firebase**:
   - No painel do Firebase, em "Authentication", adicione o **App ID** e a **Chave Secreta** na configuração do Facebook.

---

## 📧 Configuração do Login com Gmail

1. **Ative a API do Google no [Console do Google Cloud](https://console.cloud.google.com/)**:
   - Crie um novo projeto ou use um existente.
   - Vá para "APIs e Serviços" > "Bibliotecas" e ative a API **Google People API**.
2. **Crie uma Credencial OAuth**:
   - Vá para "APIs e Serviços" > "Credenciais".
   - Clique em "Criar Credencial" > "ID do Cliente OAuth".
   - Escolha o tipo de aplicativo (Web, Android, etc.).
   - Configure o URI de redirecionamento, como `https://seu-projeto.firebaseapp.com/__/auth/handler`.
3. **Obtenha o Client ID e o Client Secret**:
   - Copie o **Client ID** e o **Client Secret** para usar no Firebase.
4. **Integração no Firebase**:
   - No painel do Firebase, em "Authentication", ative o provedor Google e insira o **Client ID** e o **Client Secret**.

---

## ⚠️ Notas Importantes

- Certifique-se de adicionar todas as permissões necessárias no arquivo `AndroidManifest.xml` (Android) ou no `Info.plist` (iOS).
- Teste os logins em diferentes cenários para garantir que estão funcionando corretamente.
- Sempre mantenha suas chaves e credenciais em segurança. Nunca as compartilhe publicamente.

Esperamos que este guia seja útil! 🚀