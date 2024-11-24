
# Comandos Úteis para Flutter, Firebase e Dart

## **1. Comandos Gerais do Flutter**
| **Comando**                       | **Descrição**                                                                 |
|-----------------------------------|-------------------------------------------------------------------------------|
| `flutter create <nome>`           | Cria um novo projeto Flutter no diretório atual com o nome especificado.      |
| `flutter pub add <pacote>`        | Adiciona uma dependência ao arquivo `pubspec.yaml`.                           |
| `flutter pub remove <pacote>`     | Remove uma dependência do arquivo `pubspec.yaml`.                             |
| `flutter pub get`                 | Obtém as dependências especificadas no arquivo `pubspec.yaml`.               |
| `flutter pub upgrade`             | Atualiza todas as dependências para suas versões mais recentes compatíveis.  |
| `flutter pub outdated`            | Lista as dependências que possuem versões mais recentes disponíveis.         |
| `flutter run`                     | Executa o aplicativo no dispositivo conectado ou no emulador ativo.          |
| `flutter clean`                   | Remove arquivos temporários e diretórios de build do projeto.                |
| `flutter doctor`                  | Verifica o ambiente de desenvolvimento e as dependências necessárias.        |
| `flutter build apk`               | Gera um APK para dispositivos Android no modo release.                       |
| `flutter build ios`               | Gera um build para dispositivos iOS (necessita macOS).                       |
| `flutter build appbundle`         | Cria um App Bundle para publicação na Google Play Store.                     |
| `flutter analyze`                 | Analisa o código-fonte e identifica possíveis problemas ou más práticas.     |
| `flutter test`                    | Executa os testes unitários no projeto.                                      |
| `flutter upgrade`                 | Atualiza o Flutter SDK para a versão mais recente.                           |
| `flutter downgrade`               | Reverte para uma versão anterior do Flutter SDK.                             |
| `flutter precache`                | Faz o download de binários necessários para a execução do Flutter.           |

---

## **2. Comandos Relacionados ao Firebase**
| **Comando**                              | **Descrição**                                                                 |
|------------------------------------------|-------------------------------------------------------------------------------|
| `firebase init`                          | Inicializa o Firebase no diretório atual (configuração inicial).             |
| `firebase deploy`                        | Faz o deploy do projeto para o Firebase Hosting, Firestore, ou outros serviços. |
| `firebase emulators:start`               | Inicia os emuladores do Firebase para desenvolvimento local.                 |
| `firebase emulators:exec "<comando>"`    | Executa um comando enquanto os emuladores estão rodando.                     |
| `firebase deploy --only hosting`         | Faz deploy apenas para o Firebase Hosting.                                   |
| `firebase deploy --only firestore`       | Faz deploy apenas para o Firestore.                                          |
| `firebase deploy --only functions`       | Faz deploy apenas para Cloud Functions.                                      |
| `firebase projects:list`                 | Lista todos os projetos Firebase associados à sua conta.                     |
| `firebase logout`                        | Faz logout do CLI do Firebase.                                               |
| `firebase login`                         | Faz login na sua conta Firebase via CLI.                                     |

---

## **3. Comandos Relacionados ao Dart**
| **Comando**                      | **Descrição**                                                                 |
|----------------------------------|-------------------------------------------------------------------------------|
| `dart create <nome>`             | Cria um novo projeto Dart.                                                    |
| `dart pub get`                   | Obtém as dependências especificadas no arquivo `pubspec.yaml`.               |
| `dart pub add <pacote>`          | Adiciona uma dependência ao projeto.                                          |
| `dart pub remove <pacote>`       | Remove uma dependência do projeto.                                            |
| `dart pub outdated`              | Mostra pacotes que possuem versões mais recentes disponíveis.                |
| `dart run`                       | Executa o aplicativo Dart.                                                   |
| `dart analyze`                   | Analisa o código Dart e identifica problemas.                                |
| `dart format <arquivo>`          | Formata o código Dart para seguir boas práticas.                             |
| `dart test`                      | Executa os testes no projeto Dart.                                           |

---

## **4. Gerenciamento de Emuladores no Flutter**
| **Comando**                                 | **Descrição**                                                                 |
|---------------------------------------------|-------------------------------------------------------------------------------|
| `flutter emulators`                         | Lista todos os emuladores disponíveis no seu ambiente.                       |
| `flutter emulators --launch <id>`           | Inicia o emulador especificado pelo `<id>`.                                  |
| `flutter emulators --create [--name <nome>]`| Cria um novo emulador com um nome personalizado.                             |
| `flutter emulators --delete <id>`           | Exclui um emulador existente com o `<id>` especificado.                      |
| `flutter devices`                           | Lista todos os dispositivos conectados, incluindo emuladores e dispositivos físicos. |

---

## **5. Debugging e Logs**
| **Comando**                           | **Descrição**                                                                 |
|---------------------------------------|-------------------------------------------------------------------------------|
| `flutter logs`                        | Exibe os logs do dispositivo conectado para debug do aplicativo.             |
| `flutter run --debug`                 | Executa o aplicativo no modo de depuração.                                   |
| `flutter run --release`               | Executa o aplicativo no modo de produção (sem debug).                        |
| `flutter run --profile`               | Executa o aplicativo no modo de perfil para medir desempenho.                |
| `flutter attach`                      | Conecta-se a um aplicativo Flutter em execução para debug.                   |

---

## **6. Outros Comandos Úteis**
| **Comando**                           | **Descrição**                                                                 |
|---------------------------------------|-------------------------------------------------------------------------------|
| `flutter precache`                    | Faz o download de binários necessários, como o `dart-sdk`.                   |
| `flutter config --enable-web`         | Ativa o suporte para desenvolvimento web no Flutter.                         |
| `flutter config --enable-linux-desktop`| Ativa o suporte para desenvolvimento de aplicativos desktop no Linux.       |
| `flutter config --enable-macos-desktop`| Ativa o suporte para desenvolvimento de aplicativos desktop no macOS.       |
| `flutter config --enable-windows-desktop`| Ativa o suporte para desenvolvimento de aplicativos desktop no Windows.     |

---

### **Exemplo Prático de Uso com Firebase e Flutter**
1. Inicialize o Firebase no projeto:
   ```bash
   firebase init
   ```

2. Configure o Firebase Hosting:
   ```bash
   firebase deploy --only hosting
   ```

3. Use o Firebase Emulator para desenvolvimento local:
   ```bash
   firebase emulators:start
   ```




