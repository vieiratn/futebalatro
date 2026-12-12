# ⚽ FUTEBALATRO

**Deckbuilder Roguelike de Futebol** inspirado em *Balatro*, construído como uma aplicação web **100% autocontida em arquivo único (`futebalatro.html`)** — sem dependências externas, sem servidor e pronta para rodar offline direto no navegador.

Monte jogadas combinando **Posições** e **Características** de craques históricos em pixel art, supere 20 partidas distribuídas em **5 campeonatos** (da Série B ao Mundial de Clubes), acumule **Taças com bônus permanentes**, curta **6 trilhas sonoras dinâmicas** e avance para o modo infinito **Olimpo**.

---

## 🎮 Como Jogar

1. Abra o arquivo `futebalatro.html` em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
2. No menu inicial, clique em **⚽ Nova Temporada**.
3. Em cada partida, você começa com **5 cartas na mão**, **4 Jogadas** e **3 Substituições** (salvo modificadores de Chefes ou bônus de Taças).
4. Selecione de **1 a 5 jogadores** para formar combos e clique em **⚽ JOGAR MÃO**.
5. Cada jogada pontua seguindo a fórmula:

```text
Pontuação da Jogada = (PTS Base da Jogada + PTS das Cartas + Bônus) × (MULT Base + Bônus) × Multiplicadores (×MULT)
```

6. Atinja a meta de pontos da partida antes de esgotar suas Jogadas para avançar ao **Mercado da Bola** e fortalecer o elenco para o próximo confronto.

---

## 🏆 Campanha (20 Jogos) & Modo Infinito (Olimpo)

A campanha principal segue o formato **3 jogos classificatórios + 1 Chefe temático** por campeonato:

| # | Campeonato | Jogos | Metas de Pontos | Chefe & Modificador |
| :-: | :--- | :-: | :--- | :--- |
| **1** | **Brasileirão — Série B** | 1–4 | `180` → `520` | **Gramado Encharcado:** cartas de *Velocidade* rendem metade dos PTS |
| **2** | **Brasileirão — Série A** | 5–8 | `720` → `1.650` | **Caldeirão Lotado:** apenas `2` Substituições disponíveis na partida |
| **3** | **Copa do Brasil** | 9–12 | `2.100` → `4.400` | **Retranca de Copa:** jogadas com menos de 4 cartas têm o MULT reduzido pela metade |
| **4** | **Libertadores da América** | 13–16 | `5.600` → `12.500` | **Altitude & Catimba:** apenas `3` Jogadas disponíveis e risco de lesão sobe para `30%` |
| **5** | **Mundial de Clubes** | 17–20 | `16.000` → `38.000` | **Marcação Cerrada:** apenas `3` Jogadas e a 1ª carta pontuada de cada jogada é anulada (`0 PTS`) |
| **∞** | **Modo Olimpo (Infinito)** | 21+ | Escala exponencial (`×1,35`/jogo e `×1,22` extra no Chefe) | Ciclos contínuos de `3 jogos + 1 Chefe` rotacionando os 5 desafios |

---

## 🥇 Galeria de Taças (Bônus Permanentes Cumulativos)

Ao derrotar o Chefe de cada campeonato, a taça correspondente acende na galeria logo abaixo do logotipo no HUD e concede um **bônus permanente acumulável** para o restante da temporada (incluindo o Modo Olimpo):

| Taça | Título | Bônus Permanente |
| :--- | :--- | :--- |
| **Taça da Série B** | *Casca de Acesso* | **+15 PTS** em toda jogada pontuada |
| **Taça da Série A** | *Hegemonia Nacional* | **+1 Substituição** no início de toda partida |
| **Taça da Copa do Brasil** | *Sangue Frio* | **+2 MULT** em toda jogada pontuada |
| **Taça da Libertadores** | *Mística Continental* | **-5% na chance de lesão** por carta e **+R$ 1** fixo por vitória |
| **Taça do Mundial de Clubes** | *Topo do Mundo* | **×1,15 MULT** final em toda jogada pontuada |

---

## 📋 Livro de Jogadas (Combos)

O elenco inicial possui **32 jogadores** divididos em **4 Posições** (`GOL`, `DEF`, `MEI`, `ATA`) e **4 Características** (`Ginga`, `Raça`, `Precisão`, `Velocidade`):

| Jogada | Condição | Base (`PTS × MULT`) | Upgrade / Nível |
| :--- | :--- | :-: | :-: |
| **Seleção dos Sonhos** | 5 cartas com todas as 4 posições + 4+ do mesmo estilo ou os 4 estilos | `95 × 9` | `+30 PTS / +3 MULT` |
| **Carrossel Brasileiro** | 5 cartas com a mesma Característica | `60 × 6` | `+25 PTS / +2 MULT` |
| **Esquema Tático Total** | 4 ou 5 cartas cobrindo `GOL + DEF + MEI + ATA` | `50 × 5` | `+20 PTS / +2 MULT` |
| **Casa Cheia (3 + 2)** | 3 cartas de uma Posição + 2 cartas de outra Posição | `45 × 5` | `+20 PTS / +2 MULT` |
| **Quadrado Mágico** | 4 cartas da mesma Característica ou mesma Posição | `40 × 4` | `+18 PTS / +2 MULT` |
| **Trio de Ferro** | 3 cartas da mesma Posição ou mesma Característica | `30 × 3` | `+15 PTS / +2 MULT` |
| **Contra-Ataque Letal** | Linha completa com pelo menos `1 DEF + 1 MEI + 1 ATA` | `26 × 3` | `+14 PTS / +1 MULT` |
| **Tabela Dupla** | Dois pares de Posições iguais (ex.: `2 DEF + 2 ATA`) | `22 × 2` | `+12 PTS / +1 MULT` |
| **Dupla Entrosada** | 2 cartas da mesma Posição ou mesma Característica | `15 × 2` | `+10 PTS / +1 MULT` |
| **Jogada Individual** | Qualquer carta avulsa (pontua a carta de maior PTS) | `8 × 1` | `+8 PTS / +1 MULT` |

### Melhorias Especiais nas Cartas
- **Craque (Foil):** `+30 PTS` ao pontuar.
- **Ídolo (Holo):** `+5 MULT` ao pontuar.
- **Lenda (Polychrome):** `×1,5 MULT` ao pontuar.

---

## 🛒 Mercado da Bola & Pacotes

Entre as partidas, você recebe premiação fixa, bônus por jogadas sobrando (até `R$ 2`), rendimento sobre o caixa (até `R$ 4`) e bônus de Coringas/Taças para investir em pacotes:

- **Pacote Banco Técnico (`R$ 6`)** — Abre 2 opções e permite escolher 1 Coringa/Relíquia (limite de 5 no Banco).
- **Pacote Treino Tático (`R$ 5`)** — Abre 3 opções e permite subir o nível permanente de 1 Jogada.
- **Pacote Reforços (`R$ 5`)** — Abre 3 opções e permite contratar 1 novo jogador especial (Craque, Ídolo ou Lenda) para o elenco.
- **Atualizar Vitrine (`R$ 5`)** — Renova os pacotes disponíveis no Mercado.
- **Pular Pacote** — Dispensa as opções abertas sem alterar o elenco.

### Probabilidades de Raridade por Divisão
- **Série B & Série A:** `72% Comum` / `23% Raro` / `5% Épico`
- **Copa do Brasil & Libertadores:** `64% Comum` / `28% Raro` / `8% Épico`
- **Mundial & Olimpo:** `54% Comum` / `34% Raro` / `12% Épico`

---

## 🧠 Banco Técnico & Relíquias (Coringas)

Você pode equipar até **5 Coringas** simultâneos (e vendê-los a qualquer momento para liberar espaço e fazer caixa):

- **Telê Santana:** `+4 MULT` por cada carta de *Ginga* pontuada.
- **Retranca do Tite:** `+40 PTS` se a jogada tiver pelo menos um `GOL` ou `DEF`.
- **Místico 13:** `+13 MULT` se a jogada tiver exatamente 3 ou 5 cartas.
- **Camisa 10 Clássico:** `+5 MULT` por cada `MEI` pontuado.
- **Chuteira de Ouro:** `+5 MULT` por cada `ATA` pontuado.
- **Luvas Abençoadas:** `×1,5 MULT` se um `GOL` pontuar na jogada.
- **Fiel Caldeirão:** `×2 MULT` na última Jogada da partida.
- **Raça Alvinegra:** `+4 MULT` por cada carta de *Raça* pontuada.
- **Mestre da Falta:** `+30 PTS` por cada carta de *Precisão* pontuada.
- **Ponta-Lança:** `+25 PTS` e `+3 MULT` por cada carta de *Velocidade*.
- **VAR Amigo:** `+55 PTS` fixos em toda jogada.
- **Olheiro da Base:** `+R$ 2` extras ao vencer cada partida e `+15 PTS` por jogada.
- **Dr. Gelol:** reduz pela metade a chance de lesão, cura 1 lesionado ao vencer e dá `+20 PTS` por jogada.

---

## 🩹 Sistema de Lesões & Departamento Médico

- Cada carta saudável jogada tem chance de sentir lesão (`18%` normal, `24%` em Chefes e `30%` na Altitude da Libertadores — reduzida em `5%` com a Taça da Libertadores e cortada pela metade com o **Dr. Gelol**; máximo de 1 lesão por jogada).
- Jogadores lesionados entram em campo valendo **`0 PTS`** até serem recuperados.
- Formas de cura: usar **🔁 Substituir** na carta lesionada, contar com o **Dr. Gelol** após vitórias ou acionar o **Departamento Médico** no Mercado da Bola (`R$ 2` na Série B/A, `R$ 3` na Copa/Libertadores e `R$ 4` no Mundial/Olimpo).

---

## 🎵 Trilha Sonora Dinâmica, Controles & Recursos Técnicos

- **6 Trilhas Dinâmicas por Campeonato (Crossfade Automático):**
  - **Menu Inicial & Série B:** samba-groove leve de abertura.
  - **Brasileirão — Série A:** samba-funk vibrante de transmissão da elite.
  - **Copa do Brasil:** batucada tensa e cordas dramáticas de mata-mata.
  - **Libertadores:** bombos sul-americanos e metais heroicos de noite continental.
  - **Mundial de Clubes:** tema internacional eletrônico-orquestral de grande final.
  - **Modo Olimpo:** trilha orquestral-synthwave épica de alta energia.
- **Mixagem Padrão:** Trilha em **25%** e SFX em **65%** (normalizadas em `-16 LUFS`, com mixer sincronizado entre o menu inicial e o botão `⚙`, além de efeito retrô **CRT** opcional).
- **Atalhos de Teclado:**
  - `1` a `5` — Seleciona/desmarca a carta correspondente na mão.
  - `Enter` ou `Espaço` — Joga a mão selecionada.
  - `D` — Substitui as cartas selecionadas.
  - `M` — Liga/desliga os efeitos sonoros.
  - `Esc` — Fecha modais informativos abertos.
- **Navegação Completa:** botão **🏠 Menu Inicial** disponível tanto no menu de configurações (`⚙`) quanto na tela de fim de jogo (Game Over / Vitória).
- **Arquitetura:** HTML5, CSS3, Canvas 2D (gramado com proporções FIFA, pixel art procedural 16×16 e celebrações de gol) e JavaScript puro embutidos em um único arquivo offline (`futebalatro.html`).

---

## 👤 Créditos

Feito por [vieiratn](https://github.com/vieiratn) com ajuda do Google Gemini.
