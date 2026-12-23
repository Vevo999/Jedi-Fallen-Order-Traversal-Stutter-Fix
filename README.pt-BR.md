![Jedi Fallen Order Traversal Stutter Fix](assets/cover.png)

[English](README.md) | **Português**

# Jedi Fallen Order Traversal Stutter Fix

Um mod que reduz os engasgos de travessia de **Star Wars Jedi: Fallen Order** no PC: as travadinhas ao entrar em uma área nova.

**[Baixe a versão mais recente](../../releases/latest)** (`JFOStreamFix_2.0.4.zip`)

> **Requisito mínimo: processador com 4 núcleos** e Windows 10 ou 11 de 64 bits. Com 2 núcleos o jogo não passa do primeiro carregamento.

## O que faz

- Divide em vários quadros o trabalho de entrar em áreas novas, que causa os engasgos de travessia.
- Faz a limpeza de memória do jogo enquanto ele só espera a imagem.
- Quando um quadro atrasa, o movimento continua liso, sem pular para frente (novo na 2.0.4).
- A limpeza de memória completa que o jogo pede ao sair de uma área é feita aos poucos, alguns ms por quadro (novo na 2.0.4).
- Limita o fps com precisão. No automático usa a taxa da tela. Em telas de 100 a 146 Hz fica 5% abaixo (114 fps em 120 Hz, 137 fps em 144 Hz), para continuar dentro do G-Sync/FreeSync.
- Encurta a tela preta ao continuar e renascer, e pula os vídeos de abertura.

Não muda a qualidade gráfica escolhida no jogo nem altera os arquivos originais dele. O mod coloca os arquivos dele ao lado do executável e um trecho marcado de ajustes no `Engine.ini` do jogo. O desinstalador remove os dois.

## Recomendado: use junto com o SCSKiller

O jogo tem dois tipos de engasgo, e cada ferramenta cuida de um:

| Engasgo | Ferramenta |
|---|---|
| Ao entrar em áreas novas (travessia) | Este mod |
| Shaders compilados durante o jogo | [SCSKiller](https://github.com/BlueHeisenberg/SCSKiller) |

O SCSKiller é um programa gratuito, feito por BlueHeisenberg, que compila os shaders do jogo antes de você jogar. Este jogo usa DirectX 11, e nele o SCSKiller funciona **só em placas NVIDIA**.

1. Baixe o SCSKiller só pela [página oficial](https://github.com/BlueHeisenberg/SCSKiller/releases/latest).
2. Com o jogo fechado, abra o SCSKiller, coloque Star Wars Jedi: Fallen Order na fila e clique em **Compile**.
3. Jogue normalmente. Compile de novo depois de atualizar o driver da placa de vídeo.

Se você ligar a opção **Record** do SCSKiller, desligue quando terminar. Se der problema com os dois ativos, coloque `GpuBufferPool=0` no `JFOStreamFix.ini`.

## Tutorial

### Instalar

1. Feche o jogo.
2. Baixe o `JFOStreamFix_2.0.4.zip` em [Releases](../../releases/latest) e extraia o zip inteiro para uma pasta qualquer.
3. Abra `INSTALAR.bat`. Ele procura o jogo sozinho. Se não achar, cole o caminho da pasta que tem o `starwarsjedifallenorder.exe`. Ele termina em `SwGame\Binaries\Win64`.
4. Abra o jogo normalmente.

**À mão:** copie `dsound.dll`, `JFOStreamFix.ini`, `JFOStreamFix_cvars.txt` e `JFOStreamFix_gpupool_jogo.txt` para a pasta `SwGame\Binaries\Win64` do jogo. Na Steam, clique com o botão direito no jogo > Gerenciar > Ver arquivos locais para achar a pasta.

Se outro mod já usa um `dsound.dll`, só um dos dois pode ficar ativo. O instalador guarda uma cópia do outro e a devolve quando você desinstala.

### Conferir se funcionou

Depois de abrir o jogo, aparece o arquivo `JFOStreamFix.log` em `SwGame\Binaries\Win64`. A primeira linha diz `JFOStreamFix 2.0.4 loaded`.

### Ajustar o fps

- Desligue qualquer outro limitador de fps (RivaTuner, Special K ou o do driver).
- Coloque o limite do próprio jogo no valor que você quer ou acima dele. Vale o menor dos dois limites.

### Configurações

Abra o `JFOStreamFix.ini` no Bloco de Notas. Ele é lido cada vez que o jogo abre.

| Ajuste | O que faz |
|---|---|
| `FrameLimit=-1` | `-1` automático, `0` desligado, ou o número que quiser, como `60` |
| `IntroMaxSeconds=0` | `-1` volta a mostrar os vídeos de abertura |
| `BlackScreenAfterLoading=1.5` | Segundos de tela preta depois de carregar. Aumente se algo aparecer incompleto ao renascer. |
| `AsyncLoadingThread=1` | Coloque `0` se o jogo travar no carregamento |

### Desinstalar

Feche o jogo e abra `DESINSTALAR.bat`.

## O que foi feito

O mod é uma `dsound.dll` que o próprio jogo carrega. Ele age na memória, com o jogo aberto, e confere o código do jogo antes de mudar qualquer coisa. Os engasgos foram medidos quadro a quadro, para descobrir o que o jogo fazia em cada um. Estas foram as causas e o que foi feito em cada uma:

| O que causava o engasgo | O que o mod faz |
|---|---|
| Partes da área ligadas e desligadas todas no mesmo quadro | Dá um limite de tempo por quadro a esse trabalho e deixa o que não couber para os próximos |
| Centenas de texturas, malhas e shaders enviados de uma vez para a placa de vídeo | Envia uma quantidade limitada por quadro e cria as texturas novas uma por vez |
| Buffers de vídeo criados na hora em que a área aparece | Mantém um estoque de buffers pronto, no tamanho certo para a memória da sua placa, e repõe nos quadros calmos |
| Limpeza de memória do Unreal parando o jogo no meio da partida | Passa a limpeza para o fim do quadro, quando o jogo só espera, e junta as que vêm em sequência |
| Blocos grandes de memória devolvidos ao Windows | Libera esses blocos em uma thread separada |
| Shaders descompactados e tecidos preparados de novo a cada vez | Descompacta os shaders em segundo plano e reaproveita shaders e tecidos já preparados |
| Arquivos carregados pela mesma thread que roda o jogo | Usa a thread de carregamento separada que o próprio motor tem |
| Quadros entregues em tempos irregulares | Segura cada quadro até a hora exata e deixa o jogo trabalhar até um quadro adiantado, para compensar um quadro lento |
| Cerca de 6 segundos de tela preta depois de a área já ter carregado | Reduz para 1,5 segundo |

Trabalhar um quadro adiantado custa alguns milissegundos de resposta do controle. Para desligar, coloque `FrameHeadStart=0` no `JFOStreamFix.ini`.

**Resultado medido:** 2 minutos andando por Bogano a 144 fps, no PC descrito abaixo. Um quadro normal leva 6,9 ms. De 17.278 quadros, 11 levaram 9 ms ou mais, e o mais lento levou 15,7 ms. É uma única partida, e o resultado depende do seu PC.

## O que esperar

Engasgos menores e em menor número, não zero. Alguns continuam logo depois de carregar um save e ao renascer.

## Testado em

Um PC: Ryzen 7 9800X3D, RTX 5090, Windows 11, versão Steam. PCs mais fracos foram só simulados nesse mesmo PC, com 4 processadores e limites de 60, 114 e 137 fps. Outras placas, a versão EA e o Linux não foram testados. Em outra versão do jogo, cada parte que não reconhece o código fica desligada.

## Algo deu errado?

Desinstale e abra uma [issue](../../issues) com a configuração do seu PC e o arquivo `JFOStreamFix.log`. Copie o log **antes** de desinstalar, porque o desinstalador apaga esse arquivo.

---

Mod de fã, não oficial. Sem ligação com a Electronic Arts, a Respawn Entertainment ou a Lucasfilm, e sem aprovação delas. Não contém arquivos do jogo. A capa usa a arte do jogo na Steam, © Electronic Arts e Lucasfilm.
