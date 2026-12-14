# Velo Roadbook — Android WebView

Projeto Android Studio para abrir https://velo-friends-roadbook.lovable.app/ numa aplicação Android.

## Configuração
- Nome: Velo
- Application ID: com.velo.roadbook
- Ícone: imagem fornecida pelo utilizador
- WebView com JavaScript, DOM Storage e cookies ativados
- Navegação de voltar dentro do site

## Gerar o APK
1. Abrir esta pasta no Android Studio.
2. Aguardar a sincronização do Gradle.
3. Ligar um dispositivo Android ou criar um emulador.
4. Selecionar **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de debug ficará normalmente em `app/build/outputs/apk/debug/app-debug.apk`.

Nota: este projeto contém o código-fonte Android; o APK ainda precisa de ser compilado no Android Studio. Funcionalidades como geolocalização, upload de ficheiros e notificações push podem exigir permissões/integrações adicionais conforme o site as utilize.

## Compilar automaticamente no GitHub (sem instalar Android Studio no PC)
1. Cria um repositório no GitHub e carrega todos os ficheiros desta pasta.
2. Abre o separador **Actions** do repositório.
3. Executa **Build Velo APK** através de **Run workflow** (ou faz push para `main`).
4. Quando terminar, abre a execução e descarrega o artefacto `velo-roadbook-debug-apk`.
5. Extrai o ZIP do artefacto: contém `app-debug.apk`, pronto para instalar num Android.
