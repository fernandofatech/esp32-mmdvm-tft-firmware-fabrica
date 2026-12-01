# Firmware de fábrica: hotspot MMDVM ESP32-S3 com tela TFT 1,9"

Backup completo da flash (16 MB) de um hotspot "Jumbospot" MMDVM ESP32 de bolso, lido antes de qualquer
configuração ou atualização. Serve para reviver um aparelho igual que ficou com a tela apagada ou travado
depois do Update pela web.

| | |
|---|---|
| Placa | ESP32-S3 (16 MB flash, 8 MB PSRAM), tela TFT 1,9" ST7789, MMDVM_HS_Hat simplex |
| Firmware | `20260801_DMR_BETA` (variante TFT do vendedor, fonte não publicada) |
| Arquivo | `esp32-mmdvm-tft-20260801_DMR_BETA-fabrica-16MB.bin` (na aba Releases) |
| SHA-256 | `7e7df7f16e54197f31be1277fb9b926425fc12467a4346b2ce15b63ce5c19e84` |

A configuração gravada é a de fábrica: indicativo `NOCALL`, DMR ID 0, 434,000 MHz, Wi-Fi `TEST`,
rede própria `MMDVM-Setup` (senha `mmdvm1234`), painel `admin` / `pi-star`. Depois de gravar,
configure o seu indicativo, ID e Wi-Fi pelo painel.

## Como gravar

Com o aparelho no USB (segure BOOT ao conectar se a porta não aparecer):

```
pip install esptool
esptool --chip esp32s3 --port /dev/ttyACM0 erase_flash
esptool --chip esp32s3 --port /dev/ttyACM0 write_flash 0 esp32-mmdvm-tft-20260801_DMR_BETA-fabrica-16MB.bin
```

No Windows a porta é `COMx`; no Mac, `/dev/cu.usbmodem*`.

## Cuidados

- Não use o botão Update da página de firmware: ele baixa o firmware oficial do
  javastraat/esp32_mmdvm_hotspot, que só conhece tela OLED, e a tela TFT apaga.
- A cada boot ele transmite 3 s de teste DMR na frequência configurada.
- O firmware de fábrica manda status por ESP-NOW para um MAC do fabricante (`espnow_sender`); dá para
  desligar no painel.

Compartilhado sem garantia, para ajudar quem tem o mesmo aparelho. 73, PU2TQF
