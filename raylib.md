# Pong em C++ com raylib

Nov 8, 2026 · @Arthur Rodrigues Cardoso

## Visão geral

No fim você tem um Pong nativo rodando no Debian 13, com menu, modo 2 jogadores e contra a CPU, placar, som e pausa, escrito por você em C++ com raylib 6.2 e compilado com CMake.

O guia diz o que fazer em cada etapa, quais funções da API olhar e a lógica em pseudocódigo. A tradução pra C++ é sua.

**Regras da casa**

- Desliga qualquer extensão de autocomplete com IA no editor enquanto durar o projeto.
- Travou? Ordem de consulta: cheatsheet do raylib, exemplo oficial parecido, cppreference. Só depois disso, fórum.
- Cada etapa termina com algo visível rodando. Não avança sem compilar e testar.

| Peça | Escolha | Motivo |
| --- | --- | --- |
| Linguagem | C++17 | Padrão suportado por qualquer g++ recente, tem tudo que o projeto precisa |
| Janela, desenho, input, áudio | raylib 6.2 | API pequena e direta, um header só (raylib.h) |
| Build | CMake com FetchContent | Baixa e compila o raylib junto com o projeto, sem instalar a lib no sistema |
| Compilador | g++ (pacote build-essential) | Já vem no apt do Debian |
| Editor | VS Code com a extensão C/C++ ou clangd | Autocomplete normal (sem IA) e debug com gdb |

O raylib é uma API em C, e você chama ela de C++ sem nenhum ajuste. Existe um wrapper chamado raylib-cpp, mas a sugestão é usar a API direta e deixar o C++ pra sua parte: structs, classes, enum class, separação em arquivos. É aí que você pratica a linguagem.

## O que instalar no Debian 13

Três comandos no terminal deixam a máquina pronta. A lista de bibliotecas vem da [wiki oficial do raylib para Linux](https://github.com/raysan5/raylib/wiki/Working-on-GNU-Linux).

1. Compilador, git, CMake e debugger:

```bash
sudo apt install build-essential git cmake gdb
```

2. Bibliotecas que o raylib usa por baixo (áudio ALSA, OpenGL via Mesa, janela X11 e Wayland):

```bash
sudo apt install libasound2-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libglu1-mesa-dev libxcursor-dev libxinerama-dev libwayland-dev libxkbcommon-dev
```

3. Confere as versões. O CMake precisa ser 3.14 ou mais novo por causa do FetchContent\_MakeAvailable, e o do apt do Debian 13 passa disso com folga:

```bash
g++ --version
cmake --version
```

**Programas de apoio**

| Programa | Pra quê | Onde |
| --- | --- | --- |
| VS Code | Editor | Pacote .deb em [code.visualstudio.com](https://code.visualstudio.com/), instalado com `sudo apt install ./arquivo.deb` |
| Extensão C/C++ (Microsoft) ou clangd | Autocomplete, ir pra definição, debug | Marketplace do VS Code |
| Extensão CMake Tools | Configurar e compilar direto do editor | Marketplace do VS Code |
| rFXGen | Gerar os bips de raquete, parede e ponto em .wav | [raylibtech.itch.io/rfxgen](https://raylibtech.itch.io/rfxgen) (roda no navegador ou baixa) |

No GNOME do Debian, que roda em Wayland por padrão, a janela abre normal pelo XWayland, então não precisa mexer em nenhuma flag de build.

## Estrutura do projeto e CMake

O projeto fica com uma pasta de código, uma de sons e um CMakeLists que baixa o raylib 6.2 sozinho na primeira compilação.

```text
pong/
  CMakeLists.txt
  .gitignore          (ignora build/)
  assets/
    paddle.wav
    wall.wav
    score.wav
  src/
    main.cpp          (só cria o Game e roda o loop)
    game.hpp / .cpp   (estado, placar, telas)
    paddle.hpp / .cpp
    ball.hpp / .cpp
```

Comece com tudo no main.cpp e separe em arquivos na etapa 4. Separar antes de ter algo rodando só atrasa.

**Montando o CMakeLists na mão**

Em vez de copiar um pronto, abre o [template oficial do raylib para CMake](https://github.com/raysan5/raylib/blob/master/projects/CMake/CMakeLists.txt), entende cada linha e escreve o seu. O que ele precisa ter, em ordem:

1. Versão mínima do CMake e o nome do projeto, declarando C++ como linguagem.
2. Padrão C++17 obrigatório (procura por CMAKE\_CXX\_STANDARD e CMAKE\_CXX\_STANDARD\_REQUIRED).
3. Incluir o módulo FetchContent.
4. Desligar os exemplos e jogos do raylib pra não compilar coisa à toa (BUILD\_EXAMPLES e BUILD\_GAMES como OFF).
5. FetchContent\_Declare apontando pro repositório do raylib com GIT\_TAG 6.2, e depois FetchContent\_MakeAvailable.
6. add\_executable com seus .cpp.
7. target\_link\_libraries ligando seu executável ao raylib.
8. Ligar os warnings do compilador no seu alvo (-Wall -Wextra) com target\_compile\_options. Vale ouro pra quem está aprendendo.
9. Copiar a pasta assets pra perto do executável, pra o jogo achar os .wav. Pesquisa file(COPY ...) ou add\_custom\_command com copy\_directory.

**Compilando e rodando**

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/pong
```

A primeira compilação demora porque baixa e compila o raylib. Daí pra frente só recompila o que você mudou.

Referências desta etapa: [tutorial oficial do CMake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html), [doc do FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html), [wiki do raylib sobre CMake](https://github.com/raysan5/raylib/wiki/Working-with-CMake).

## Etapas do jogo

Oito etapas, cada uma termina com algo rodando na tela. Os nomes de função abaixo são da API do raylib; confere a assinatura exata no [cheatsheet da v6.2](https://www.raylib.com/cheatsheet/cheatsheet.html) antes de usar.

### Etapa 0: janela abrindo

**Objetivo:** uma janela 800x450 com fundo escuro e um texto escrito "pong".

**Funções:** InitWindow, SetTargetFPS, WindowShouldClose, BeginDrawing, ClearBackground, DrawText, EndDrawing, CloseWindow.

**C++ que você pratica:** constantes com constexpr pra largura e altura da tela.

```text
abrir janela(LARGURA, ALTURA, "Pong")
travar em 60 fps

enquanto a janela não pediu pra fechar:
    começar desenho
    limpar tela com cor de fundo
    desenhar texto "pong" no meio
    terminar desenho

fechar janela
```

**Pronto quando:** a janela abre, mostra o texto e fecha no X ou no ESC.

### Etapa 1: raquetes que se mexem

**Objetivo:** duas raquetes nas laterais. W e S movem a esquerda, setas pra cima e pra baixo movem a direita. Nenhuma sai da tela.

**Funções:** IsKeyDown, GetFrameTime, DrawRectangleRec. Tipo Rectangle (x, y, width, height).

**C++ que você pratica:** struct Paddle com um Rectangle, uma velocidade e os dois controles (tecla de subir e de descer). Funções-membro update e draw.

**Conceito importante:** delta time. GetFrameTime devolve quantos segundos o último frame levou. Multiplicando a velocidade por ele, o movimento fica em pixels por segundo e não depende do fps da máquina.

```text
para cada raquete, a cada frame:
    dt = tempo do último frame
    se tecla_subir pressionada: y = y - velocidade * dt
    se tecla_descer pressionada: y = y + velocidade * dt
    limitar y entre 0 e (ALTURA - altura_da_raquete)
```

Dica: o C++17 tem std::clamp no header algorithm. Procura no cppreference.

**Pronto quando:** as duas raquetes andam ao mesmo tempo, na mesma velocidade, e param nas bordas.

### Etapa 2: bola quicando

**Objetivo:** uma bola que sai do centro e quica no teto e no chão. Por enquanto ela atravessa as raquetes e some pelas laterais.

**Funções:** DrawCircleV. Tipo Vector2 (x, y).

**C++ que você pratica:** struct Ball com posição, velocidade (ambas Vector2) e raio.

```text
a cada frame:
    posição = posição + velocidade * dt

    se (posição.y - raio) < 0:
        posição.y = raio
        velocidade.y = -velocidade.y
    se (posição.y + raio) > ALTURA:
        posição.y = ALTURA - raio
        velocidade.y = -velocidade.y
```

Repara que a posição é corrigida antes de inverter a velocidade. Sem isso a bola pode ficar presa na parede, invertendo a direção todo frame.

**Pronto quando:** a bola faz zigue-zague vertical sem grudar nas bordas.

### Etapa 3: colisão com as raquetes

**Objetivo:** a bola rebate nas raquetes. O ângulo de saída depende de onde ela bateu, e a velocidade cresce um pouco a cada rebatida.

**Funções:** CheckCollisionCircleRec.

**C++ que você pratica:** uma função livre que recebe a bola por referência e a raquete por referência constante.

```text
se a bola colidiu com a raquete E a bola está indo na direção dela:
    centro_raquete = raquete.y + raquete.altura / 2
    offset = (bola.y - centro_raquete) / (raquete.altura / 2)
        // offset vai de -1 (bateu no topo) a 1 (bateu embaixo)

    velocidade.x = -velocidade.x * FATOR_ACELERACAO   // ex: 1.05
    velocidade.y = offset * VELOCIDADE_Y_MAXIMA

    empurrar a bola pra fora da raquete no eixo x
```

A checagem "está indo na direção dela" é o que evita o bug clássico da bola tremendo dentro da raquete. Pra esquerda, bola indo pra esquerda é velocidade.x menor que zero.

**Pronto quando:** batendo na ponta da raquete a bola sai inclinada, batendo no meio sai quase reta, e ela nunca fica presa.

### Etapa 4: placar, saque e organização do código

**Objetivo:** bola que passa pela lateral dá ponto pro outro lado, volta pro centro e é sacada numa direção aleatória. Placar desenhado no topo, centralizado em cada metade. Linha tracejada no meio da quadra.

**Funções:** GetRandomValue, MeasureText, DrawText, DrawLineEx (ou vários DrawRectangle pequenos pra fazer o tracejado).

**C++ que você pratica:** agora é a hora de quebrar em arquivos. Uma classe Game que guarda as duas raquetes, a bola e o placar, com update e draw. Paddle e Ball cada um com seu .hpp e .cpp. Atualiza o add\_executable no CMakeLists.

```text
se bola.x + raio < 0:      ponto pro jogador da direita, sacar(pra direita)
se bola.x - raio > LARGURA: ponto pro jogador da esquerda, sacar(pra esquerda)

sacar(direção):
    bola volta pro centro
    velocidade.x = VELOCIDADE_INICIAL * direção
    velocidade.y = valor aleatório entre -VEL_Y e VEL_Y

centralizar texto:
    largura_texto = medir(texto, tamanho_fonte)
    x = centro_da_metade - largura_texto / 2
```

Dica: pra desenhar o placar você precisa transformar int em texto. std::to\_string resolve; o raylib também tem TextFormat, que funciona no estilo printf.

**Pronto quando:** dá pra jogar uma partida inteira de 2 jogadores contando pontos.

### Etapa 5: jogador contra a CPU

**Objetivo:** a raquete da direita pode ser controlada pela máquina. Ela tem que ser vencível.

**C++ que você pratica:** como a raquete decide se mexer? Opção simples: um bool isCpu na Paddle. Opção mais C++: separar o "controle" da raquete (teclado ou CPU) e passar pra ela. Tenta a simples primeiro.

```text
CPU, a cada frame:
    se a bola está vindo na direção dela:
        alvo = bola.y
    senão:
        alvo = centro da tela   // volta devagar pro meio

    diferença = alvo - centro_da_raquete
    se |diferença| > ZONA_MORTA:
        mover na direção do alvo com VELOCIDADE_CPU * dt
```

O que deixa a CPU vencível: VELOCIDADE\_CPU um pouco menor que a velocidade máxima da bola no eixo y, e a zona morta. Brinca com esses dois valores até ficar divertido. Se quiser níveis de dificuldade, são só conjuntos diferentes desses números.

**Pronto quando:** você ganha às vezes e perde às vezes.

### Etapa 6: som

**Objetivo:** três sons. Bola na raquete, bola na parede e ponto marcado.

**Funções:** InitAudioDevice, LoadSound, PlaySound, UnloadSound, CloseAudioDevice. Opcional: SetSoundPitch pra variar um pouco o tom a cada rebatida.

**Gerando os sons:** abre o rFXGen, usa os presets (o de "Blip" ou "Coin" funciona bem pra raquete), ajusta e exporta como .wav pra pasta assets.

**C++ que você pratica:** RAII. Uma classe que carrega os sons no construtor e descarrega no destrutor. Cuidado com a ordem: o áudio precisa estar iniciado antes de carregar qualquer som e só pode ser fechado depois que todos foram descarregados.

```text
no início:
    iniciar dispositivo de áudio
    carregar paddle.wav, wall.wav, score.wav

onde a bola bate na raquete:  tocar som da raquete
onde a bola bate na parede:   tocar som da parede
onde alguém pontua:           tocar som de ponto

no fim (ordem inversa do início):
    descarregar os três sons
    fechar dispositivo de áudio
```

**Pronto quando:** cada evento tem seu som e o terminal não mostra aviso de arquivo não encontrado. O raylib loga no terminal tudo que carrega, então fica de olho nele.

### Etapa 7: menu, pausa e fim de jogo

**Objetivo:** o jogo abre num menu onde você escolhe 1 jogador ou 2 jogadores. Durante a partida, P pausa e despausa. Quem fizer 7 pontos primeiro vence, aparece a tela de fim e Enter volta pro menu.

**Funções:** IsKeyPressed (dispara uma vez por toque, diferente de IsKeyDown), SetExitKey.

**C++ que você pratica:** enum class GameState com Menu, Playing, Paused e GameOver. Um switch no update e outro no draw.

```text
update, conforme o estado:
    Menu:     tecla 1 -> modo CPU, resetar partida, ir pra Playing
              tecla 2 -> modo 2 jogadores, resetar partida, ir pra Playing
    Playing:  atualizar raquetes e bola
              se P pressionado -> Paused
              se alguém chegou a PONTOS_PRA_VENCER -> GameOver
    Paused:   se P pressionado -> Playing   (nada mais se mexe)
    GameOver: se Enter pressionado -> Menu

draw, conforme o estado:
    Menu:     título e opções
    Playing:  quadra, raquetes, bola, placar
    Paused:   tudo do Playing + "PAUSADO" por cima
    GameOver: quem venceu + "Enter pra voltar"
```

&#91;embedded content: estados do jogo · 4 estados, 5 transições\]

Só o estado Jogando atualiza raquetes e bola; os outros três só esperam uma tecla.

Dica: por padrão ESC fecha a janela. Se quiser que ESC volte pro menu, desliga esse comportamento com SetExitKey e trata a tecla você mesmo.

**Pronto quando:** dá pra jogar várias partidas seguidas sem fechar o programa, nos dois modos.

## Documentação pra consultar

O cheatsheet do raylib resolve a maior parte das dúvidas; o resto fica com cppreference e os exemplos oficiais.

| Fonte | Quando abrir |
| --- | --- |
| [raylib cheatsheet v6.2](https://www.raylib.com/cheatsheet/cheatsheet.html) | Sempre. Todas as funções com assinatura e uma linha de descrição. Tem versão em PDF pra deixar aberta do lado |
| [Exemplos oficiais do raylib](https://www.raylib.com/examples.html) | Quando quiser ver uma função em uso. Os de input de teclado, colisão de formas e carregamento de som cobrem esse projeto. Leia, feche e escreva o seu |
| [Notas de versão do raylib 6.2](https://github.com/raysan5/raylib/releases/tag/6.2) | Se algum tutorial antigo usar função com nome diferente |
| [Wiki: raylib com C++](https://github.com/raysan5/raylib/wiki/Using-raylib-with-Cpp) | Pegadinhas de usar a API em C dentro de C++ |
| [cppreference](https://en.cppreference.com/) | std::clamp, std::to\_string, enum class, construtor e destrutor |
| [learncpp.com](https://www.learncpp.com/) | Explicação didática de classes, referências, headers e RAII |
| [Game Programming Patterns: Game Loop e State](https://gameprogrammingpatterns.com/contents.html) | Teoria por trás do loop e dos estados do jogo. Gratuito online |
| [VS Code: C++ no Linux](https://code.visualstudio.com/docs/cpp/config-linux) | Configurar o debug com gdb pra colocar breakpoint na colisão |

Uma regra pra não se sabotar: tutoriais de "Pong em raylib" no YouTube só depois de terminar. Antes disso, eles são código pronto com outra cara.

## Checklist e desafios extras

Um commit no git por etapa concluída deixa fácil voltar quando algo quebrar.

- [ ] Ambiente instalado e cmake --version funcionando
- [ ] Etapa 0: janela abrindo
- [ ] Etapa 1: raquetes se mexendo dentro da tela
- [ ] Etapa 2: bola quicando no teto e no chão
- [ ] Etapa 3: colisão com ângulo e aceleração
- [ ] Etapa 4: placar, saque e código separado em arquivos
- [ ] Etapa 5: CPU vencível
- [ ] Etapa 6: três sons tocando
- [ ] Etapa 7: menu, pausa e fim de jogo

**Se sobrar domingo**

1. **Bola atravessando a raquete em alta velocidade.** Quando a bola anda mais que a largura da raquete num frame, a colisão falha. Pesquisa "fixed timestep" e o artigo Fix Your Timestep, do Glenn Fiedler.
2. **Controle.** Suporte a gamepad com IsGamepadAvailable e as funções de botão e eixo do cheatsheet.
3. **Juice.** Tremida de tela no ponto, partículas na rebatida, rastro na bola. Pequeno no código, grande na sensação.
4. **Janela redimensionável.** Desenhar numa RenderTexture de resolução fixa e escalar pra janela, mantendo a proporção.
5. **Build de release.** Compilar com -DCMAKE\_BUILD\_TYPE=Release e mandar o binário pra alguém testar.
6. **Versão web.** O raylib compila pra navegador com Emscripten. A [wiki tem o passo a passo](<https://github.com/raysan5/raylib/wiki/Working-for-Web-(HTML5)>).
