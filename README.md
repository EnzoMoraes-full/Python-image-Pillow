# Imagens em tons de cinza com Python e Pillow

Exercício de processamento de imagem. O script percorre os pixels de um JPEG RGB, calcula a média simples dos três canais e salva essa média nos três canais de cada pixel da nova imagem.

## Como executar

Na pasta do repositório, com Python 3 instalado:

```bash
python -m pip install Pillow
python CodeDesafioMatrizIMG.py
```

O script lê [cachoroTrajado.jpg](cachoroTrajado.jpg) e grava [ChachorroPretoNoBranco.jpg](ChachorroPretoNoBranco.jpg). Se o arquivo de saída já existir, ele será sobrescrito na cópia local.
