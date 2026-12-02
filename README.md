# Dalazen Battery Monitor · firmware

Página pública de instalação e atualização do monitor de bateria da Dalazen
Motorhomes: https://fabiodalazem.github.io/dalazen-firmware/

- `firmware/shunt.ino.merged.bin`: imagem completa (offset 0x0), para a
  primeira gravação pelo cabo (botão "Instalar", ESP Web Tools).
- `firmware/shunt.ino.bin`: atualização, enviada pela página de manutenção
  da própria placa.
- `firmware.json`: versão, data e novidades.

Os arquivos são gerados pelo `publicar_firmware.sh` do repositório do projeto.
Nenhum segredo vai no firmware: a chave do SmartShunt e a senha do Wi-Fi
ficam só na memória de cada placa.
