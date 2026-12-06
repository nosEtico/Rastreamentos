# handno

Rastreamento de mãos em tempo real para Android. A câmera acompanha até duas mãos e desenha as articulações ao vivo, com contagem de mãos e de dedos levantados.

Stack: WebView + MediaPipe Hand Landmarker, com a interface em uma única página HTML (`app/src/main/assets/index.html`).

## Gerar o APK

Cada push executa o workflow **Build APK** no GitHub Actions. Baixe o `handno-debug` na aba Actions da execução.

Localmente, com Android Studio: abra a pasta do projeto e rode `Build > Build APK(s)`.

## Requisitos

- Android 7.0 (API 24) ou superior
- Permissão de câmera e conexão com a internet no primeiro uso (o modelo é carregado pela CDN)
