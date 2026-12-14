# File Bridge AI — versão inicial 0.1.0

Aplicativo Android nativo feito em Kotlin + Jetpack Compose.

## O que já funciona nesta versão
- Tela inicial de conversa.
- Seletor oficial de pasta do Android.
- Permissão de leitura e escrita para a pasta escolhida.
- Criação de arquivos de texto dentro da pasta autorizada.
- Listagem simples dos arquivos da pasta.
- Interpretador local provisório para pedidos como `Crie um arquivo chamado ideias.txt`.

## O que ainda NÃO funciona
- Ainda não existe uma IA conectada (offline ou online).
- O chat entende apenas alguns comandos simples programados no próprio app.
- Não há integração com a conversa do ChatGPT.
- Ainda não há leitura/edição avançada, mover/copiar, ZIP ou confirmação de ações destrutivas.

**Importante:** esta é uma base inicial. Não anuncie o aplicativo como uma IA completa até conectar e testar um provedor de IA.

## Como publicar este projeto no GitHub pelo navegador

1. Entre em https://github.com e faça login.
2. Clique no botão **New** para criar um repositório.
3. Dê o nome `FileBridgeAI`.
4. Escolha **Public** ou **Private**. Para compartilhar o código, Public é mais simples.
5. Não marque a opção para adicionar README, `.gitignore` ou licença (os arquivos já estão neste projeto).
6. Clique em **Create repository**.
7. Na página do repositório, clique em **Add file** → **Upload files**.
8. Extraia este ZIP no computador. Abra a pasta `FileBridgeAI_GitHub` e envie o conteúdo dela para o GitHub. Envie também a pasta oculta `.github` (ela contém a automação que compila o APK).
9. No campo de mensagem, escreva `Enviar projeto inicial` e clique em **Commit changes**.

## Como gerar o APK automaticamente pelo GitHub

Depois de enviar os arquivos:

1. Abra a aba **Actions** do repositório.
2. Se aparecer uma confirmação para habilitar Actions, confirme.
3. Abra o fluxo **Build Android APK**.
4. Clique em **Run workflow** (ou faça um novo commit para iniciar automaticamente).
5. Aguarde o processo terminar com um símbolo verde.
6. Abra a execução concluída.
7. Desça até **Artifacts** e baixe `FileBridgeAI-debug-apk`.
8. Extraia o ZIP baixado. Dentro dele estará `app-debug.apk`.
9. Envie o APK para seu celular e instale. Talvez seja necessário permitir a instalação de apps desta fonte nas configurações do Android.

## Como abrir no Android Studio

- Abra a pasta do projeto no Android Studio.
- Aguarde a sincronização.
- Use **Build → Build APK(s)**.
- O APK de depuração fica em `app/build/outputs/apk/debug/`.

## Requisitos técnicos
- JDK 17.
- Android Gradle Plugin 8.7.3.
- Gradle 8.9.
- Android SDK 35.
- Min SDK 26 (Android 8.0).

## Próxima etapa: conectar uma IA de verdade

Para o chat executar pedidos variados, será necessário integrar um serviço de IA por meio de um backend seguro. **Não coloque uma chave de API diretamente no aplicativo Android nem publique uma chave no GitHub.** O app deve enviar o pedido ao seu servidor, e o servidor conversa com o provedor de IA. Depois, o app precisa validar a resposta e executar somente operações permitidas na pasta que o usuário autorizou.
