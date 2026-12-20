# Jedi Fallen Order Traversal Stutter Fix

Versão 2.0.2 (JFOStreamFix)

Correção de engasgos de travessia para **Star Wars Jedi: Fallen Order**.

> **Requisito mínimo: processador com 4 núcleos** e Windows 10 ou 11 de 64 bits. Com 2 núcleos o jogo não passa do primeiro carregamento.

## O que faz

- Divide em vários quadros o trabalho de entrar em áreas novas, que causa os engasgos de travessia.
- Faz a limpeza de memória do jogo enquanto ele só espera a imagem.
- Limita o fps com precisão. No automático usa a taxa da tela. Em telas de 100 a 146 Hz fica 5% abaixo (114 fps em 120 Hz, 137 fps em 144 Hz), para continuar dentro do VRR.
- Encurta a tela preta ao continuar e renascer, e pula os vídeos de abertura.

Não muda a qualidade gráfica escolhida no jogo e não altera os arquivos originais dele.

## Instalar

1. Feche o jogo.
2. Baixe o `JFOStreamFix_2.0.2.zip` na página de [Releases](https://github.com/Vevo999/Jedi-Fallen-Order-Traversal-Stutter-Fix/releases/latest) e extraia o zip inteiro para uma pasta qualquer.
3. Abra `INSTALAR.bat`. Para remover, abra `DESINSTALAR.bat`.

Se você usa outro limitador de fps (RivaTuner, Special K ou o do driver), desligue um dos dois.

## Testado em

Um PC: Ryzen 7 9800X3D, RTX 5090, Windows 11, versão Steam. PCs mais fracos foram só simulados nesse mesmo PC, com 4 processadores e limites de 60, 114 e 137 fps. Outras placas, a versão EA e o Linux não foram testados.

Se algo der errado, remova e envie o `JFOStreamFix.log` da pasta do jogo.
