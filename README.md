# Diagnóstico Wi-Fi Android

Projeto Android nativo em Kotlin.

## O que mede

- SSID da rede Wi-Fi
- BSSID do roteador
- Frequência em MHz
- Banda: 2.4 GHz, 5 GHz ou 6 GHz
- Potência do sinal em dBm
- Velocidade do link em Mbps
- DNS
- HTTPS em sites externos
- Diagnóstico básico de lentidão/falha

## Como compilar

1. Abra a pasta no Android Studio.
2. Aguarde o Gradle sincronizar.
3. Conecte um celular Android com depuração USB ou use emulador.
4. Clique em Run.
5. Para gerar APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Observação

Em Android recente, SSID/BSSID podem aparecer ocultos se o usuário negar permissões ou se o serviço de localização/dispositivos próximos estiver desativado.
