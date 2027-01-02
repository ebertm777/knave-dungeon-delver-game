# Regras do Knave Dungeon Delver

Versão 0.21.0. Este documento acompanha o jogo: toda mudança de regra, número ou carta entra aqui na mesma versão.

## 1. Objetivo

De 2 a 6 aventureiros exploram uma masmorra, uma sala por vez. Vence quem:

- **chegar primeiro ao nível da meta**, definida pelo modo; ou
- **for a última pessoa viva.**

O último nível só vem vencendo uma luta. Ouro, truques e fontes param um nível antes. Uma bênção pode passar da meta, mas ainda falta vencer uma luta. A vitória sobre Bletzanar (seção 10.4) também para um nível antes.

## 2. Modos

| Modo | Meta | Salas | Região mais funda | Névoa | Escuridão | Tempo, 4 jogadores |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Clássico | 10 | 35 (7 × 5) | Salas de entrada | não | rodada 12 | 15 a 30 min |
| Jornada até Umbra | 20 | 49 (7 × 7) | Umbra | sim | rodada 13 | 25 a 40 min |
| Jornada até Penumbra | 30 | 63 (7 × 9) | Penumbra | sim | rodada 17 | 25 a 45 min |
| Jornada até Abyssal | 50 | 81 (9 × 9) | Abyssal | sim | rodada 17 | 30 a 55 min |

Quem cria a sala escolhe o modo e pode trocá-lo até a partida começar. Os tempos vêm de simulações.

## 3. Começo da partida

- Cada pessoa escolhe um aventureiro, que traz a sua classe (seção 3.1). A mesa não repete aventureiro.
- Todos começam na entrada, no nível 1, sem ouro, com 2 de Força, 2 de Inteligência e 2 de Agilidade.
- Um D20 decide a ordem: o maior número começa.
- Cada pessoa recebe 4 cartas. Quem joga na segunda metade da ordem recebe 5.
- Toda mão inicial tem pelo menos 2 itens e 1 truque, e no máximo 1 monstro. Os itens são de espaços diferentes, e todos já podem ser vestidos.

### 3.1 Classes

Cada classe tem um **talento**, que vale sempre, e um **truque de ofício**, que você escolhe quando usar. Os status iniciais são iguais para todas.

| Classe | Aventureiro | Talento | Truque de ofício |
| :-- | :-- | :-- | :-- |
| 🔨 **Ferreira ou Ferreiro** | Brasa | A arma vestida vale +1 de Poder | **Reforjar**, na sua preparação: troca um item comum ou raro da mão por outro sorteado, diferente e da mesma raridade. Um comum tem 15% de chance de virar raro |
| 🗡️ **Ladra ou Ladrão** | Corva, Corvo | +1 de Fuga e +2 no dado contra armadilhas | **Mão leve**, na sua preparação: tira até 3 de ouro de alguém na mesma sala ou numa sala ligada por porta |
| 🌿 **Herborista** | Dona Urtiga, Seu Urtiga | +3 no dado contra maldições e papiros | **Chá suspeito**, na sua preparação: cura uma maldição de status, sua ou de alguém na mesma sala ou numa sala ligada por porta, ou dá +2 de Poder a você neste turno |
| 🛡️ **Cavaleira ou Cavaleiro** | Lady Lata, Sir Lata | As suas derrotas custam 1 nível a menos, com mínimo de 1 | **Juramento**, ajudando alguém, antes da luta: +2 de Poder. Se perderem, você não perde níveis |
| 🪕 **Barda ou Bardo** | Pipa, Pipo | Pode ajudar a até 3 salas de distância, em vez de 2 | **Refrão**, antes da luta de outra pessoa: +3 de Poder para um dos lados |
| 🍺 **Freira ou Monge** | Irmã Barril, Frei Barril | As suas bênçãos duram 1 turno a mais | **Gole de coragem**, logo depois de um D20 seu que falhou na fuga, numa armadilha ou contra uma maldição: rola de novo e fica com o melhor |

- Depois de usado, o truque volta em **3 turnos seus**. O Gole de coragem volta em **5**. Nas jornadas, a partir do nível 10, os dois prazos caem 1 turno.
- O truque não é carta: não entra no limite de cartas da luta, e a Trégua não o impede. Todos veem quando alguém usa.
- Como uma carta, o Juramento e o Refrão fazem todos decidirem de novo.
- Na Escuridão, o Refrão só funciona para quem está ajudando na luta.
- O Gole de coragem só é oferecido se rolar de novo puder mudar o resultado.
- Fantasmas não têm classe.

## 4. Status

| Status | Para que serve |
| :-- | :-- |
| **Poder** | Nível + itens + bônus. Decide as lutas |
| **Força** | Exigida por itens pesados |
| **Inteligência** | Exigida por itens mágicos. Limite da mão = 3 + Inteligência |
| **Agilidade** | Exigida por itens leves. Soma na Fuga e contra armadilhas |
| **Fuga** | Agilidade + bônus de Fuga. Soma ao D20 para escapar |

**Azarão:** com nível negativo, você soma ao Poder metade desse número, arredondada para cima. No nível -5, são +3.

## 5. A sua vez

### 5.1 Prepare-se

Em qualquer ordem, quantas vezes quiser:

- **Equipar ou tirar itens.** São 6 espaços: cabeça, corpo, pés, arma, mão livre e amuleto. Cada um leva 1 item.
- **Vender itens** pelo valor em ouro da carta.
- **Comprar nível:** 10 de ouro cada, menos o último.
- **Usar truques** de preparação: ouro, nível, compra, cura, venda, troca de lugar e a Invocação do Menestrel Andarilho.
- **Lançar papiros** (seção 9).

Durante a luta não dá para equipar. Um item só pode ser usado por quem tem o status exigido, sem contar o bônus do próprio item. Se você deixar de ter o status, ele volta para a mão; se a causa for uma maldição, fica no corpo, inválido.

### 5.2 Abra uma porta

Escolha uma sala ligada à sua. Uma sala nova é sorteada na hora:

| Conteúdo | Chance | O que acontece |
| :-- | :-- | :-- |
| Monstro | 70% | Começa uma luta |
| Tesouro | 12% | 1 item ou truque e ouro: 1 ou 2, vezes a profundidade da sala |
| Armadilha | 10% | D20 + Agilidade precisa dar 12, ou você perde 1 nível. Não mata |
| Fonte | 8% | Sobe 1 nível, menos o último |

- A entrada nunca tem conteúdo.
- Sala vazia pode ganhar algo novo depois de 2 rodadas.
- **Sala vazia com alguém dentro conta como nova para quem entra**, mesmo que tenha acabado de ser limpa. Assim, quem joga por último não encontra só salas vazias. O que aparecer é só de quem entrou.
- Monstro que não foi vencido continua na sala.
- Além do conteúdo, a sala nova pode trazer uma bênção ou uma maldição (seção 9).
- Três salas escondem um achado, e outras três, um morador. Quando um deles aparece, substitui tudo isso (seção 10.5).

### 5.3 Compre cartas

No fim da vez, compre **1 carta se houve luta** ou **2 se não houve**. Acima do limite da mão, equipe ou descarte até caber.

## 6. Luta

### 6.1 Decida

Você vê o Poder do monstro, a dificuldade da fuga e o prêmio antes de escolher:

- **Lutar.** Abre a vez de os outros interferirem.
- **Pedir ajuda.** Quantas vezes quiser, enquanto houver tempo de negociar (seção 7).
- **Fugir.** Rola o dado na hora, sem interferência. Um truque de fuga da sua mão pode ser gasto junto.

### 6.2 Interferência

- Todos podem jogar cartas, de qualquer lugar do mapa, até **2 por pessoa em cada luta** (3 com o Escaravelho de Khepri). Quem luta também pode.
- **Truques de Poder** somam ao lado que você escolher. **Truques de fuga** mudam a rolagem.
- **Monstros da mão** só podem ser soltos por quem está fora da luta. Somam Poder, tesouros e ouro, mas não níveis.
- Cada carta jogada faz todos decidirem de novo. O tempo recomeça, até 5 vezes.
- **Trégua, rodadas 1 e 2:** ninguém solta monstros.

### 6.3 Resultado

- **Vence quem tem mais Poder.** Empate é derrota.
- **Fraqueza:** alguns monstros perdem Poder se alguém na luta tiver o status indicado.
- **Rixa:** um rival (seção 10.6) tem mais Poder quando a dona da sala é da classe que ele persegue. A classe de quem ajuda não conta.
- **Vitória:** você ganha os níveis do monstro da sala e os tesouros e o ouro de todos os monstros da luta. Leva também o que um morto tiver deixado ali.
- **Sem Poder para vencer:** o jogo rola a fuga antes de aplicar a derrota.

### 6.4 Fuga

Role **D20 + Fuga**. É preciso alcançar o número do monstro, ou o maior deles, se houver vários.

- **Escapou:** volta para a sala anterior, sem perder nada.
- **Escapou subindo, nas jornadas:** passa pelo monstro e fica na sala dele. Na próxima vez, segue por qualquer porta. Subir é ir para uma sala melhor para escapar da névoa: a que fecha depois ou, na mesma fileira, a que fica mais perto da fileira de cima. Não vale contra Bletzanar.
- **Não escapou:** é derrota, e você volta para a sala anterior.

Se a sala de onde você veio está marcada pela névoa e é pior para escapar dela (fecha antes ou fica mais longe da fileira de cima), você fica na sala do monstro nos dois casos.

### 6.5 Derrota

Você perde tantos níveis quanto a diferença de Poder, e no mínimo 1. Os limites são:

| Quando | Limite |
| :-- | :-- |
| Rodadas 1 a 4, começo das salas de entrada | 4 níveis |
| Rodadas 1 a 4, meio das salas de entrada | 8 níveis |
| Qualquer rodada, nas jornadas | 4 níveis |
| Demais casos do Clássico | sem limite |

### 6.6 Segundo fôlego

Depois de **2 lutas suas seguidas sem vencer**, fugindo ou perdendo, você ganha Poder a mais em todas as suas lutas, até vencer uma: **+2** nas salas de entrada, **+3** em Umbra e Penumbra e **+4** em Abyssal. Vale a profundidade da sala da luta. Não conta quando você ajuda alguém. Ajudar também não zera nem aumenta a contagem.

## 7. Ajuda, Honra e Desonra

- Pode ajudar quem está a até **2 salas** de distância, por salas já exploradas (**3 salas** para a classe Bardo). Cabe **1 ajudante por luta**.
- Você oferece uma parte dos tesouros e do ouro, ou a outra pessoa propõe o preço. Você escolhe quem aceitar.
- Você pode **recusar** uma proposta, e a pessoa pode fazer outra. Também pode parar de negociar, voltar à decisão e **pedir ajuda de novo**.
- Quem foi chamado pode **recusar ajudar**. Pode mudar de ideia enquanto durar a negociação, e uma oferta diferente pergunta de novo a todos.
- Pedidos, ofertas, propostas e recusas aparecem no log da mesa.
- Ir e voltar não recomeça os relógios: cada luta tem ao todo 60 segundos de negociação, e o tempo de decidir segue de onde parou, com pelo menos 15 segundos na volta. Se esses 15 segundos não couberem no que restava para decidir, a diferença sai do tempo de negociar. Com menos de 5 segundos de negociação, não dá mais para pedir.
- O Poder dos dois se soma. Só o dono da sala ganha níveis.
- Na derrota, quem ajudou perde metade dos níveis, arredondada para cima.
- Depois da vitória, se algo foi prometido, escolha:
  - **Honrar:** paga o combinado e ganha uma marca de Honra.
  - **Trair:** fica com tudo e ganha uma marca de Desonra.
- Se o tempo acabar, o acordo é pago sem dar marca. Se a vitória encerrar a partida, não há acordo a cumprir.

As marcas ficam à vista de todos até o fim. Ter **Honra** dá +1 de Força e +1 de Inteligência. Ter **Desonra** dá +1 de Agilidade, que também soma na Fuga. As duas valem juntas.

- **No Clássico**, só a primeira marca de cada tipo dá o bônus.
- **Nas jornadas**, cada marca soma: com 3 de Honra, são +3 de Força e +3 de Inteligência.

## 8. Morte e fantasmas

- Quem chega ao nível **-7** ou menos numa derrota morre.
- Itens e ouro do morto ficam na sala, com o monstro. As outras cartas vão para o descarte.
- Quem entra ali escolhe entre enfrentar o monstro e passar direto. O saque é de quem vencer. Se não houver monstro guardando, é de quem chegar primeiro.
- O morto vira fantasma: **uma vez por rodada**, pode somar 2 de Poder a um dos lados de uma luta, de qualquer lugar.

## 9. Bênçãos, maldições e papiros

- Ao abrir uma sala nova: **12%** de chance de bênção e **14%** de maldição, além do conteúdo.
- A bênção vale na hora. Contra a maldição, role **D20 + status**; se alcançar o alvo, nada acontece.
- O que mexe em Força, Inteligência, Agilidade, Fuga ou Poder dura **3 turnos seus**. Repetir recomeça a contagem. Ouro e níveis são definitivos.
- Maldição não mata, e as de ouro não caem em quem não tem ouro.
- **Item inválido:** se a maldição tirar o status que um item exige, ele fica no corpo sem valer nada até ela passar.
- **Papiros** são maldições em carta. Da rodada 5 em diante, 25% das vitórias trazem um no lugar de um tesouro. Use na sua preparação, contra alguém a até 2 salas de distância, por salas já exploradas, como na ajuda. O alvo também rola para resistir. Depois de usado ou descartado, o papiro some.

## 10. A masmorra

### 10.1 Regiões

| Região | Poder dos monstros | Níveis por vitória |
| :-- | :-- | :-- |
| Salas de entrada: o começo | 2 a 6 | 1 |
| Salas de entrada: o meio | 10 a 15 | 2 |
| Salas de entrada: o fundo | 21 a 26 | 2 |
| Umbra | 30 a 34 | 3 |
| Penumbra | 36 a 42 | 4 |
| Abyssal | 45 a 52 | 5 |

No Clássico, o começo vai até 2 portas da entrada, o meio fica a 3 ou 4, e o fundo, a 5 ou mais. Nas jornadas, as regiões seguem as fileiras, da entrada até o Coração da Masmorra:

| Fileira | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Até Umbra** | começo | começo | meio | meio | meio | fundo | Umbra | — | — |
| **Até Penumbra** | começo | começo | começo | meio | meio | fundo | Umbra | Umbra | Penumbra |
| **Até Abyssal** | começo | começo | começo | meio | meio | fundo | Umbra | Penumbra | Abyssal |

A profundidade vai de 1 (o começo) a 6 (Abyssal). Nas jornadas, quando uma profundidade ocupa várias fileiras, a primeira só tem a metade mais fraca dos monstros dela. O começo, onde a partida se inicia, tem todos.

### 10.2 Rodadas especiais

- **Trégua, rodadas 1 e 2:** ninguém solta monstros na luta dos outros.
- **Proteção, rodadas 1 a 4:** cada sala só tem monstros da própria profundidade, e a derrota tem os limites da seção 6.5.
- **Da rodada 5 em diante, no Clássico:** um monstro novo tem 30% de chance de vir da profundidade seguinte.
- **Da rodada 5 em diante, nas jornadas:**
  - Na última fileira de cada profundidade, um monstro novo tem 30% de chance de vir da seguinte, sempre da metade mais fraca.
  - **Visitante perdido:** em qualquer fileira, há mais 5% de chance de o monstro vir de uma ou duas profundidades adiante, até a mais funda do modo, e aí pode ser qualquer um.
- **Errantes, em qualquer rodada:** seis monstros têm sorteio próprio, feito quando o monstro da sala não vem da perseguição de um rival (seção 10.6), e só há um de cada no mapa por vez.
  - **Gnomo Rouba-Bolsas:** 10% dos monstros novos do meio e do fundo das salas de entrada.
  - **Gilgamesh:** 20% dos de Penumbra e Abyssal. Tem Poder 40 até a rodada 12 e ganha 2 a cada rodada seguinte, até 58. Quando alguém o encontra, o Poder para de subir. Em Abyssal, vale 5 níveis.
  - **Cajado Que Geme e Mãe de Muitos:** 15% cada um em Abyssal. Só na Jornada até Abyssal, da rodada 5 em diante, cada um tem 1,5% de chance em qualquer sala mais perto da entrada.
  - **Cúchulainn, o Fétido:** 8% do fundo das salas de entrada até Abyssal. Come pelo caminho, e o que vale depende de onde está:
    - No fundo: Poder 24, 2 níveis, 3 tesouros e 8 de ouro.
    - Em Umbra: Poder 34, 3 níveis, 4 tesouros e 11 de ouro.
    - Em Penumbra: Poder 43, 4 níveis, 5 tesouros e 15 de ouro.
    - Em Abyssal: Poder 54, 5 níveis, 5 tesouros e 20 de ouro.
  - **Cientista Louco:** 12% dos de Umbra e Penumbra.
- **Escuridão, na rodada indicada pelo modo:** cada vitória vale 1 nível a mais, e só quem está na luta joga cartas nela. Fantasmas continuam assombrando.

### 10.3 Névoa da morte

Só existe nas jornadas.

- A névoa sobe **uma fileira de salas por vez, de baixo para cima**, a partir da fileira da entrada. Nunca vem dos lados.
- Ela avança **no fim da rodada 5**. Depois, em Umbra e Penumbra, a cada 2 rodadas.
- Em Abyssal, cada avanço seguinte é sorteado: **1, 2 ou 3 rodadas**, nunca dois de 1 seguidos. O alto da tela sempre mostra a rodada do próximo.
- A fileira do alto do mapa é o **Coração da Masmorra**, a última a fechar: no fim da rodada 17 em Umbra, da rodada 21 em Penumbra e quase sempre entre as rodadas 20 e 24 em Abyssal.
- A **caveira verde** marca a fileira 2 rodadas antes e mostra quantas faltam.
- De qualquer sala, há um caminho de até 2 portas para a fileira de cima, sem precisar descer.
- Quem estiver na sala quando ela fechar **morre, em qualquer nível**, e vira fantasma. Itens e cartas voltam ao baralho, e o ouro se perde.
- Sala fechada não abre mais.
- **Se a névoa levar todos os que restavam**, a partida acaba. Entre eles, vence quem tinha o maior nível; no empate, o maior Poder; depois, quem joga antes. Quem já era fantasma não entra na conta.

### 10.4 Bletzanar, o Aprisionador

Só existe na Jornada até Abyssal. É o monstro mais forte do jogo e o único que anda pelo mapa.

- **Onde vive:** começa numa sala ao acaso, da 50 em diante, contando da entrada para o fundo, e nunca sai desse território.
- **Como é visto:** quem chega a até 6 portas dele o avista, e o log avisa. Daí em diante, ele aparece no mapa para todos.
- **Como age:** muda de sala no começo da vez de cada jogador. Nunca entra numa sala com alguém nem ao lado de alguém. Sem caminho livre, fica onde está. A névoa não o fere.
- **Ofegante:** se há alguém na sala ao lado quando ele vai se mover, ele foge e depois fica parado por 2 rodadas. O log e o mapa avisam. Passado o descanso, volta a andar. Só a névoa o tira do lugar antes disso.
- **Como enfrentá-lo:** entre na sala dele. Valem as regras de sempre para lutar, pedir ajuda, fugir e perder. Se outro monstro morar ali, ele fica fora da luta e continua na sala.
- **Prêmio:** até 6 níveis, sem dar o último, 25 de ouro e 5 tesouros: 3 lendários, enquanto houver, e 2 de raridade sorteada. Se faltarem lendários, vêm itens ou truques com a chance de Abyssal.
- **Restos:** se alguém morrer lutando com ele, os itens ficam na sala mesmo depois que ele for embora.

Bletzanar guarda um segredo. Este documento também.

### 10.5 Achados e moradores

Em todos os modos, a masmorra esconde três achados e três moradores, cada um numa sala sorteada no começo da partida, nunca a entrada.

| Achado | Chance | Quem ele revela |
| :-- | :-- | :-- |
| Sutiã da Súcubo | 45% | A Súcubo |
| Gibão Fedido | 30% | O Ferreiro Perdido |
| Miniatura de Você Mesmo(?) | 30% | O Espelho que Pisca de Volta |

- O achado e o seu morador ficam em salas separadas, a uma distância de 3 a 5 portas sempre que o mapa permite. É o tempo que os outros têm para ir atrás.
- A chance é testada **a cada vez que alguém entra** na sala do achado. **Encontrou:** a sala não tem monstro, tesouro, bênção nem maldição, e a vez termina. **Não encontrou:** a sala segue como qualquer outra, sem aviso, e o achado continua lá.
- O achado vale na hora e não vai para a mão. Quem o encontrou continua a vê-lo na sala até sair dela. Cada um só pode ser encontrado uma vez por partida.
- O morador aparece no mapa **só de quem achou**, e não sai da sua sala. Os outros leem no log apenas que essa pessoa encontrou a localização de um indivíduo.
- **Quem achou** e entra na sala do morador o encontra com certeza. **Quem não achou** pode esbarrar nele, com metade da chance do achado (22,5% para a Súcubo, 15% para os outros), a cada vez que entra. Sem sorte, a sala segue como qualquer outra.
- Na sala em que o morador aparece só há ele. Se havia um monstro, foi embora.
- Durante a visita, **todos veem o morador no mapa**, mas só quem o encontrou escolhe. São 30 segundos; quem não escolhe perde a chance.
- Com escolha ou sem ela, o morador vai embora para o resto da partida, e a sala volta a ser comum. Se o achado dele ainda estava escondido, some junto.
- **Bletzanar vem primeiro.** Se ele estiver na sala de um achado ou de um morador, quem entra luta com ele. Depois da vitória, sair e entrar de novo dá outra chance.
- Com névoa, os moradores ficam na metade da masmorra que fecha por último. Se a névoa já tiver tomado a sala de um deles quando o achado aparece, ele estará em outra. Depois de revelado, some do mapa se a névoa fechar a sala dele.

**A Súcubo** tem seis itens infernais (seção 13.5). Mostra três deles, diferentes e sorteados na hora, e você fica com um.

**O Ferreiro Perdido** põe na bancada quatro itens diferentes, tirados dos que ainda estão no baralho e no fundo da masmorra, e você fica com um. Os outros voltam.

| Peça | Comum | Raro | Lendário |
| :-- | :-- | :-- | :-- |
| 1ª | 91% | 6% | 3% |
| 2ª | 80% | 14% | 6% |
| 3ª | não sai | 89% | 11% |
| 4ª | não sai | 80% | 20% |

No conjunto, 35% das visitas têm ao menos uma peça lendária na bancada, enquanto houver lendários no fundo da masmorra.

#### A Fada do Equilíbrio e o Gênio do Desejo Único

Os dois ajudam quem ficou para trás. Não moram em sala nenhuma e valem em todos os modos: vêm até quem está **5 níveis ou mais abaixo do maior nível entre os vivos**.

| Quem | Objeto | Achar o objeto | Encontro por acaso |
| :-- | :-- | :-- | :-- |
| A Fada do Equilíbrio | Sino de Plástico | 25% | 25% |
| O Gênio do Desejo Único | Lâmpada do Gênio | 20% | não acontece |

- As chances são testadas **a cada sala em que a pessoa entra**, primeiro a do Gênio e depois as da Fada. Só um deles vem por vez.
- Achar o objeto traz o dono na hora, para a mesma sala. Ela fica só com ele: se havia um monstro, foi embora.
- A mesa toda vê quem apareceu, mas só quem o encontrou escolhe: aceitar ou recusar, em 20 segundos. O jogo não diz antes o que a ajuda faz.
- **A bênção da Fada** sobe na hora metade da distância até o maior nível, arredondada para cima. Quem está no nível 2, com o líder no 12, vai ao 7.
- **O desejo do Gênio** faz o mesmo e dá 1 item: 85% de chance de ser raro, 15% de ser lendário, enquanto houver.
- A ajuda não dá o último nível.
- Cada um vem **no máximo uma vez por partida para a mesma pessoa**. Recusar, ou deixar o tempo passar, não dá nada e conta como a vez. As outras pessoas ainda podem encontrá-lo.
- Bletzanar e o morador que a pessoa procurava vêm primeiro.

#### O Menestrel Andarilho

Não mora em sala nenhuma e não aparece por acaso. Só vem para quem usa a **Invocação do Menestrel Andarilho**, um truque astral (seção 13.7).

- O truque só vale **na sua preparação**, nunca numa luta.
- Ele abre a mochila e mostra os **seis itens astrais** (seção 13.6), um para cada espaço do corpo. Você fica com **um**, e os outros vão embora com ele.
- São **45 segundos** para escolher. Recusar ou deixar o tempo passar não dá nada, e o truque já foi gasto.
- A mesa toda vê que ele veio, mas só quem chamou vê as peças e escolhe.
- A visita **não gasta a vez**: a preparação continua com o tempo que restava, e dá para vestir o item na hora.

**De onde vem o truque.** Só dos baús das vitórias, **no máximo uma vez por partida**. Ocupa o lugar de um tesouro.

| Monstro mais fundo da luta | Chance por vitória |
| :-- | :-- |
| Salas de entrada: o começo | não sai |
| Salas de entrada: o meio | 2% |
| Salas de entrada: o fundo, Umbra, Penumbra e Abyssal | 8% |

**O Espelho que Pisca de Volta** soma 1 a dois status diferentes, entre Força, Inteligência, Agilidade e Fuga. Vale até o fim da partida.

### 10.6 Rivais

Cada classe tem um rival, que existe em todas as profundidades. Os rivais aparecem para todos, de duas formas:

- **Perseguição:** quando uma sala nova tem monstro, há **10% de chance** de ele ser o rival da classe de quem abriu a porta, na profundidade da sala. Vale em todos os modos e rodadas.
- **Sorteio comum:** nos demais 90%, valem as outras regras de sorteio (10.1 e 10.2), e os rivais participam como monstros comuns. Em cada profundidade, os seis dividem um lugar: se ele sair, pode ser qualquer um dos seis, com a mesma chance.

| Rival | Classe | Fraqueza |
| :-- | :-- | :-- |
| Pneu Maligno | Ferreira ou Ferreiro | Agilidade |
| Guarda da Lei Hipnotizado | Ladra ou Ladrão | Inteligência |
| Chama Bipolar | Herborista | Agilidade |
| Ímã Carente | Cavaleira ou Cavaleiro | Força |
| Vizinho de Baixo | Barda ou Bardo | Inteligência |
| Barril de Vinho Mofado | Freira ou Monge | Força |

Os seis valem o mesmo em cada profundidade:

| | O começo | O meio | O fundo | Umbra | Penumbra | Abyssal |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Poder | 5 | 13 | 24 | 33 | 40 | 49 |
| Rixa | +1 | +2 | +3 | +4 | +5 | +6 |
| Fuga | 11 | 13 | 16 | 15 | 17 | 17 |
| Níveis | 1 | 2 | 2 | 3 | 4 | 5 |
| Tesouros | 2 | 2 | 3 | 4 | 4 | 5 |
| Ouro | 2 | 4 | 7 | 10 | 13 | 17 |

- **Rixa:** o Poder a mais, só quando a dona da sala é da classe dele. Para os outros, é um monstro comum.
- **Fraqueza:** status 3 no começo e 4 nas outras profundidades, de quem luta ou de quem ajuda. Tira do rival tanto Poder quanto a rixa daria.
- **Revanche:** vencer o próprio rival rende 1 tesouro a mais, já contado no prêmio que aparece antes da luta.
- O rival não vai para o baralho. Se ficar na sala, qualquer um pode enfrentá-lo depois.

## 11. Raridade dos itens

| De onde vem | Chance de o item ser raro | Chance de lendário por vitória |
| :-- | :-- | :-- |
| Mão inicial e compras | 5% | não sai |
| Salas de entrada: o começo | 10% | não sai |
| Salas de entrada: o meio | 35% | não sai |
| Salas de entrada: o fundo | 65% | 40% |
| Umbra | 75% | 50% |
| Penumbra | 85% | 60% |
| Abyssal | 95% | 70% |

- Vale a força do monstro, não a sala onde ele está. Na sala do tesouro, vale a profundidade dela.
- Existe **um de cada lendário por partida**. Ele ocupa o lugar de um tesouro, e a mesa inteira fica sabendo.
- Lendário vendido ou descartado volta para o fundo da masmorra.
- **Truque lendário:** a Porta para Lugar Algum tem chance própria, de **2% por vitória**, contra qualquer monstro, e sai no máximo uma vez por partida (seção 13.7).

## 12. Tempo e conexão

| Etapa | Tempo | Se o tempo acabar |
| :-- | :-- | :-- |
| Preparar-se | 70 s | Segue para a porta |
| Escolher a porta | 30 s | Sorteia uma porta sem caveira ou, se todas tiverem, a que fecha por último |
| Restos de um morto | 40 s | Passa direto |
| Decidir a luta | 60 s | Luta, se for vencer; senão, foge |
| Negociar | 60 s ao todo em cada luta | Volta à decisão, sem ajuda |
| Interferir | 30 s | Resolve a luta |
| Honrar ou trair | 30 s | Paga, sem marca |
| Escolher diante de um morador | 30 s (20 s com a Fada ou o Gênio, 45 s com o Menestrel) | O morador vai embora. Com o Menestrel, a preparação continua |
| Gole de coragem | 20 s | Fica com o dado que saiu |
| Ver a fonte, o tesouro ou a armadilha | 4 s | A vez segue; quem achou pode continuar antes |
| Descartar | 50 s | Descarta as cartas de menor valor |

- **O tempo para enquanto há avisos no meio da tela**, em todas as etapas e para todos. A etapa continua com o que faltava.
- Quem deixa o tempo acabar em 3 portas seguidas sai da partida.
- Caiu a conexão? Dá para voltar em até 2 minutos, com a mesma mão.
- As cartas de quem sai da partida voltam ao baralho.

## 13. Cartas

São 54 monstros, 6 deles errantes, 6 rivais, 123 itens, 21 truques e 10 papiros. No baralho há 3 cópias de cada item comum, 2 de cada raro, 8 de cada truque comum, 3 de cada truque raro e 5 de cada monstro do começo e do meio. Errantes, lendários, infernais, papiros e tudo o que é astral ficam fora dele.

### 13.1 Monstros

| Monstro | Região | Poder | Fuga | Níveis | Tesouros | Ouro | Fraqueza |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Rato da Cripta | Salas de entrada: o começo | 2 | 10 | 1 | 1 | 1 | — |
| Esqueleto Aposentado | Salas de entrada: o começo | 3 | 11 | 1 | 1 | 2 | Força 3: -2 de Poder |
| Fungo Enlutado | Salas de entrada: o começo | 4 | 8 | 1 | 1 | 2 | — |
| Coveiro Ansioso | Salas de entrada: o começo | 5 | 12 | 1 | 2 | 2 | — |
| Viúva do Poço | Salas de entrada: o começo | 6 | 13 | 1 | 2 | 3 | Agilidade 3: -2 de Poder |
| Cobra de Bota | Salas de entrada: o começo | 5 | 14 | 1 | 2 | 2 | Agilidade 3: -3 de Poder |
| Balde Sem Fundo | Salas de entrada: o começo | 3 | 9 | 1 | 1 | 1 | Inteligência 3: -2 de Poder |
| Goblin Espalha-Lixo | Salas de entrada: o começo | 4 | 11 | 1 | 1 | 3 | — |
| Pombo Explosivo | Salas de entrada: o começo | 6 | 12 | 1 | 2 | 3 | — |
| Rato Contaminado | Salas de entrada: o começo | 5 | 11 | 1 | 2 | 2 | Inteligência 3: -2 de Poder |
| Verme na Maçã | Salas de entrada: o começo | 3 | 9 | 1 | 1 | 2 | Força 3: -2 de Poder |
| Banquete Faminto | Salas de entrada: o meio | 10 | 12 | 2 | 2 | 3 | — |
| Cobrador de Almas | Salas de entrada: o meio | 11 | 15 | 2 | 2 | 5 | — |
| Cavaleiro sem Causa | Salas de entrada: o meio | 12 | 14 | 2 | 2 | 4 | Agilidade 4: -3 de Poder |
| Carrasco Míope | Salas de entrada: o meio | 13 | 13 | 2 | 3 | 4 | — |
| Golem de Lápides | Salas de entrada: o meio | 15 | 11 | 2 | 3 | 4 | Inteligência 4: -4 de Poder |
| Baú Mímico Vegano | Salas de entrada: o meio | 11 | 10 | 2 | 3 | 3 | — |
| O Doutor da Praga | Salas de entrada: o meio | 14 | 14 | 2 | 3 | 5 | Inteligência 4: -4 de Poder |
| Corretor de Seguros | Salas de entrada: o meio | 14 | 13 | 2 | 3 | 6 | Inteligência 4: -3 de Poder |
| Careca Irritado | Salas de entrada: o meio | 13 | 12 | 2 | 3 | 4 | Agilidade 4: -3 de Poder |
| Bispo dos Vermes | Salas de entrada: o fundo | 21 | 15 | 2 | 3 | 6 | Inteligência 4: -3 de Poder |
| Mãe do Escuro | Salas de entrada: o fundo | 22 | 18 | 2 | 3 | 6 | — |
| Dragão em Luto | Salas de entrada: o fundo | 24 | 17 | 2 | 4 | 8 | — |
| Rei Que Não Morreu | Salas de entrada: o fundo | 26 | 16 | 2 | 4 | 10 | Força 4: -4 de Poder |
| Mula sem Cabeça com Cabeça | Salas de entrada: o fundo | 23 | 18 | 2 | 3 | 7 | Agilidade 4: -4 de Poder |
| O Minotauro | Salas de entrada: o fundo | 25 | 16 | 2 | 4 | 8 | Agilidade 4: -4 de Poder |
| Vaga Falsa | Salas de entrada: o fundo | 22 | 15 | 2 | 3 | 5 | Inteligência 4: -4 de Poder |
| Relojoeiro Cego | Umbra | 30 | 15 | 3 | 3 | 9 | Agilidade 4: -4 de Poder |
| Coral dos Enforcados | Umbra | 32 | 14 | 3 | 3 | 9 | — |
| Ama de Leite Negro | Umbra | 34 | 16 | 3 | 4 | 10 | Inteligência 4: -5 de Poder |
| O Faraó Fugido | Umbra | 31 | 13 | 3 | 4 | 11 | Força 4: -4 de Poder |
| O Conselho Fantasma | Umbra | 33 | 15 | 3 | 4 | 9 | Inteligência 4: -5 de Poder |
| Sereia Reversa | Umbra | 32 | 15 | 3 | 4 | 10 | Força 4: -4 de Poder |
| Arauto sem Boca | Penumbra | 36 | 17 | 4 | 4 | 11 | — |
| Colecionador de Rostos | Penumbra | 38 | 16 | 4 | 4 | 12 | Força 4: -5 de Poder |
| Anjo do Elmo Maldito | Penumbra | 40 | 17 | 4 | 4 | 13 | Inteligência 4: -6 de Poder |
| Parteira do Fim | Penumbra | 42 | 17 | 4 | 4 | 14 | Agilidade 4: -6 de Poder |
| Entidade Jacaré | Penumbra | 39 | 18 | 4 | 4 | 13 | Força 4: -5 de Poder |
| Filósofo no Jarro | Penumbra | 37 | 15 | 4 | 4 | 10 | Inteligência 4: -5 de Poder |
| Boto Rosa | Penumbra | 41 | 17 | 4 | 4 | 14 | Força 4: -5 de Poder |
| O Olho Que Reza | Abyssal | 45 | 18 | 5 | 4 | 15 | Inteligência 4: -6 de Poder |
| Catedral Ambulante | Abyssal | 48 | 15 | 5 | 5 | 16 | — |
| O Portal das Dimensões | Abyssal | 50 | 16 | 5 | 5 | 18 | Agilidade 4: -7 de Poder |
| O Primeiro Morto | Abyssal | 52 | 18 | 5 | 5 | 20 | Força 4: -7 de Poder |
| Aranha Rainha | Abyssal | 46 | 17 | 5 | 4 | 16 | Agilidade 4: -6 de Poder |
| Hidra Ganso | Abyssal | 49 | 16 | 5 | 4 | 17 | Força 4: -6 de Poder |
| Trem Maldito | Abyssal | 51 | 19 | 5 | 5 | 18 | Inteligência 4: -6 de Poder |
| Gnomo Rouba-Bolsas | Errante: o meio e o fundo | 12 | 15 | 2 | 2 | 9 | Agilidade 4: -4 de Poder |
| Gilgamesh | Errante: Penumbra e Abyssal | 40 | 16 | 4 | 5 | 16 | Inteligência 4: -6 de Poder |
| Cajado Que Geme | Errante: Abyssal e acima | 46 | 13 | 5 | 4 | 14 | Força 4: -6 de Poder |
| Mãe de Muitos | Errante: Abyssal e acima | 51 | 17 | 5 | 5 | 18 | Inteligência 4: -7 de Poder |
| Cúchulainn, o Fétido | Errante: do fundo a Abyssal | 24 | 13 | 2 | 3 | 8 | Agilidade 4: -5 de Poder |
| Cientista Louco | Errante: Umbra e Penumbra | 35 | 15 | 3 | 4 | 12 | Inteligência 4: -5 de Poder |
| Bletzanar, o Aprisionador | Anda da sala 50 em diante | 60 | 16 | 6 | 5 | 25 | — |

**Manias.** Alguns monstros mudam conforme a dona da sala. Quem ajuda não conta.

- **Filósofo no Jarro:** +2 de Poder contra quem tem alguma desonra.
- **Boto Rosa:** +1 de Poder contra personagem feminina.
- **Hidra Ganso:** +1 tesouro para quem tem alguma honra, já contado no prêmio que aparece antes da luta.

O **Trem Maldito** não tem mania, mas é o mais difícil de despistar: Fuga 19, um ponto acima de qualquer outro.

**Derrotas com lembrança.** Só para a dona da sala, se ela continuar viva depois da derrota. Escapar não dá nada.

- **Trem Maldito:** uma maldição sorteada.
- **O Portal das Dimensões:** teleporta para uma sala sorteada da masmorra, explorada ou não. Nunca para uma sala que a névoa já fechou ou está para fechar, se houver outra, nem para a de Bletzanar. A sala nova passa a aparecer no mapa, mas a chegada não abre nada: o que ela guarda espera quem entrar por uma porta.
- **Cientista Louco:** metade das vezes, uma bênção sorteada; na outra metade, uma maldição.

A maldição segue as regras de sempre: dá para resistir no D20, e o Gole de coragem e os itens que impedem maldições valem.

### 13.2 Itens comuns

| Item | Espaço | Poder | Bônus | Exige | Valor |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Faca de Pão Bento | Arma | +1 | +1 Agilidade | — | 2 |
| Machado do Ex-Dono | Arma | +3 | — | — | 4 |
| Tampa de Caixão | Mão livre | +2 | — | — | 3 |
| Lanterna de Gordura | Mão livre | +1 | +1 Inteligência | — | 3 |
| Balde de Execução | Cabeça | +1 | — | — | 2 |
| Capuz do Herege | Cabeça | +1 | +1 Inteligência | — | 4 |
| Mortalha Ajustada | Corpo | +2 | — | — | 3 |
| Botas do Enforcado | Pés | +1 | +1 Agilidade | — | 3 |
| Sapatos de Velório | Pés | 0 | +3 Fuga | — | 3 |
| Cinto do Torturador | Amuleto | +1 | +1 Força | — | 4 |
| Dente do Oráculo | Amuleto | +1 | +1 Inteligência | — | 4 |
| Elmo do Perdedor | Cabeça | +2 | — | — | 3 |
| Avental do Açougueiro | Corpo | +1 | +1 Força | — | 4 |
| Sino de Enterrado Vivo | Mão livre | +1 | +1 Fuga | — | 3 |
| Tamancos da Viúva | Pés | +2 | — | — | 3 |
| Dedo da Sorte | Amuleto | +1 | +1 Agilidade | — | 4 |
| Pá de Coveiro | Arma | +1 | +1 Força | — | 4 |
| Urna da Sogra | Mão livre | +1 | +1 Agilidade | — | 4 |
| Véu da Noiva Abandonada | Cabeça | +1 | +1 Agilidade | — | 4 |
| Camisa de Força Frouxa | Corpo | +1 | +2 Fuga | — | 4 |
| Chinelos do Profeta | Pés | +1 | +1 Inteligência | — | 4 |
| Corneta Paralisadora | Mão livre | 0 | +3 Fuga | — | 3 |
| Colar de Unhas | Amuleto | +2 | — | — | 3 |
| Tirso de Dioniso | Arma | +2 | +1 Fuga | — | 4 |
| Pote de Ambrosia Azeda | Mão livre | +1 | +1 Força | — | 4 |
| Louros Murchos de Apolo | Cabeça | +1 | +1 Força | — | 4 |
| Toga Manchada do Olimpo | Corpo | +1 | +1 Agilidade | — | 4 |
| Galochas de Deméter | Pés | +1 | +1 Força | — | 4 |
| Azeitona de Atena | Amuleto | +1 | +2 Fuga | — | 4 |
| Pena de Maat | Arma | +1 | +1 Inteligência | — | 4 |
| Vaso Canopo de Hapi | Mão livre | +1 | +2 Fuga | — | 4 |
| Peruca de Hátor | Cabeça | +1 | +2 Fuga | — | 4 |
| Faixas de Osíris | Corpo | +1 | +1 Inteligência | — | 4 |
| Alpargatas de Bés | Pés | +1 | +2 Fuga | — | 4 |
| Olho Roxo de Hórus | Amuleto | 0 | +1 Inteligência, +1 Agilidade | — | 4 |
| Bokken Assombrado | Arma | +1 | +2 Fuga | — | 4 |
| Guarda-Chuva de Um Olho | Mão livre | 0 | +1 Inteligência, +1 Agilidade | — | 4 |
| Prato do Kappa | Cabeça | 0 | +1 Força, +1 Agilidade | — | 4 |
| Quimono do Avesso | Corpo | 0 | +1 Força, +1 Inteligência | — | 4 |
| Geta de Um Dente Só | Pés | 0 | +1 Agilidade, +2 Fuga | — | 4 |
| Omamori Vencido | Amuleto | 0 | +1 Força, +1 Inteligência | — | 4 |

### 13.3 Itens raros

| Item | Espaço | Poder | Bônus | Exige | Valor |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Cajado de Osso Alheio | Arma | +4 | — | Inteligência 3 | 5 |
| Espada do Mártir | Arma | +5 | — | Força 3 | 6 |
| Escudo do Último Bastião | Mão livre | +4 | — | Força 3 | 5 |
| Coroa Enferrujada | Cabeça | +3 | — | Inteligência 3 | 5 |
| Couraça do Desertor | Corpo | +5 | — | Força 3 | 6 |
| Foice do Estagiário | Arma | +4 | +1 Fuga | Agilidade 3 | 6 |
| Grimório Resmungão | Mão livre | +3 | +1 Inteligência | Inteligência 3 | 5 |
| Capuz do Carrasco | Cabeça | +4 | — | Força 3 | 6 |
| Manto do Bispo Caído | Corpo | +4 | — | Inteligência 3 | 5 |
| Gibão de Couro Suspeito | Corpo | +3 | +1 Fuga | Agilidade 3 | 5 |
| Botas do Violador de Túmulos | Pés | +2 | +2 Fuga | Agilidade 3 | 6 |
| Coração de Reserva | Amuleto | +3 | — | — | 5 |
| Serrote do Barbeiro-Cirurgião | Arma | +3 | +1 Força | — | 6 |
| Espelho Que Pisca Antes | Mão livre | +3 | +1 Agilidade | Agilidade 3 | 5 |
| Máscara da Peste Alegre | Cabeça | +3 | +2 Fuga | Agilidade 3 | 5 |
| Cota de Chaves Perdidas | Corpo | +4 | +1 Força | Força 3 | 6 |
| Coturnos do Carcereiro | Pés | +4 | — | Força 3 | 5 |
| Ampulheta de Cinzas | Amuleto | +2 | +1 Inteligência | — | 6 |
| Arco de Ártemis | Arma | +4 | +1 Agilidade | Agilidade 3 | 6 |
| Leque de Hera | Mão livre | +2 | +1 Inteligência | — | 6 |
| Elmo de Ares | Cabeça | +3 | +1 Força | Força 3 | 6 |
| Escamas de Poseidon | Corpo | +4 | +1 Agilidade | Agilidade 3 | 6 |
| Pantufas de Héstia | Pés | +3 | +1 Inteligência | Inteligência 3 | 5 |
| Romã de Perséfone | Amuleto | +2 | +1 Agilidade | — | 6 |
| Ovo de Ouro | Amuleto | +2 | — | — | 8 |
| Marreta Biônica | Arma | +4 | +1 Agilidade | Força 3 | 6 |
| Lança de Set | Arma | +4 | +1 Força | Força 3 | 6 |
| Escudo de Neit | Mão livre | +3 | +1 Força | Força 3 | 5 |
| Lua de Khonsu | Cabeça | +3 | +1 Inteligência | Inteligência 3 | 6 |
| Couro de Sobek | Corpo | +4 | +2 Fuga | Agilidade 3 | 6 |
| Sandálias de Ísis | Pés | +3 | +1 Agilidade | Agilidade 3 | 6 |
| Lágrima de Néftis | Amuleto | +2 | +1 Força | — | 6 |
| Kanabō do Oni | Arma | +4 | +1 Fuga | Força 3 | 6 |
| Wakizashi do Rōnin | Mão livre | +4 | — | Agilidade 3 | 6 |
| Máscara de Hannya | Cabeça | +3 | +1 Força | Inteligência 3 | 6 |
| Armadura do Samurai Vazio | Corpo | +4 | +1 Inteligência | Força 3 | 6 |
| Tabis do Ninja Famoso | Pés | +3 | +1 Fuga | Agilidade 3 | 6 |
| Pérola da Kitsune | Amuleto | +2 | +2 Fuga | — | 6 |
| Anel de Salomão | Amuleto | +1 | +1 Inteligência | — | 6 |

- **Anel de Salomão:** no começo da rodada 8, passa a dar **+2 de Poder e +2 de Inteligência**, no lugar do que dava. Vale esteja onde estiver: no corpo, na mão, no baralho ou no chão.

### 13.4 Itens lendários

| Item | Espaço | Poder | Bônus | Exige | Valor | Efeito |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Ceifadora, a Original | Arma | +6 | — | Força 4 | 8 | Empate na luta é vitória |
| Porta do Inferno | Mão livre | +4 | — | Força 3 | 8 | Derrota custa metade dos níveis |
| Coroa do Rei Que Não Morreu | Cabeça | +4 | — | Inteligência 3 | 8 | Evita a morte uma vez e vira pó |
| Armadura da Santa Rancorosa | Corpo | +5 | — | Força 3 | 8 | Imune a novas maldições |
| Botas do Último a Sair | Pés | +2 | — | Agilidade 3 | 8 | Foge com 2 dados e usa o maior |
| Olho do Dragão em Luto | Amuleto | +2 | — | Inteligência 3 | 8 | +1 tesouro nas suas vitórias |
| Língua da Última Víbora | Arma | +5 | — | Agilidade 4 | 8 | +1 de Poder por marca, até +5 |
| Cofre do Rei Avarento | Mão livre | +3 | — | Força 3 | 8 | Dobra o ouro das suas vitórias |
| Tiara das Mil Vozes | Cabeça | +4 | — | Inteligência 4 | 8 | Cabem mais 4 cartas na mão |
| Mortalha do Primeiro Deus | Corpo | +5 | — | Inteligência 3 | 8 | Cada derrota rende 2 cartas |
| Sapatilhas da Bailarina Morta | Pés | +2 | +2 Fuga | Agilidade 4 | 8 | Cada fuga rende 4 de ouro |
| Contrato da Meia-Noite | Amuleto | +3 | — | Inteligência 3 | 8 | Nível custa 3 de ouro a menos |
| Raio de Zeus | Arma | +5 | — | Força 4 | 8 | +3 Poder quando você luta sem ajuda |
| Égide de Atena | Mão livre | +4 | — | Inteligência 3 | 8 | Na sua luta, cartas de Poder para o monstro valem metade |
| Elmo de Hades | Cabeça | +4 | — | Agilidade 3 | 8 | Ninguém solta monstros na sua luta |
| Couraça de Hefesto | Corpo | +5 | — | Força 3 | 8 | Itens que você vende rendem +2 de ouro |
| Sandálias de Hermes | Pés | +2 | +1 Fuga | Agilidade 3 | 8 | +1 carta no fim da sua vez |
| Cinto de Afrodite | Amuleto | +3 | — | Inteligência 3 | 8 | Qualquer um pode ajudar você, de onde estiver |
| Khopesh de Sekhmet | Arma | +5 | — | Força 4 | 8 | +3 Poder na sua luta contra monstro de Poder 20 ou mais |
| Livro de Thot | Mão livre | +3 | — | Inteligência 3 | 8 | A fraqueza do monstro sempre vale nas suas lutas |
| Máscara de Anúbis | Cabeça | +4 | — | Força 3 | 8 | Honrar ou trair dá as duas marcas |
| Peitoral de Rá | Corpo | +5 | — | Agilidade 3 | 8 | +2 de ouro no começo da sua vez |
| Patas de Bastet | Pés | +2 | +2 Fuga | Agilidade 3 | 8 | Armadilhas sobem 1 nível em vez de tirar |
| Escaravelho de Khepri | Amuleto | +3 | — | Agilidade 3 | 8 | Você pode jogar +1 carta em cada luta |
| Muramasa, a Sedenta | Arma | +5 | — | Agilidade 4 | 8 | +1 Poder a cada 2 vitórias suas na partida, até +4 |
| Leque do Tengu | Mão livre | +3 | — | Agilidade 3 | 8 | +1 Poder por ponto de Agilidade acima de 3, até +4 |
| Máscara do Rei Oni | Cabeça | +4 | — | Força 3 | 8 | Monstros soltos na sua luta valem metade do Poder |
| Manto da Yuki-onna | Corpo | +5 | — | Inteligência 3 | 8 | Na sua luta, quem está de fora joga só 1 carta |
| Zōri do Nurarihyon | Pés | +2 | +1 Fuga | Agilidade 3 | 8 | Entrar em sala já visitada e vazia rende 2 cartas |
| Daruma Caolho | Amuleto | +3 | — | Força 3 | 8 | +2 Poder na sua luta por luta seguida sem vencer, até +6 |
| Crystal do Viajante | Amuleto | +3 | +2 Agilidade | — | 8 | Na hora da porta, vá a qualquer sala do mapa |

- **Porta do Inferno:** a metade é arredondada para cima.
- **Coroa do Rei Que Não Morreu:** numa derrota, você fica no nível -6. Na névoa, vai para a sala aberta mais próxima. Quando a última fileira fecha, não há para onde ir, e ela não salva.
- **Olho do Dragão em Luto** e **Cofre do Rei Avarento:** valem nas lutas da sua vez, não quando você ajuda. O ouro dobrado entra no que se pode prometer.
- **Língua da Última Víbora:** contam as marcas de Honra e de Desonra, em qualquer modo.
- **Mortalha do Primeiro Deus:** vale também nas derrotas de quem ajuda, se a pessoa sobreviver.
- **Contrato da Meia-Noite:** cada nível comprado custa 7 de ouro.
- **Raio de Zeus:** vale na sua vez, enquanto ninguém luta ao seu lado. Cartas jogadas por outros a seu favor não atrapalham.
- **Égide de Atena:** a metade é arredondada para baixo. Não muda monstros soltos nem fantasmas.
- **Elmo de Hades:** vale nas lutas da sua vez, em qualquer rodada.
- **Couraça de Hefesto:** não vale para vender a própria couraça.
- **Sandálias de Hermes:** são 2 cartas se houve luta e 3 se não houve.
- **Cinto de Afrodite:** vale para as lutas da sua vez. Quem ajuda não sai do lugar.
- **Khopesh de Sekhmet:** vale nas lutas da sua vez, com ou sem ajuda. Conta o Poder escrito no monstro, sem fraqueza nem cartas, e basta um monstro desse tamanho na luta.
- **Livro de Thot:** dispensa o status que a fraqueza pede. Vale também quando você ajuda. Monstro sem fraqueza continua sem ela.
- **Máscara de Anúbis:** você ganha uma marca de Honra e uma de Desonra, e o acordo segue o que escolheu. Se o tempo acabar, não há marca.
- **Peitoral de Rá:** o ouro chega quando a sua vez começa, antes de se preparar.
- **Patas de Bastet:** nenhuma armadilha pega você. O nível não pode ser o último.
- **Escaravelho de Khepri:** são 3 cartas por luta, sua ou dos outros. Na Escuridão, quem está fora da luta continua sem jogar.
- **Muramasa, a Sedenta:** contam todas as lutas que você venceu na sua vez, desde o começo da partida, mesmo antes de achar a espada.
- **Leque do Tengu:** conta a Agilidade total, com itens, marcas, bênçãos e maldições. Vale sempre, também quando você ajuda.
- **Máscara do Rei Oni:** a metade é arredondada para cima. O prêmio dos monstros soltos continua inteiro. Não muda o monstro da sala.
- **Manto da Yuki-onna:** não limita você, quem ajuda nem os fantasmas. Vale também contra quem usa o Escaravelho de Khepri.
- **Zōri do Nurarihyon:** vale para a entrada e para as salas que ainda não ganharam nada novo. As cartas se somam às do fim da vez.
- **Daruma Caolho:** contam derrotas e fugas nas lutas da sua vez. Vencer zera a conta. Soma com o segundo fôlego.
- **Crystal do Viajante:** além das portas da sua sala, você pode escolher qualquer sala que apareça no mapa, explorada ou atrás de uma porta conhecida. Não leva a salas tomadas pela névoa nem à sala de um Bletzanar já avistado: até ele, só andando. Quem foge ou perde volta para a sala de onde viajou.

### 13.5 Itens infernais

Só a Súcubo tem, um para cada espaço. Todos ajudam, e todos cobram algo em troca. Vendidos ou descartados, somem da partida.

| Item | Espaço | Poder | Bônus | Exige | Valor | Efeito |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Manto da Queda Macia | Corpo | +3 | +1 Força, +1 Fuga, -1 Inteligência | — | 5 | Derrota de 4 ou mais níveis custa só 2 |
| Aliança do Para Sempre | Amuleto | +1 | +1 Inteligência, +1 Fuga, -1 Força | — | 5 | Bênçãos e maldições que você recebe duram o dobro |
| Luva da Segunda Intenção | Mão livre | +2 | +2 Fuga, -1 Força, -1 Inteligência | — | 5 | Cartas de Poder que você joga valem +1 |
| Chifres de Segunda Mão | Cabeça | +3 | +1 Força, -1 Agilidade | — | 5 | Vitória rende +3 de ouro, derrota custa +1 nível |
| Adaga do Ciúme | Arma | +4 | +1 Agilidade, -1 Inteligência | — | 5 | +2 Poder na sua luta se alguém tem nível maior que o seu |
| Saltos da Má Decisão | Pés | +1 | +2 Fuga, +1 Agilidade, -1 Força | — | 5 | Cada fuga rende 1 carta; se falhar, custa 2 de ouro |

- **Manto da Queda Macia:** derrotas de 1 a 3 níveis custam o de sempre. Com a Porta do Inferno, vale o que custar menos.
- **Aliança do Para Sempre:** conta quem a veste na hora em que a bênção ou a maldição chega. Ouro e níveis continuam definitivos.
- **Luva da Segunda Intenção:** vale para os dois lados e em qualquer luta. Contra quem usa a Égide de Atena, o bônus entra antes da metade.
- **Chifres de Segunda Mão:** o ouro vem nas vitórias da sua vez e entra nos espólios, sem dobrar com o Cofre do Rei Avarento. O nível a mais vale para qualquer derrota sua, também quando você ajuda, e se soma depois de todos os limites e descontos.
- **Adaga do Ciúme:** só na luta da sua vez, e só conta quem está vivo. Se você passar à frente de todos, o bônus some.
- **Saltos da Má Decisão:** a fuga que falha cobra o ouro antes da derrota. Sem ouro, não cobra nada.

### 13.6 Itens astrais

Só o Menestrel Andarilho tem, um para cada espaço. Têm a força dos lendários, e a cor é a de um cristal verde-claro. Vendidos ou descartados, somem da partida.

| Item | Espaço | Poder | Bônus | Exige | Valor | Efeito |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Cajado das Mil Léguas | Arma | +5 | — | Força 3 | 8 | +1 Poder na sua luta a cada 8 salas abertas, até +4 |
| Lanterna da Última Estrada | Mão livre | +3 | — | Agilidade 3 | 8 | Ser o primeiro a abrir uma sala rende 3 de ouro |
| Chapéu de Quem Já Esteve Lá | Cabeça | +4 | — | Inteligência 3 | 8 | +4 no D20 contra armadilhas e maldições |
| Capa dos Quatro Ventos | Corpo | +5 | — | Força 3 | 8 | Derrota custa 2 níveis a menos, mínimo 1 |
| Botas de Sete Léguas | Pés | +2 | +1 Fuga | Agilidade 3 | 8 | Ser o primeiro a abrir uma sala rende 1 carta |
| Diário de Bordo Alheio | Amuleto | +3 | — | Inteligência 3 | 8 | Cada vitória na sua vez rende 1 carta |

- **Cajado das Mil Léguas:** contam as salas abertas por qualquer pessoa, a entrada também. Só vale na luta da sua vez.
- **Capa dos Quatro Ventos:** com a Porta do Inferno ou o Manto da Queda Macia, vale o que custar menos.
- **Lanterna e Botas:** uma sala que alguém já abriu não conta, mesmo que tenha algo novo.

### 13.7 Truques

Há 10 truques comuns, com 8 cópias cada no baralho, 9 raros, com 3, e 1 astral e 1 lendário, fora do baralho. A borda e o fundo da carta mostram a raridade.

**Comuns**

| Truque | Efeito |
| :-- | :-- |
| Oração de Última Hora | +2 de Poder a um dos lados |
| Vinho de Missa Negra | +3 de Poder a um dos lados |
| Cadarço Amarrado | -5 na fuga |
| Fingir de Morto | +6 na fuga |
| Moedas dos Olhos | +4 de ouro |
| Elogio Fúnebre Antecipado | +4 de Poder a um dos lados |
| Fundo Falso | Compra 2 cartas. Só na sua preparação |
| Sabonete Bento | Tira todas as suas maldições. Só na sua preparação |
| Fofoca de Cripta | A fraqueza de todos os monstros da luta vale, mesmo que ninguém tenha o status. Só se mudar alguma coisa |
| Etiqueta Trocada | A próxima venda desta vez rende +4 de ouro. Só na sua preparação. Duas somam na mesma venda, e o que não for usado se perde no fim da vez |

**Raros**

| Truque | Efeito |
| :-- | :-- |
| Fúria dos Insepultos | +5 de Poder a um dos lados |
| Quem Trancou a Porta? | -8 na fuga |
| Herança Suspeita | +7 de ouro |
| Pacto de Rodapé | +1 nível, menos o último |
| Gorjeta do Carrasco | +1 tesouro no prêmio, se o dono da sala vencer |
| Café de Velório | +6 de Poder a um dos lados |
| Pé de Cabra | Na luta de outra pessoa que esteja sem ajuda: se ela vencer, você leva 1 dos tesouros, sorteado. Não vale se não sobrar tesouro para levar |
| Túnel do Coveiro | Garante a fuga desta luta, sem dado. Dá para usar ao fugir ou antes da luta, e aí só conta se ela for perdida |
| Troca de Covas | Você e outra pessoa trocam de sala, de qualquer distância. Só na sua preparação |

- **Troca de Covas:** a outra pessoa precisa estar viva e em outra sala. Não funciona se a sala de um dos dois tiver aviso de névoa. Ninguém pode recusar. A troca não abre sala, não acorda monstro e não rende nada: depois dela, você escolhe uma porta da sala nova, como sempre.

**Astral**

| Truque | Efeito |
| :-- | :-- |
| Invocação do Menestrel Andarilho | Chama o Menestrel Andarilho (seção 10), e você leva 1 dos 6 itens astrais. Só na sua preparação. No máximo uma vez por partida |

**Lendário**

| Truque | Efeito |
| :-- | :-- |
| Porta para Lugar Algum | Vence a luta na hora: os monstros somem, e o prêmio fica. Não vale contra Bletzanar |

- **Porta para Lugar Algum:** qualquer pessoa que possa jogar cartas na luta pode usá-la, e ela conta no limite de cartas. A luta acaba ali, com vitória do dono da sala: níveis, ouro e tesouros normais, e o combinado com quem ajudou continua valendo. Ninguém responde depois dela.
- **Onde sai:** só nos baús, com 2% de chance por vitória, no lugar de um tesouro, e no máximo uma vez por partida. A mesa inteira fica sabendo. Some da partida ao ser usada, vendida ou descartada.

### 13.8 Bênçãos

A chance é a de sair esta, quando vem uma bênção.

| Bênção | Efeito | Chance |
| :-- | :-- | :-- |
| Bênção do Touro | +1 de Força | 10% |
| Bênção da Coruja | +1 de Inteligência | 10% |
| Bênção do Gato | +1 de Agilidade | 10% |
| Bênção do Covarde | +1 de Fuga | 10% |
| Bênção da Lâmina | +1 de Poder | 10% |
| Bênção dos Carregadores | +2 de Poder | 5% |
| Bênção de Todos os Santos | +1 de Força, Inteligência e Agilidade | 5% |
| Bênção da Esmola | +2 de ouro | 14% |
| Bênção da Bolsa Gorda | +4 de ouro | 10% |
| Bênção do Testamento | +6 de ouro | 5% |
| Bênção do Degrau | +1 nível | 10% |
| Bênção da Ascensão | +2 níveis | 5% |

### 13.9 Maldições e papiros

Cada maldição tem um papiro com o mesmo efeito, e todos os papiros têm a mesma chance de sair. A chance da tabela vale para as portas.

| Maldição | Efeito | Para resistir | Chance |
| :-- | :-- | :-- | :-- |
| Maldição do Enfraquecimento | -1 de Força | D20 + Força: 12 | 14% |
| Maldição da Burrice | -1 de Inteligência | D20 + Inteligência: 12 | 14% |
| Maldição da Preguiça | -1 de Agilidade | D20 + Agilidade: 12 | 14% |
| Maldição da Lâmina Cega | -2 de Poder | D20 + Força: 13 | 10% |
| Maldição do Bolso Furado | -2 de ouro | D20 + Inteligência: 11 | 14% |
| Maldição do Dízimo Atrasado | -4 de ouro | D20 + Inteligência: 12 | 10% |
| Maldição do Agiota Morto | -6 de ouro | D20 + Inteligência: 13 | 5% |
| Maldição da Falência | Perde todo o ouro | D20 + Inteligência: 14 | 5% |
| Maldição do Tropeço | -1 nível | D20 + Força: 12 | 10% |
| Maldição da Queda Livre | -2 níveis | D20 + Força: 14 | 5% |
