# MEU FRETE

Calculadora inteligente para entregadores: valor mínimo por corrida, combustível, desgaste da moto, lucro por entrega e meta diária.

- `index.html`: página de vendas
- `app.html`: o app (funciona no navegador do celular)
- `manifest.webmanifest` e `sw.js`: deixam o app instalável pelo Chrome e funcionando offline
- `android/`: projeto Android (WebView) que empacota o `app.html`
- `.github/workflows/android-apk.yml`: compila o APK a cada mudança e publica em Releases

Download do APK: https://github.com/gabrielsobral890-lab/meu-frete/releases/latest/download/meu-frete.apk
