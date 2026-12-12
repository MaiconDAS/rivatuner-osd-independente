# RivaTuner OSD Independente

[Português (Brasil)](README.md) · [English](README.en.md)  
**Windows** · **RTSS 7.3.7** · **Atualização 500 ms**

Compare CPU e GPU lado a lado durante o jogo. A versão com FPS mostra também a taxa de quadros atual e o 0,1% low. Os perfis usam os sensores do RTSS e dispensam HWiNFO e MSI Afterburner.

![Prévia com leituras de exemplo](preview-PT-BR.svg)

## Escolha o perfil

**Comece com GPU1 + FPS.** Basta um arquivo. Se o painel mostrar a placa integrada em vez da dedicada, experimente a versão GPU2. Os números indicam a ordem do RTSS, que pode ser diferente da ordem do Windows.

| Layout | GPU1 | GPU2 |
| --- | --- | --- |
| Com FPS e 0,1% low | [RTSS-FPS-PT-BR.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-PT-BR.ovl) | [RTSS-FPS-PT-BR-GPU2.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-PT-BR-GPU2.ovl) |
| Sem FPS | [RTSS-Compact-PT-BR.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-PT-BR.ovl) | [RTSS-Compact-PT-BR-GPU2.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-PT-BR-GPU2.ovl) |

[Baixar todos os perfis e guias em ZIP](https://github.com/MaiconDAS/rivatuner-osd-independente/archive/refs/heads/main.zip) · [Obter o RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/)

## Instalação

1. **Prepare o RTSS.** Instale o RivaTuner Statistics Server com o OverlayEditor. Se já usa um painel personalizado, salve uma cópia dele antes de trocar.
2. **Copie o perfil.** Baixe um arquivo da tabela. Se usou o ZIP, extraia-o. Coloque o `.ovl` em `Plugins\Client\Overlays` dentro da pasta do RTSS. O caminho padrão é `C:\Program Files (x86)\RivaTuner Statistics Server\Plugins\Client\Overlays`.
3. **Ative o painel.** Abra o RTSS, ligue **Show On-Screen Display** e confira **On-Screen Display support** no perfil do jogo. Em **Setup → Plugins**, marque **OverlayEditor.dll** e clique em **Aplicar**.
4. **Carregue o arquivo.** Dê dois cliques em **OverlayEditor.dll**, abra **Layouts → Load** e selecione o arquivo copiado. Confirme, mantenha o RTSS aberto e inicie o jogo.
5. **Confira as leituras.** Entre em uma cena 3D. Veja se o uso e o clock mudam e se a VRAM corresponde à placa usada. No OverlayEditor, **Data sources → Edit** (`Ctrl+D`) mostra as fontes. Compare os valores durante o jogo antes de trocar para GPU2.

**Atalho opcional** · Em **Setup → Plugins**, habilite **HotkeyHandler.dll** e abra suas configurações. Selecione **Toggle On-Screen Display**, pressione **Home** e aplique. A tecla é configurada por computador. Para voltar ao painel anterior, carregue o perfil salvo em **Layouts → Load**.

## Compatibilidade e solução de problemas

O painel original foi usado com RTSS 7.3.7 e uma RTX 3060 Laptop. Os arquivos GPU2 foram conferidos por comparação das fontes, mas ainda não foram testados em uma segunda máquina. O suporte varia conforme o driver e os sensores disponíveis.

| Sintoma | O que verificar |
| --- | --- |
| Nada aparece | Verifique o RTSS em execução, o plugin e o perfil do jogo. Teste outro jogo para identificar uma restrição específica do aplicativo. |
| GPU errada | Compare GPU1 e GPU2 com a mesma cena. A versão GPU2 troca as cinco leituras de vídeo juntas. Use GPU1 se não houver um segundo adaptador no RTSS. |
| Temperatura ou watts ausentes | Confira a leitura correspondente em `Ctrl+D`. O layout não cria sensores que o hardware ou o driver não expõe. |
| VRAM diferente em placa integrada | A GPU pode compartilhar RAM com o sistema. A leitura não equivale necessariamente à memória dedicada de uma placa de vídeo. |
| FPS aparece, mas o 0,1% low não | Aguarde a coleta de quadros. Se o PresentMon estiver indisponível, inicie a gravação de estatísticas de benchmark no RTSS para usar o contador alternativo. |
| Leituras duplicadas | Desative a exibição das mesmas métricas em outros programas de monitoramento. |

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

