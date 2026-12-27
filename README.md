# Duelo em Lua

Jogo local para duas pessoas no mesmo teclado, desenvolvido em **Lua** com o framework **LÖVE**. Cada jogador protege um lado da tela. Quando a bola passa pela raquete, o jogador perde uma das cinco vidas.

## Controles

| Ação | Teclas |
| :--- | :--- |
| Mover a raquete esquerda | `W` e `S` |
| Mover a raquete direita | `↑` e `↓` |
| Reposicionar a bola e as raquetes | `R` |

Depois de perder uma vida, pressione **R** para voltar a jogar. Quando as vidas de um jogador acabam, o adversário ganha uma vitória no placar e os dois recuperam as cinco vidas.

## Como jogar

Instale o [LÖVE](https://love2d.org/) e abra a pasta que contém `main.lua` com o aplicativo. Se o comando `love` estiver no PATH, execute na raiz do projeto:

~~~sh
love .
~~~

## Como o código funciona

- [main.lua](./main.lua) inicializa a partida, atualiza o estado e desenha as raquetes, a bola, os corações e o placar.
- [playersMovement.lua](./playersMovement.lua) lê o teclado e calcula o deslocamento com o tempo decorrido entre quadros (`dt`).
- [endCheck.lua](./endCheck.lua) detecta colisões com as raquetes e desconta uma vida quando a bola cruza a lateral.
- [hotLoad.lua](./hotLoad.lua) reinicia o jogo durante o desenvolvimento quando detecta uma alteração em `main.lua`.
