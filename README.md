# Bloco Honesto

Puzzle de blocos 8×8 para Android, offline, sem anúncios e sem compras com dinheiro real. A bandeja de peças é conferida contra o tabuleiro antes de ser entregue: o jogo só termina quando a sua jogada quebra a solução — nunca porque o sorteio mandou três peças impossíveis.

**Android 7+ · Kotlin · offline-first · código-fonte fechado**

[**Baixar o APK mais recente**](https://github.com/wesleyaviz873-lab/bloco-honesto/releases/latest) · [Política de privacidade](https://rebeek.com/bloco-honesto/privacidade)

> Este é o repositório público de apresentação do projeto. O código-fonte é proprietário e fica em um repositório privado; aqui estão o README, as capturas reais e o APK assinado para instalação direta.

| Início | Clássico | Partida |
|---|---|---|
| ![Tela inicial](docs/screenshots/01-inicio.jpg) | ![Hub do Clássico](docs/screenshots/02-classico.jpg) | ![Partida em andamento](docs/screenshots/03-partida.jpg) |
| **Modo Extremo** | **Configurações e registro** | |
| ![Hub do Modo Extremo](docs/screenshots/04-extremo.jpg) | ![Privacidade e registro de partidas](docs/screenshots/05-registro.jpg) | |

## Sobre o jogo

Bloco Honesto é um puzzle de encaixe no tabuleiro 8×8 com 33 formas fixas. Você recebe três peças por vez e precisa encaixar todas para receber a próxima bandeja. Linhas e colunas completas são limpas e rendem pontos extras, com bônus para limpezas em sequência.

O jogo nasceu de uma regra simples: **nada de azar disfarçado de dificuldade**. O sorteio continua sendo aleatório na origem, mas nenhuma bandeja é entregue se ela não puder ser resolvida — e cada partida guarda um registro local que mostra a solução conferida e a jogada exata que encerrou o jogo, quando houver.

### O que ele tem

- **Clássico** — modo puro, sem poderes, com recordes do dia, da semana e de todos os tempos.
- **Modo Extremo** — poderes em blocos (Girar, Moldar, Quebra, Bomba, Lâmina, Dica), bateria que funciona como tempo, moedas, níveis de 1 a 12, loja e vidas extras.
- **Sorteio inteligente e honesto** — 33 formas base, candidatas avaliadas pelo solver e resgate garantido quando o tabuleiro aperta.
- **Registro de partidas** — em Configurações, aba Privacidade, e na tela de fim de jogo: últimas bandejas, peças, solução conferida, cada jogada e o tabuleiro final.
- **Narração com dois comentaristas** — 540 falas oficiais embutidas (vozes Nassif e Betina, ElevenLabs), trilhas próprias, efeitos e aplausos nas boas jogadas.
- **Ranking e conta** — jogue offline como convidado; a conta convidada anônima participa do ranking. Login com Google é opcional e sincroniza progresso, perfil e conquistas do Play Games.
- **Acessibilidade de leitura** — interface em português, botões grandes, controle de som, música, vibração e narração separados.

## Sorteio honesto e inteligente

O ponto central do projeto é o sorteio. Ele funciona em três camadas:

1. **Candidatas** — a cada bandeja nova, o jogo sorteia até 8 combinações de 3 das 33 formas base, usando um gerador determinístico (`SplitMix64`). Em cerca de 30% das vezes prefere uma armadilha com uma peça errada; nas outras, uma armadilha de posição, em que a ordem ou o lugar da peça importa.
2. **Solver** — um bitboard 8×8 com busca em profundidade de profundidade 3 testa se as três peças cabem em alguma ordem, considerando as limpezas de linha e coluna entre elas.
3. **Resgate** — se as 8 primeiras candidatas não servirem, o jogo testa mais 32. Se ainda assim nenhuma fechar as três, procura qualquer sequência legal de três formas base e entrega essa. Só quando o próprio tabuleiro não aceita mais nenhuma sequência de três peças o jogo entrega a melhor tentativa e encerra.

O sorteio nunca consulta pontuação, cores, tempo, histórico ou compras. A mesma semente com as mesmas jogadas produz exatamente as mesmas bandejas.

O **registro de partidas** fecha o ciclo de transparência: para cada uma das últimas bandejas, ele mostra a solução concreta (peça, linha e coluna), a sua jogada e se as peças restantes continuavam resolvíveis. Se a partida terminou porque uma jogada quebrou a solução, ela aparece marcada no registro. O texto fica só no aparelho e pode ser compartilhado manualmente pelo botão Enviar.

## Como funciona por dentro

O app é escrito em Kotlin, com a interface desenhada no Canvas nativo do Android e sem engine de jogos. A lógica do jogo é isolada em classes puras, testáveis fora do Android: motor de regras, catálogo de formas, solver e gravador do registro.

```
+----------------------------- Android (Kotlin) ------------------------------+
|                                                                             |
|  GameEngine  --->  TraySolver (bitboard 8x8, DFS de profundidade 3)          |
|      |                    |                                                 |
|      |                    +---> certificado de solução e registro local      |
|      |                                                                      |
|      +--->  GameView (Canvas: tabuleiro, bandeja, animações, poderes)        |
|      +--->  SoundManager (vozes, trilhas, efeitos e vibração)               |
|      +--->  CloudClient (login opcional, ranking, nuvem)                    |
|                                   | HTTPS                                   |
+-----------------------------------|-----------------------------------------+
                                    v
                       API propria (Node.js + PostgreSQL)
                       login Google - ranking - nuvem - conta
```

- **App:** Kotlin, AndroidView/Canvas, SharedPreferences e arquivos privados, sem SDK de anúncios ou rastreamento.
- **Backend opcional:** API própria em Node.js + PostgreSQL para login Google, ranking mensal, ficha de jogador, save na nuvem e exclusão de conta. O jogo é 100% jogável offline como convidado; quem nunca faz login recebe uma conta convidada anônima para entrar no ranking.
- **Qualidade:** 192 testes unitários (0 falhas), lint release sem erros, 30 verificações de segurança no app e 53 verificações + 8 testes no backend.
- **Build:** `minSdk 24`, `targetSdk 36`, release assinado com minificação e R8.

## Download e instalação

1. Baixe o APK em [Releases](https://github.com/wesleyaviz873-lab/bloco-honesto/releases/latest).
2. No Android, permita a instalação de fontes desconhecidas para o gerenciador de arquivos ou navegador.
3. Abra o APK e instale. O aplicativo funciona offline como convidado.

O APK é assinado e tem cerca de 29 MB. A versão atual é **1.54 (versionCode 56)**. O jogo está em teste fechado na Google Play; o APK público aqui é a forma mais direta de conhecer o projeto.

## Privacidade e segurança

- Sem anúncios, sem SDKs de anúncios, sem rastreadores e sem compras com dinheiro real.
- Permissões declaradas: `VIBRATE` e `INTERNET`. A internet é usada apenas para login opcional, ranking, progresso na nuvem e abertura da política de privacidade.
- O convidado é anônimo: não pede e-mail, nome ou foto.
- O registro de partidas fica no aparelho, não é enviado a lugar nenhum e não é incluído em backup.
- O APK não embute o pacote de voz alternativo; as 540 falas oficiais são licenciadas via ElevenLabs.
- Política de privacidade: [rebeek.com/bloco-honesto/privacidade](https://rebeek.com/bloco-honesto/privacidade)

## Ficha técnica

| Item | Detalhe |
|---|---|
| Nome | Bloco Honesto |
| Pacote Android | `com.blocohonesto.game` |
| Versão | 1.54 (versionCode 56) |
| Plataforma | Android 7+ (API 24), target API 36 |
| Linguagem | Kotlin |
| Interface | Canvas nativo, sem engine de jogos |
| Backend | Node.js + PostgreSQL próprios (opcional) |
| Vozes | ElevenLabs, plano com licença comercial (Nassif e Betina) |
| Fontes | Baloo 2 e Fredoka (SIL Open Font License 1.1) |
| Licença | Proprietária — código-fonte fechado |

## Créditos e licença

Feito por **Wesley Aviz** — desenvolvedor em formação (ADS), Android/Kotlin, IA e automações. Mais projetos em [github.com/wesleyaviz873-lab](https://github.com/wesleyaviz873-lab).

Vozes geradas por IA via ElevenLabs (Nassif e Betina), licenciadas no plano comercial. Ícones de terceiros sob Apache License 2.0; fontes sob SIL Open Font License 1.1. O restante da arte, dos textos, das músicas e do código é de autoria própria.

**Licença do projeto:** proprietária, todos os direitos reservados. O código-fonte não é distribuído publicamente. O APK é disponibilizado gratuitamente para uso pessoal; não é permitido redistribuir, vender ou criar trabalhos derivados sem autorização por escrito. Componentes de terceiros permanecem sob suas próprias licenças.
