# RivaTuner OSD Independente

[Português (Brasil)](README.md) · [English](README.en.md)

Painel compacto para acompanhar CPU, GPU e FPS durante o jogo. As duas colunas usam o mesmo alinhamento para facilitar a comparação. O perfil funciona no RivaTuner Statistics Server sem depender do HWiNFO.

![Exemplo do painel com CPU, GPU e FPS](preview-PT-BR.svg)

**[Baixar RTSS-FPS-PT-BR.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-PT-BR.ovl)** · [Versão sem FPS](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-PT-BR.ovl)

## Instalação

1. Baixe o arquivo `.ovl`. Se o GitHub abrir o conteúdo, clique em **Download raw file**.
2. Copie o arquivo para `C:\Program Files (x86)\RivaTuner Statistics Server\Plugins\Client\Overlays`.
3. Abra o RTSS e ative **Show On-Screen Display**. Em **Setup → Plugins**, marque **OverlayEditor.dll** e clique em **Aplicar**.
4. Dê dois cliques em **OverlayEditor.dll**. Em **Layouts → Load**, escolha **RTSS-FPS-PT-BR.ovl**. Confirme e abra o jogo.

Para alternar o painel com **Home**, habilite **HotkeyHandler.dll** na mesma aba. Abra o plugin, selecione o campo **Toggle On-Screen Display**, pressione **Home** e aplique. O atalho é uma configuração local do RTSS e não acompanha o arquivo de layout.

## Como ler o painel

| Linha | Coluna esquerda | Coluna direita |
| --- | --- | --- |
| TEMP | Temperatura da CPU | Temperatura da GPU |
| USO | Uso da CPU | Uso da GPU |
| CLOCK | Frequência da CPU em GHz | Frequência da GPU em GHz |
| POT. | Potência da CPU em W | Potência da GPU em W |
| MEM | RAM em uso | VRAM em uso |
| FPS | FPS atual | 0,1% low |

O rodapé mostra duas medidas do jogo. O perfil calcula o 0,1% low dividindo 1.000 pelo percentil 99,9 dos intervalos entre quadros em milissegundos, usando o PresentMon do RTSS. Se esses dados estiverem indisponíveis, o painel usa a estatística nativa `<FR01L>`. Pode ser necessário iniciar a gravação de estatísticas de benchmark para essa alternativa. Aguarde a coleta de quadros antes de interpretar o resultado.

O painel atualiza a cada 500 ms. Para memória, o layout divide a leitura em MB por 1.000. A prévia usa valores ilustrativos.

## Compatibilidade

Testado no RTSS 7.3.7. As leituras dependem dos sensores disponíveis. Em computadores com várias GPUs, confira se **GPU1** corresponde à placa usada no jogo em **Data sources**. Se algum campo ficar em branco, verifique a fonte correspondente no editor. As ventoinhas em RPM não fazem parte deste perfil.

Este projeto contém apenas os layouts e a documentação. O RTSS e seus plugins são distribuídos separadamente.
