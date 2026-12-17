SPECTRANCE MOBILE - PROTOTIPO 1.0

O que já funciona:
- Modo TOQUE: arraste o dedo para mexer nas partículas.
- Modo CÂMERA: tenta abrir a câmera traseira como fundo; o toque continua controlando os efeitos.
- Modo VR BOX: renderização lado a lado para visor de celular; toque funciona como mira/controle antes de colocar no visor.
- Formas: coração, nuvem, galáxia e explosão.

Limitações honestas desta primeira versão:
- Ainda NÃO tem rastreamento real de mãos/dedos por visão computacional. O modo câmera usa câmera + toque.
- O VR Box tem visual estéreo simples, sem rastreamento avançado de cabeça nem controlador VR dedicado.
- Este pacote é o projeto-fonte Android, não um APK já compilado.

Como gerar o APK:
1. Instale Android Studio em um computador.
2. Abra a pasta SpectranceMobile (esta pasta) no Android Studio.
3. Aguarde a sincronização do Gradle e instale o Android SDK 35 se solicitado.
4. Menu Build > Build Bundle(s) / APK(s) > Build APK(s).
5. O APK de teste ficará em app/build/outputs/apk/debug/app-debug.apk.

Para usar a câmera, permita a permissão quando o Android solicitar. O modo VR Box deve ser ativado antes de encaixar o telefone no visor.
