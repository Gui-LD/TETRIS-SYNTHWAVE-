# 🎮 SynthTris *Entre no ritmo neon e descubra até onde você consegue chegar.*

**Um clássico atemporal em uma viagem neon pelos anos 80.**

SynthTris é um jogo de Tetris com estética **Synthwave / Retrowave**, inspirado na atmosfera visual e sonora dos anos 80. Combine estratégia, reflexos e precisão para empilhar peças, completar linhas e alcançar a maior pontuação possível.

Com um cenário de pôr do sol retrô, estrelas, grades neon e música eletrônica procedural, SynthTris transforma o clássico quebra-cabeça em uma experiência arcade estilizada.

## ✨ Funcionalidades

- **Tetris clássico:** tabuleiro de 10 × 20 células e as sete peças tradicionais.
- **Visual Synthwave:** cenário com sol retrô, estrelas, horizonte neon e grade em perspectiva.
- **Peças coloridas:** cada peça possui sua própria identidade visual e efeitos luminosos.
- **Sistema Hold:** reserve uma peça para utilizá-la posteriormente.
- **Próximas peças:** visualize as três peças seguintes.
- **Ghost Piece:** veja onde a peça atual irá aterrissar.
- **Wall Kick:** ajuste automático da posição durante rotações para evitar colisões.
- **Sistema de níveis:** a cada 10 linhas eliminadas, a velocidade aumenta.
- **Sistema de combos:** receba pontos adicionais por eliminações consecutivas.
- **Efeitos especiais:** partículas, animações, textos flutuantes e tremor de tela.
- **Áudio procedural:** efeitos sonoros e trilha Synthwave gerados utilizando Web Audio API.
- **Recorde local:** sua melhor pontuação fica salva no navegador.
- **Controles adaptáveis:** suporte a teclado e dispositivos com tela sensível ao toque.
- **Pausa automática:** o jogo pausa quando a página perde visibilidade.

## 🕹️ Controles

| Tecla | Ação |
|---|---|
| ← / → | Mover a peça |
| ↓ | Descer a peça |
| ↑ / X | Girar no sentido horário |
| Z | Girar no sentido anti-horário |
| Espaço | Queda instantânea |
| C / Shift | Reservar ou trocar peça (Hold) |
| P / Esc | Pausar ou continuar |
| M | Alternar som |
| Enter | Iniciar, reiniciar ou continuar |

Em dispositivos móveis, controles virtuais são disponibilizados automaticamente.

## 🏆 Pontuação

Os pontos são concedidos conforme a quantidade de linhas eliminadas simultaneamente.

| Linhas | Pontos-base |
|---|---:|
| 1 linha (Single) | 100 |
| 2 linhas (Double) | 300 |
| 3 linhas (Triple) | 500 |
| 4 linhas (Tetris) | 800 |

A pontuação das linhas é multiplicada pelo nível atual.

Outras formas de pontuação:
- Descida manual: +1 ponto por célula.
- Queda instantânea: +2 pontos por célula percorrida.
- Combos: bônus progressivos por eliminações consecutivas.

## 📈 Progressão

A cada 10 linhas eliminadas, o jogador avança um nível.

Conforme o nível aumenta, a gravidade acelera e as peças descem mais rapidamente, exigindo reflexos e planejamento cada vez melhores.

## 🚀 Como jogar

O SynthTris funciona diretamente no navegador, sem necessidade de instalação ou dependências externas de JavaScript.

1. Baixe ou clone o projeto.
2. Abra o arquivo `index.html` em um navegador moderno.
3. Clique em **INICIAR**.
4. Empilhe as peças, complete linhas e tente bater seu recorde!

O jogo utiliza Google Fonts para carregar sua tipografia principal. Uma conexão com a internet é necessária para carregar essa fonte externa; o restante da implementação está no próprio arquivo HTML.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura do jogo.
- **CSS3:** interface, responsividade, animações e efeitos visuais.
- **JavaScript:** lógica, física, movimentação, pontuação e gerenciamento de estados.
- **Canvas API:** renderização do tabuleiro, peças e efeitos visuais.
- **Web Audio API:** geração procedural de música e efeitos sonoros.
- **LocalStorage:** armazenamento do recorde.

## 🎨 Identidade visual

O projeto utiliza uma paleta inspirada na estética Synthwave:

- Rosa neon: `#ff2a6d`
- Ciano: `#05d9e8`
- Violeta: `#b967ff`
- Amarelo: `#ffd23f`
- Fundo espacial: `#0b0221`

A interface utiliza a fonte Orbitron para reforçar sua identidade futurista e retrô.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

**Empilhe. Gire. Limpe.**
