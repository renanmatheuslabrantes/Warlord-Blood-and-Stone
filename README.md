# Warlord: Blood and Stone

Jogo isométrico frenético de sobrevivência em arena, feito para testar a
linguagem [Blood](https://github.com/anomalyco/blood), da Anomaly, licença
MIT e ainda em pré-alfa.

Sobreviva às ondas de inimigos numa arena cercada por tochas. São 6 tipos
de inimigo, com chefe a cada 5 ondas, ataque em arco com crítico e
empurrão, dash com invulnerabilidade, nova de área, poções, loot que voa
para você, XP, nível, arma que sobe de tier e combo.

![Tela inicial do Warlord: Blood and Stone](docs/captura.png)

## Mecânicas da build

Inspiradas em jogos de sobrevivência em arena e de bonk pesado, sem copiar
arte ou assets de nenhum deles:

- Armas automáticas: lâminas orbitais girando ao seu redor e arco que mira
  sozinho no inimigo mais perto.
- Gemas de XP: inimigos mortos deixam gemas, com ímã que puxa as gemas
  para você.
- Cartas de melhoria: ao subir o nível da build, escolha 1 entre 3 cartas,
  como mais lâminas, bonk maior, ímã mais forte ou coração de pedra.
- Baús de elite: brutos e chefes podem deixar um baú com ouro, poção e cura.
- Bonk pesado: pancada automática em área com empurrão forte nos inimigos.
- Dash encadeado: atravessar inimigos no dash pode devolver o dash na hora.
- Moedas e loja rápida: entre uma onda e outra, gaste o ouro em cura, poção
  ou dano.

## Jogar no navegador

A versão de navegador fica no GitHub Pages deste repositório. É só abrir
o link do site publicado e jogar, no computador ou no celular, sem
instalar nada.

## Controles no computador

- WASD ou setas: mover
- Mouse: mirar
- Clique esquerdo segurado: atacar
- Shift ou botão direito do mouse: dash
- Espaço: nova de área
- Q: usar poção
- 1, 2 ou 3: escolher carta ou comprar na loja
- M: silenciar ou voltar o som
- R: renascer depois de morrer

## Controles no celular

- Joystick virtual no canto esquerdo: mover
- Botão ATACAR segurado: atacar na direção do joystick
- Botão DASH: dash
- Botão NOVA: nova de área
- Botão POÇÃO: usar poção
- Toque nas cartas e na loja: escolher e comprar
- Toque na tela: começar e renascer

## Como funciona

A simulação principal do jogo roda em Blood compilada para WebAssembly. O
arquivo `jogo.wasm`, com cerca de 19 KB, cuida de movimento, inimigos,
ondas, chefe, dano, loot, XP e combo. O `index.html` manda os comandos do
jogador, desenha a arena em canvas, toca os sons sintetizados e cuida da
camada de build: armas automáticas, gemas, cartas, baús, bonk, dash
encadeado e loja.

## Rodar local

O jogo precisa ser servido por HTTP, porque abrir o arquivo direto no
navegador bloqueia o carregamento do WebAssembly. Na pasta do projeto:

```
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador.

## Código-fonte

- `index.html`: apresentação, desenho, som, controles de computador e
  celular e mecânicas da build.
- `jogo.wasm`: simulação compilada, pronta para o navegador.
- `sangue/main.blood`: a simulação principal em Blood.
- `sangue/package.blood`: descrição do pacote Blood.
- `docs/captura.png`: captura da tela inicial.

Para recompilar a simulação, com a ferramenta da Blood instalada, rode
dentro da pasta `sangue/`:

```
blood build --release --target wasm32-unknown-unknown --emit cdylib -o ../jogo.wasm
```

Para testar o código Blood:

```
blood test
```

## Aviso sobre a Blood

A Blood é uma linguagem nova, em pré-alfa, e muda com frequência sem
promessa de compatibilidade entre versões. Este jogo é um experimento
para conhecer a linguagem, não um projeto de produção.

Feito por Renan Matheus, da O Covil Games Studio.
