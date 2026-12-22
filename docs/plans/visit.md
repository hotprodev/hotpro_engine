# Motor novo: visita e identidade

Decisões do dono em 20/12/2026. Fonte para desenhar o schema; não reabrir sem perguntar.
Medições: banco local (espelho de produção), 19/11 a 19/12/2026, sem bot.

> **21/12, revisão geral pedida pelo dono** ("estou achando esse modelo estranho... propor algo
> mais estruturado"). Proposta em `model.html` (mesma pasta), **sem resposta dele ainda**. Se for
> aprovada, substitui este arquivo: visita volta a ser uma ida (nova com outro cookie, 30 min
> parado, ou troca de conta, IP, navegador, sistema, hardware ou fuso; vazio preenchido completa
> a mesma), imutável; outro navegador = outro cookie = outra visita, e o que junta é o
> `device_id`. A regra de junção "mesmo navegador" separa Safari e Chrome do mesmo iPhone:
> medido em contas com 2 navegadores, o hardware coincide em 67 de 73 pares no iPhone, 13 de 49
> no Android e 5 de 13 no Windows; tirar o navegador da regra está em avaliação; atualização de versão (navegador ou sistema) mantém cookie e
> `device_id`, a visita seguinte aponta para a versão nova e não leva marca; **mesmo cookie em
> vários aparelhos:** nome de navegador/sistema NÃO marca sozinho (5 meses: 97 cookies com 2
> nomes, 74 Brave+Chrome, 10 DuckDuckGo+Chrome; 54 com 2 sistemas, 45 "site para computador"; 2
> headless reais). Marca: modelo diferente, hardware incompatível com páginas simultâneas,
> headless (fortes); fabricante de GPU diferente, hardware nunca medido com muitas páginas
> (médios). Ficha de voto: 2.292 cookies com 2+ votos, 1 com modelo diferente (2 Galaxy em 2m20s,
> mesma GPU e tela), 7 só com o texto da GPU diferente no mesmo aparelho. Visita aberta é buscada
> pelo conjunto de campos, não pela última do cookie. Script que finge o mesmo aparelho ou descarta
> o cookie: só por comportamento (painel de cópia). Medição por visita e
> recibo preso ao navegador: DECIDIDOS, ver a seção logo abaixo; saem `combination`, `cookie_origin`, `cookie_flag`, `visitor`, `cookie_visitor`;
> entram `cookie.device_id` e `device_link`; `browser`, `os` e `device_model` CONTINUAM catálogos próprios
> com versão, e a visita aponta para eles (fundir no `user_agent` foi erro meu: 92% das visitas
> de Android têm texto que serve a várias versões do sistema, e um texto serve a 641 modelos;
> o valor real vem à parte, nos Client Hints); `human_proof_id` vira `cookie.human_proof_at`. Quatro áreas: identidade,
> atividade, conteúdo, conta. Tabela do sistema guarda só `visit_id`, nunca IP ou aparelho.
> Medido (19/11 a 14/12): de 82.020 visitas, 3.734 são troca de IP em menos de 30 min, 1.321
> entrada na conta e 18 troca de conta.

## Decidido em 21/12: medir a cada visita e recibo preso ao navegador

Dono: "vamos medir o hardware / model no começo de cada visita, ok para o 2 também". Valem com
qualquer desenho das tabelas.

**1. TUDO é medido no começo de cada visita** (dono, em seguida: "precisa medir tudo no começo:
hw, model, os, browser, enfim"). Dois momentos:

| Momento | O que | Campos da `visit` |
| --- | --- | --- |
| No pedido, na hora, pelo servidor | IP, rede e operadora, texto do navegador, ordem dos cabeçalhos, origem, página de entrada, robô | `ip`, `network_id`, `user_agent_id`, `header_set_id`, `referrer_url`, `traffic_source`, `entry_path`, `bot_id` |
| Pelo navegador, segundos depois, num envio só | navegador real e versão, motor, sistema real e versão, modelo, hardware, fuso | `browser_id`, `detected_engine`, `os_id`, `device_model_id`, `hardware_id`, `timezone` |

- `browser_id` e `os_id` já nascem com o que o pedido declara. **A primeira medição da visita
  corrige o declarado, sem abrir outra visita** ("Android 10" do texto congelado vira "Android 16").
  Depois de medida, valor diferente abre outra visita. Versão congelada no texto (Android 10,
  Windows 10, Mac 10.15.7, iOS 18.6/18.7) conta como "não sei", nunca como versão.
- `detected_engine` VOLTA para a `visit` (dono, 20/12: "Sim, inclui"); eu tinha perdido o campo na
  revisão geral. Declarado Chrome com motor de Firefox = texto fabricado.
- No catálogo `user_agent` ficam só `id` e `text`; navegador, sistema e modelo são da visita.
- Versão do sistema que continua vazia hoje (06 a 13/12): Android 2,9%, Windows 11,9% (quase todo
  Firefox), Mac 57,6% (Safari e Firefox não informam). iPhone: 9,5% dizem iOS 18.x; no Safari 26+ a
  versão real sai da versão do Safari. (Os "13% no Android" que eu disse antes incluíam 04 e 05/12,
  antes de a coleta entrar no ar.)
- FingerprintJS continua fora desta medição: uma vez por cookie, depois do aceite.
- Hoje: uma vez por navegador (`kp_fp_enriched_v4` no localStorage) e na hora do voto.
- O servidor devolve o id da visita. O navegador guarda "medi para a visita X". Se a anotação
  local não é a da visita atual, mede. A mesma regra cobre visita nova E cookie copiado: o segundo
  aparelho recebe a mesma visita, não tem a anotação, mede, e a diferença abre outra visita. Se só
  o servidor pedisse a medição em visita nova, o segundo aparelho passaria sem ser medido.
- Vazio preenchido completa a visita. Valor diferente abre outra, e a página que esse aparelho já
  tinha aberto passa para a visita certa.
- Hardware = tela, placa de vídeo, núcleos, memória e toque. Sem canvas. Num momento ocioso, depois de a página abrir: ligar a placa de vídeo pode custar de 1
  a 2 s (comentário em `src/lib/fingerprint.ts`), e isso não pode pesar no toque.
- Modelo: no Android vem do navegador (Firefox e Brave não informam); no iPhone é deduzido da tela
  e fica na família, não no modelo exato; no computador não existe.
- A chave do `hardware` usa fabricante + modelo da placa, e não o texto cru: o mesmo aparelho manda
  "ARM Mali-G57" e "ANGLE (ARM, Mali-G57…)" (7 de 2.292 cookies com 2+ votos).
- Cobertura medida na PRIMEIRA visita de cada cookie (05 a 13/12): hardware em 99,5% no Android,
  94,2% no iPhone, 99,7% no Windows, 97,7% no Mac. No iPhone, visita de menos de 5 s cai para
  82,4%. Modelo no Android: 94%.

**2. Recibo dos 18+ preso ao navegador.**
- O recibo assinado leva o texto do navegador sem versões (o `uaFingerprint` de hoje). Texto
  diferente: não vale, e a tela dos 18+ volta. Sem coluna nova.
- Atualizar a versão não derruba. "Ver site para computador" derruba, como já acontece hoje.
- Recibo recusado por isso não vira marca sozinho.

## Quando nasce uma linha em `visit` (FECHADA pelo dono em 21/12: "Sim, fecha")

Vale esta regra, com o acréscimo de "A visita grava TODO MUNDO"; as duas substituem qualquer outra
neste arquivo. Pressupõe a `visit` do `model.html` (23 campos, sem a tabela `combination`).

A cada página aberta, o servidor procura uma visita com o mesmo cookie, a mesma conta, o mesmo IP,
o mesmo navegador, sistema, modelo, hardware e fuso, com atividade há menos de 30 minutos.
**Achou: continua nela** (atualiza `last_seen_at`). **Não achou: cria outra.** Procura pelo conjunto,
não pela última do cookie: Wi-Fi → 4G → Wi-Fi em menos de 30 min volta para a primeira.

Cria: outro cookie (primeira vez, outro navegador, aba anônima, cookie apagado); 30 min sem
atividade; outro IP; outra conta; saída da conta; navegador, sistema, modelo, hardware ou fuso
diferente do já medido.
Não cria: outra página, recarregar, outra aba do mesmo navegador; entrar na conta; a primeira
medição; trocar o idioma; aceitar os 18+.

Quatro pontos confirmados por ele:
1. Janela de 30 minutos (ele tinha dispensado mais cedo em 21/12; voltou com esta regra).
2. Sair da conta abre outra visita: de valor para vazio, senão as páginas seguintes ficariam no nome
   da conta. 50 casos em 82.020 visitas (19/11 a 14/12).
3. Atividade = página aberta ou ação registrada em `interaction`. Aba aberta parada não conta.
4. SUBSTITUÍDO no mesmo dia: a linha nasce no primeiro pedido, com ou sem cookie. Ver "A visita grava TODO MUNDO".

Volume medido em 20/12, com a janela de 30 min, em 30 dias: 92.937 linhas, contra 82.316 hoje. Só gente
depois do aceite; robôs e quem para na tela dos 18+ somam a isso.

## Regras do `device_id` (FECHADAS pelo dono em 21/12: "Sim, fecha")

Substituem as regras de junção do visitante mais abaixo. Pressupõem `cookie.device_id` e
`device_link` no lugar de `visitor` e `cookie_visitor`.

Aplicadas nos dados reais de 14/07 a 14/12 (contas sem admin). Casos em `model.html`, parte 5c.
- Só compara cookies que entraram na MESMA conta (5.412 de 298.714 cookies; os outros ficam com um
  aparelho cada). Roda quando a visita tem conta e medição; o `device_id` novo é o do cookie mais
  antigo, e a `device_link` guarda o motivo.
- Android: mesmo código de modelo. Sem modelo: placa normalizada + núcleos + memória + tela, ou igual
  ao de um cookie com modelo (se for um só). A tela não vale quando há modelo (zoom de exibição muda).
- iPhone: mesma tela. **Safari em aba anônima inventa a tela**: devolve 320x568, 375x667, 390x844 ou
  414x896, a primeira que cabe a largura real (WebKit, `screenSizeForFingerprintingProtections`).
  414x896@3, 375x667@3 e 320x568@3 no Safari = tela inventada; liga ao único iPhone real daquele
  tamanho na conta; se houver dois, fica à parte; se não houver, junta as inventadas entre si.
- Windows e Mac: placa normalizada + núcleos + memória, sem tela. Safari e Firefox no Mac: hardware exato.
- Não junta: Brave (inventa núcleos, memória e às vezes tela) e Firefox no Android e Windows ("or similar").
- Trava: versão do sistema voltou atrás entre dois cookies = dois aparelhos.
- Contas diferentes nunca se juntam por hardware. Mesmo IP + hardware + minutos = suspeita em
  `account_link`, nunca `device_id`.
- Resultado (cookies → aparelhos): iPhone 3.099 → 765; Android 1.664 → 1.172; Windows 609 → 472; Mac
  149 → 110. Junções: 425; com sinal de erro: 2 (1 iPhone, 1 Android), as duas pegas pela trava.
- Consequência para as marcas de cookie copiado: diferença de hardware no Brave não conta.

## A visita grava TODO MUNDO (FECHADA pelo dono em 21/12: "Sim, fecha")

"eu acho que devemos gravar tudo e de todos inclusive de scripts e agentes que nao rodam js, mesmo que
os dados da visita sejam incompletos, mas com isso teremos uma visao centralizada de tudo". Decidido.
Substitui o ponto 4 da regra acima (a linha só nascia com o cookie devolvido) e a pergunta sobre
começar depois do aceite dos 18+: a visita começa no primeiro pedido, inclusive na tela dos 18+.

Desenho, confirmado por ele com o `visitor_type` e os limites:
- **Quem cria é o servidor, no primeiro pedido de página**, sem esperar cookie nem script. O navegador só completa.
- **Com cookie:** vale a regra acima. **Sem cookie:** mesmo IP + mesmo texto de navegador + mesmos
  cabeçalhos, com atividade há menos de 30 min.
- **Quando o cookie volta, completa a mesma visita.** O cookie assinado leva o número da primeira
  página: se a visita sem cookie já ficou com outra pessoa (mesma rede e mesmo texto), abre outra e
  leva a página junto. A tela dos 18+ faz um sinal leve que devolve o cookie, o que separa
  "chegou e desistiu" de "script". Medição do aparelho continua só depois do aceite.
- A tabela `cookie` continua só com cookie devolvido (raspador não cria um cookie por pedido).
- **`visitor_type` na `visit`** (campo novo, 23 no total): `unknown` ao nascer; `person` com o recibo dos
  18+ ou conta; `bot` se o texto casa com o catálogo; `tool` para curl, bibliotecas e afins. Toda
  estatística de gente filtra `person`. `person` = passou da tela, não é prova de humano.
- **`page_view.result`**: `served`, `age_screen`, `blocked`, `not_found`, `redirect`. Bloqueado e sondagem também gravam.
- **Fora:** imagens e APIs. Seguem nos contadores.
- **Pedido de dados do próprio site** (1,57 milhão em 7 dias): ver a revisão logo abaixo.
- Gravação em lote, numa fila na memória, nunca segurando a página (o envio avulso de hoje perde dado
  sob carga). `page_view` dividida por mês desde o início.
- **Limite em ataque (dono, 21/12: "num ataque podemos colocar rate limite").** Conta VISITAS NOVAS
  SEM COOKIE a cada 5 minutos, não pedidos, e nunca só por IP (no ataque de 02/08 foi 1,27 pedido por IP):
  50 por operadora, 50 por user agent, 150 no site inteiro. Quem tem o recibo dos 18+ ou conta, e robô
  conferido, não entra na conta nem é barrado.
  Passou do limite: (a) resposta: rede de hospedagem recebe 429; operadora de internet comum continua
  recebendo só a tela dos 18+, para não barrar gente nova; (b) registro: uma visita por operadora +
  user agent a cada 5 min, sem IP, com a marca `grouped`; a quantidade exata fica nos contadores.
  Medido (06 a 13/12, telas de 18+ por 5 min, 2.301 janelas): site mediana 11, p99 35, máximo 527,
  2 janelas acima de 150. Por operadora, só a Amazon (523) e a Microsoft (120) passaram de 50;
  o maior pico de operadora brasileira foi 29 (Claro). Limites configuráveis no admin.
- Os contadores em memória continuam, porque são eles que bloqueiam na hora.
- `network` e `user_agent` recebem linha de qualquer um. A conferência de robô por DNS reverso tira
  os IPs das visitas `bot`.

Medido (07 a 13/12, 7 dias, páginas sem pré-carregamento): 512.581, sendo gente 297.598, robôs de
busca 170.545, tela dos 18+ 24.275, bloqueadas 13.290, outras 6.873. Por mês: 2,2 a 3,3 milhões de linhas
em `page_view` (o teto soma os cliques dentro do site), estimativa de 0,4 a 1 GB (o banco inteiro tem 3 GB hoje).
Cegueira de hoje: o servidor só grava a PRIMEIRA vez que cada texto de robô aparece no processo
(`_seenUa` em `proxy.ts`). Bing: 145.026 páginas e 35 visitas gravadas; Google: 20.112 e 61.
Pior ataque medido (02/08/2026): 69.511 IPs e 88.491 pedidos em 24 h = 69 mil visitas num dia, contra
~3 mil por dia de gente. Cabe em lote.
Ponto jurídico: agora há IP de quem não aceitou os 18+ (todos os pontos jurídicos estão em `legal.html`).

## Quem escreve cada linha (FECHADA pelo dono em 21/12, depois do protótipo: "fecha a parte 2c")

Pedido dele: "pode influenciar na estrutura das tabelas além do comportamento do proxy.ts".

**Corrige o que eu disse antes.**
- "O servidor não distingue pré-carregamento de clique" está errado. (a) `skipProxyUrlNormalize: true`
  deixa o `proxy.ts` ver `next-router-prefetch` (doc do Next 16.5); (b) o pré-carregamento completo
  (`prefetch={true}`) não manda esse cabeçalho, mas o site já marca todos com `x-kp-prefetch`
  (`src/instrumentation-client.ts`), hoje só para o log do Traefik; o `proxy.ts` não o lê.
- `visit.background_requests` RETIRADO. A `CopyActor` já conta perfis DISTINTOS por recibo e dia, com o
  pré-carregamento (`profiles`) e sem ele (`profilesRead`): mede cópia melhor que o total de pedidos. O
  recibo de 21.836 pedidos já aparece nela: até 378 perfis distintos num dia (p99 = 159), sem conta.

**Achado que muda a estrutura:** clique em página já pré-carregada não chega ao servidor (`staleTimes` 60 s /
300 s). Então nenhum lado vê tudo: script sem JS só o servidor vê; clique dentro do site só o navegador vê.

Os dois escrevem em `page_view`:
| Situação | Quem cria a linha | `browser_seen_at` |
| --- | --- | --- |
| Página aberta pelo endereço, por gente | servidor | o navegador confirma em seguida |
| Clique dentro do site | navegador | já nasce preenchido |
| Script, robô, bloqueado | servidor | vazio |
| Pré-carregamento com recibo | ninguém (só a tabela de cópia) | — |
| Pedido de dados sem cookie e sem recibo | servidor, `blocked` | vazio |

Tabelas:
1. `page_view`: `id`, `visit_id`, `at`, `path`, `result`, `browser_seen_at` (NOVO), `flags`. Página vista por
   gente = `browser_seen_at` preenchido. É esse o número que a anunciante vê. Também separa quem
   desistiu na tela dos 18+ (confirmou) de script (não confirmou), sem campo novo na `visit`.
2. `result = not_found`: o `proxy.ts` decide antes de a página existir e não sabe do 404. Quem marca é uma
   função própria (`missingPage()`: marca e chama o `notFound()`), mais uma rota que pega endereço
   desconhecido. NÃO pode ser o `not-found.tsx`: o Next o executa junto com toda página, e o protótipo marcou
   página boa como 404.
3. `visit`: nenhum campo muda (23). Regra nova: **dura no máximo 24 horas desde o começo**, sem fuso. O Bing
   fez pedidos em todas as 2.016 janelas de 5 min da semana, e a visita dele nunca terminaria. Em gente:
   24 de 93.096 visitas passaram de 24 h.
4. `visit` tem de existir antes de curtida, voto ou comentário (`interaction.visit_id`). O id nasce no
   `proxy.ts` (TSID, sem banco) e a ação garante a linha antes de gravar; inserir duas vezes não duplica.
5. `page_view` dividida por mês pelo próprio `id` (o TSID já contém a hora), senão a chave teria de
   incluir a data. O Prisma não cria tabela dividida: a migração é escrita à mão.

`proxy.ts` do motor novo: decide, gera os ids, passa os dois ids para a página em cabeçalhos internos
(apagando os que vierem de fora), põe na fila. Não consulta o banco por pedido. As visitas abertas ficam
na memória e são recarregadas do banco quando o servidor sobe.
- O marcador de pré-carregamento é declarado pelo navegador: só serve para NÃO contar página, nunca para
  liberar ou deixar de gravar quem não tem cookie.
- Recibo vencido com a aba aberta não é script: a regra exige sem cookie E sem recibo.

Volume de `visit`: entre 93 mil (só gente) e ~250 mil por mês. O teto conta cada recusa como uma visita.

**Protótipo (21/12, Next 16.5.3, build standalone, Postgres 18, fora do projeto).** Os campos não mudaram.
- Memória: o `proxy.ts`, as páginas, as APIs e o `instrumentation.ts` enxergam a mesma memória, no build e no
  `next dev`, SÓ pelo `globalThis`. Cada um tem a sua cópia do módulo; variável de módulo não compartilha.
  O loopback de hoje deixa de ser necessário para isso.
- Navegador real: clique em página pré-carregada = 0 pedidos ao servidor, e a linha foi criada pelo
  navegador; clique normal = 1 linha, sem repetir. O relato do navegador é "confirma ou, se não houver, cria".
- Casos que passaram: python, falso Chrome, robô, imitação de pré-carregamento (403 e gravado), duas
  pessoas na mesma rede com o mesmo texto, desistente, Wi-Fi > 4G > Wi-Fi, id falso vindo de fora.
- Curtida antes do lote: sem garantir a visita, o banco recusa (chave estrangeira); garantindo, grava.
- Dois servidores no ar por 8 s, pedidos sorteados (200 pessoas, 50 scripts = 250 visitas certas):
  só memória 399 + 100; lendo o banco ao subir 332 + 68; lendo a cada lote 315 + 56; **com a visita também no
  cookie assinado 203 + 51 e 202 + 54, sem perder página**. Regra: o cookie leva o número da primeira
  visita, o da atual e o resumo de IP + texto; o outro servidor adota, e o banco separa se já for de outro.
- Registro ruim travou a fila inteira na primeira versão (491 de 2.849 páginas gravadas). Obrigatório: lote
  com erro é dividido até achar o registro ruim, e só ele é descartado. Limpar o que vem de fora (`\u0000`).
- Servidor morto de repente: perde até 1 lote (175 de 1.504 páginas, lote de 1 s, ~290 páginas por segundo). Ao voltar,
  60 de 60 pessoas continuaram na mesma visita. Banco fora do ar por 6 s: 300 de 300 páginas servidas e
  gravadas depois.
- Custo: cerca de 0,08 ms por página. 20 mil IPs em 11 s: 0 erros, lote mais lento de 200 ms.
- Não provado: o SIGTERM real do Linux (no Windows foi simulado, sem perda). Conferir no primeiro deploy.
- Faltou no protótipo: tirar da memória as visitas encerradas, e o limite de ataque.

Em aberto: a tabela de cópia por dia e cookie (como hoje) ou por visita, quando detalhar segurança.

## Nomes

Inglês, por extenso, snake_case, sem prefixo de marca e sem sigla.

| Nome | Significa | No projeto atual |
| --- | --- | --- |
| `cookie_id` | id que o servidor grava no cookie deste navegador | `kp_did` |
| `human_proof_id` | id do comprovante da checagem de humano | `kp_ct` (sem id hoje) |
| `browser_id` | catálogo: navegador **declarado** (Chrome 131) | `Browser` |
| `os_id` | catálogo: sistema declarado | `Os` |
| `device_model_id` | catálogo: modelo do aparelho | `DeviceModel` |
| `hardware_id` | catálogo: tela, placa de vídeo, processador | `Hardware` |
| `network_id` | catálogo: rede do IP, operadora e tipo | `Network` |

Não existem no motor novo: `kp_dfp`, `DeviceFingerprint`, `IpRegistry`, `UaRegistry`,
`HeaderProfile`, `Device`, `DeviceLink` (decisões de 05/12).

## `cookie_id`

- TSID: `bigint`, ordenado por tempo, data de criação embutida.
- O cookie leva o id + assinatura do servidor; validade de 400 dias; criado pelo servidor.
- O servidor confere a assinatura e recusa valor que não emitiu, sem consultar o banco.
- Segredo derivado do segredo de login. Sem variável de ambiente nova.
- Cada domínio tem o seu cookie: o mesmo navegador tem um `cookie_id` por site.

## `human_proof_id`

Comprovante da checagem de humano (o `kp_ct` de hoje), emitido no aceite do consentimento.

- Cada comprovante tem id próprio (TSID); a hora de emissão sai do id.
- O `cookie_id` vai sempre dentro do comprovante assinado; o servidor compara os dois em
  todo pedido, sem banco. Comprovante com outro cookie = copiado (sinal principal).
- A visita grava `human_proof_id`; vazio = sem comprovante. Evento, voto e ação não repetem
  o dado: leem pela visita.
- **Sem tabela de comprovantes** (dono, 20/12): a primeira visita que o apresenta já tem IP,
  rede, navegador e cookie. Emissão sem visita é só um contador.
- **Sem regra por contagem de redes.** Medido: dos 2.909 cookies com 3+ visitas em 30 dias,
  85% aparecem em 2+ redes, 27% em 5+, 2,3% em 20+ (máximo 125). Por operadora: 52% em 2+,
  1,9% em 5+ (máximo 8). Uso simultâneo em lugares diferentes é calculado na leitura.
- Hoje: a hora de emissão falta em 13% dos eventos com comprovante e o cookie de emissão só
  está em 16% (71.805 de 448.128 em 30 dias).

## Tabela `visit`

| Coluna | O que é | Abre visita nova? |
| --- | --- | --- |
| `id` | TSID criado pelo servidor; o navegador nunca informa | — |
| `combination_hash` | resumo numérico das 8 colunas que abrem visita; um índice só, e a chave da trava | — |
| `site_id` | kinkspro ou dosevip | sim |
| `cookie_id` | cookie próprio | sim |
| `user_id` | conta logada, ou vazio | sim |
| `ip` | endereço exato | sim |
| `user_agent_id` | texto que o navegador declara | sim |
| `hardware_id` | medido no navegador | sim |
| `timezone` | fuso do navegador | sim |
| `human_proof_id` | id do comprovante de humano, ou vazio | sim |
| `browser_id`, `os_id`, `device_model_id` | derivados do user agent | cobertos por ele |
| `network_id` | derivado do IP | coberto por ele |
| `header_set_id` | ordem dos cabeçalhos, só do pedido de navegação | não |
| `detected_engine` | motor medido por script; preenchido depois | não |
| `started_at`, `last_seen_at` | horário absoluto, sem fuso na gravação | 30 min de inatividade |
| `entry_path` | primeira página, sem domínio | — |
| `locale` | idioma da entrada: `pt`, `en`, `es` | não |
| `referrer_url`, `referrer_host` | de onde veio | — |
| `traffic_source` | origem classificada pelo servidor: `google`, `bing`, `x`, `instagram`, `whatsapp`, `link_page`, `internal`, `direct`, `other` | — |
| `page_count` | páginas abertas | — |
| `signed_in_at`, `signed_out_at`, `sign_in_method` | entrada e saída da conta | — |
| `bot_id` | qual robô, pelo catálogo; vazio para pessoa | — |
| `acting_admin_id` | admin que está navegando como outra conta; vazio no uso normal | — |

(Substituída pela seção "Quando nasce uma linha em `visit`".) Regra do servidor: monta a combinação; se existe visita dela vista há menos de 30 minutos,
atualiza `last_seen_at`; senão cria outra, com trava curta por combinação (duas abas
abrindo juntas não duplicam).

Regras da revisão geral (dono, 20/12: "Sim, aplica"):
- **Vazio para preenchido completa a mesma visita.** `hardware_id` e `timezone` chegam
  depois de a página abrir, `human_proof_id` só depois do aceite, `device_model_id` quando o
  navegador manda o modelo. Só a troca de um valor por outro abre visita nova. O
  `combination_hash` é recalculado quando a coluna é preenchida.
- **Cookie só vale quando volta.** O servidor manda o cookie na primeira resposta, mas o
  `cookie_id` só é gravado na visita quando chega num pedido seguinte. Enquanto não volta, a
  visita fica com `cookie_id` vazio e é agrupada por `ip` + `user_agent_id`. Robô confirmado
  é agrupado por `bot_id` + `ip`. Sem isso, cada pedido de um rastreador viraria um cookie e
  uma visita (hoje robô quase não vira visita: 803 linhas em 30 dias).
- `acting_admin_id` preenchido tira a visita de toda conta de fraude, ranking e ligação
  entre contas.
- Prazos de retenção: ver a seção Retenção.

Não existe coluna `day`. "Visitas por dia" = `started_at` convertido na leitura.

Fora da visita: ids de impressão digital, tela e densidade, idioma do navegador, tempo na
página, lista de ações (cada ação grava o `visit_id` no registro de interações).

Declarado × medido: `browser_id` contra `detected_engine` e `header_set_id`, comparado na
leitura.

## Tabela `page_view`

Uma linha por página aberta: `visit_id`, `at`, `path`, marcas de comportamento (raspagem,
sondagem do admin). Só inserção; apagada por idade. Substitui a lista de 50 caminhos dentro
da visita (2.964 visitas passaram de 50 em 30 dias; 907 mil páginas no mês).

## Medições

| Combinação | Linhas em 30 dias |
| --- | ---: |
| cookie + dia | 70.071 |
| + conta | 71.526 |
| + rede | 78.500 |
| + IP exato | 80.857 |
| + user agent | 80.914 |

Hardware e fuso somam menos de 10 linhas hoje, mas são herdados do navegador em 99,9% das
visitas; medidos por visita, o número sobe (6% na ficha do voto).

| Janela de inatividade | Visitas | Contra hoje (82.316) |
| --- | ---: | ---: |
| 30 minutos (escolhida) | 92.937 | +13% |
| 1 hora | 89.446 | +9% |
| 2 horas | 86.714 | +5% |
| 6 horas | 83.317 | +1% |
| 24 horas | 79.342 | −4% |

## Tabela `cookie_identifier`

Ideia do dono: vários ids ligados ao mesmo cookie, para reconhecer o mesmo visitante por um
ou por outro, sem custo. Fechada por mim a pedido dele ("fecha o cookie_identifier", 20/12).

Um fato por linha: "este cookie recebeu este id, desta fonte".

| Coluna | O que guarda |
| --- | --- |
| `cookie_id` | o cookie medido |
| `provider` | `fingerprintjs` (todo cookie) e `fingerprint_pro` (juiz, casos escolhidos) |
| `provider_version` | versão da biblioteca que calculou |
| `value` | o id devolvido pela fonte |
| `confidence` | nota de 0 a 1, só nas fontes que dão |
| `components` | resumo de cada sinal medido (dono, 20/12: "Sim, inclui"); vazio nas fontes que só dão o id |
| `verified` | o servidor confirmou o valor direto com a fonte |
| `first_seen_at`, `last_seen_at` | primeira e última medição com esse valor |

- Chave: `cookie_id` + `provider` + `provider_version` + `value`. Índice por `provider` + `value`
  (achar outros cookies com o mesmo id).
- Só inserção e atualização do `last_seen_at`. Valor novo para o mesmo cookie e fonte = linha
  nova; o histórico é o que mede a estabilidade da fonte.
- `provider_version` existe porque atualizar a biblioteca muda todos os valores; sem ela, toda
  atualização pareceria "o visitante mudou".
- `verified`: `fingerprint_pro` (confirmado pela API de servidor, que não é cobrada) e
  `openfingerprint` (calculado no nosso container). `thumbmark` e `fingerprintjs` são
  calculados no navegador e podem ser forjados: nunca verificados.
- Fonte nova ou removida = valor novo em `provider`, sem mudar o banco.

Fontes no início (dono, 20/12: "começa menor"): **uma** biblioteca gratuita, mais o
Fingerprint Pro gratuito como juiz nos casos que ele escolher.

**A biblioteca de coleta é o FingerprintJS v5** (dono, 20/12: "Sim, troca"; antes ele tinha
preferido o ThumbmarkJS, e trocou depois de querer um comparador próprio no servidor).
Conferido na documentação: versão 5.3.0, MIT, 42 sinais, devolve `components` com o valor de
cada sinal, tem `hashComponents()` para montar id próprio e nota de confiança. Carregar com
`monitoring: false` (por padrão avisa o servidor deles em 0,1% das execuções).
ThumbmarkJS aberto é a reserva (tem WebRTC e vozes, que o outro não tem); se for usado,
desligar o `logging`, que por padrão baixa e roda script do servidor deles.
OpenFingerprint fica de fora como identidade; os 20 testes de automação dele são referência
para o `detected_engine`.

Direção do dono (20/12): comparador próprio no servidor, sem pagar serviço. O único juiz é
o Fingerprint Pro gratuito (1.000 por mês), para medir numa amostra quão perto o comparador
próprio chega. **A API do ThumbmarkJS saiu** (dono, 20/12: "Sim, tira"): um fornecedor a
menos, sem a dúvida sobre site adulto e sem mandar dado para mais uma empresa.
Só para registro, se um dia assinar um serviço para toda visita: ThumbmarkJS ~€ 82/mês,
Fingerprint Pro ~US$ 348/mês; no PC as duas mantiveram o id em aba anônima do Chrome; Safari
não testado.

Atenção aos nomes: "ThumbmarkJS" é uma biblioteca aberta (descartada como coleta, é só a
reserva) e também uma API paga (descartada como juiz). O dono se confundiu com isso; ao
citar, dizer sempre qual das duas.

`components`: um campo JSON com uma entrada por sinal. Valor pequeno (fuso, memória, número
de núcleos) vai como está; valor grande (canvas, lista de fontes, áudio) vai como resumo
curto, porque o comparador só precisa saber se é igual ou diferente. Sinal que falhou na
medição fica registrado como falha, não como vazio. Estimativa: ~1 KB por linha, ~55 MB por
mês com um cookie novo por linha; some junto com o cookie sem visita.

Coleta:
- Só depois do aceite do consentimento (visita com `human_proof_id`): poupa robô e quem sai
  sem aceitar, e deixa a medição pesada atrás do consentimento.
- Uma vez por cookie novo, com a página parada, uma biblioteca de cada vez, nunca bloqueando.
- De novo quando a versão da biblioteca muda, ou depois de 30 dias.
- O servidor diz ao navegador quais fontes coletar; a lista é configuração por site.
- `fingerprint_pro` só quando o servidor pede (quem o dono escolher), com contador mensal no
  servidor travado no limite do plano gratuito (1.000).
- Chega depois de a página abrir: não entra na visita nem abre visita nova.

Volume estimado: ~55 mil cookies novos por mês × 3 fontes gratuitas ≈ 165 mil linhas por mês.
Apagada junto com o cookie que ficou sem visita por N meses.

## Catálogos

Fechados por mim a pedido do dono ("fecha as colunas dos catálogos", 20/12), a partir dos
modelos `Browser`, `Os`, `DeviceModel`, `Hardware`, `Network`, `Asn`, `Bot`, `BotIp` de hoje
e do desenho de 05/12 para `UserAgent` e `HeaderSet`.

Regras comuns:
- Linha de catálogo é gravada uma vez. Nada de `last_seen` nem contador: a visita não
  escreve em catálogo a cada acesso.
- Id inteiro nos catálogos pequenos; TSID em `user_agent` e `header_set` (a data de primeira
  vez visto sai do id).
- Lista fechada de valores em minúsculas. (Tipo enum ou texto no banco: pendência do modelo
  de 22/11, não decidida aqui.)

### `user_agent`
| Coluna | O que guarda |
| --- | --- |
| `id` | TSID |
| `text` | o texto declarado, único |
| `browser_id`, `os_id`, `device_model_id` | o que foi extraído do texto |
| `device_type` | `phone`, `tablet`, `desktop`, `other` |
| `bot_id` | robô declarado no texto, ou vazio |
| `parser_version` | versão do leitor que extraiu; mudou o leitor, reprocessa |

Saem: nota e marcas de risco (calculadas na leitura), "não rastrear" (0 usos).

### `browser`
`id`, `name`, `major_version`, `engine` (`blink`, `webkit`, `gecko`), `kind` (`browser`,
`in_app`, `webview`, `headless`, `library`). Único por `name` + `major_version`.

### `os`
`id`, `family`, `name`, `version`. Único por `name` + `version`.

### `device_model`
`id`, `brand`, `code`, `name`, `type` (`phone`, `tablet`, `desktop`, `other`), `precision`
(`exact`, `family`, `generic`). Único por `brand` + `code`.
`device_model_reference` (`code`, `brand`, `name`): a lista do Google Play com os nomes
comerciais, carregada por migração; só consulta.

### `hardware`
| Coluna | O que guarda |
| --- | --- |
| `id` | inteiro |
| `key` | resumo da combinação, único |
| `screen_width`, `screen_height` | em pixels físicos, maior lado primeiro |
| `color_depth` | |
| `gpu` | o texto da placa de vídeo |
| `gpu_kind` | `real`, `software`, `basic`, `virtual`, `none` (decisão de 05/12) |
| `cpu_cores`, `memory_gb` | |
| `touch` | tem toque (decisão de 05/12) |

- Medido a cada visita por um script próprio e leve (sem canvas), porque está na combinação
  da visita. Não depende do FingerprintJS, que roda uma vez por cookie.
- Tela em pixels físicos e com o maior lado primeiro: girar o celular ou dar zoom não muda o
  `hardware_id` nem abre visita. A densidade (`pixel_ratio`) fica fora da chave.
- Uma função só classifica a placa (`gpu_kind`); hoje são 6 lugares com 4 listas.

### `network`
| Coluna | O que guarda |
| --- | --- |
| `id` | inteiro |
| `prefix` | único: o endereço inteiro no IPv4, o /64 no IPv6 (igual a hoje; eu tinha escrito /24 por engano) |
| `ip_version` | 4 ou 6 |
| `asn_number` | a operadora |
| `country`, `region`, `city` | |
| `kind` | `home`, `mobile`, `datacenter`, `vpn`, `relay`, `tor`, `cdn` |
| `flags` | marcas a mais, como `proxy` |
| `is_staff` | rede da equipe |
| `first_seen_at` | |

`kind` nasce preenchido na criação (operadora + inteligência de IP). Hoje está vazio em 92%.
Os cinco sim/não de hoje (relay, proxy, VPN, datacenter, Tor) viram `kind` + `flags`.

### `asn`
`number`, `organization`, `kind` (`mobile`, `fixed`, `hosting`, `vpn`, `relay`, `cdn`),
`country`, `is_relay_egress`, `never_escalate`, `home_zones`.

### `header_set`
`id` (TSID), `hash` (único, só dos cabeçalhos que identificam o navegador), `headers` (esses
cabeçalhos), `header_order`. Medido só no pedido de navegação. Sinais são calculados na
leitura. As 13 colunas soltas de hoje não têm leitor e saem.

### `bot`, `bot_ip` e `bot_ip_range`
`bot` e `bot_ip` portados como estão, em snake_case. `bot` ganha `id` inteiro, `slug` (o id
de texto de hoje) e de onde vem a confirmação (faixa oficial, DNS reverso ou só o user
agent). `bot_ip` guarda os IPs conferidos por DNS reverso. O `bot_id` da visita é o robô
**confirmado**; o do `user_agent` é o **declarado**.

`bot_ip_range` (dono, 20/12: "Sim, inclui"): `bot_id`, `range` (bloco de endereços),
`source_url`, `updated_at`. Guarda as faixas de IP oficiais publicadas pelo dono do robô
(Google, Microsoft, OpenAI, Apple, Perplexity, DuckDuckGo), baixadas uma vez por dia pelo
laço horário. Falha no download mantém a faixa anterior; nunca apaga por erro de rede.

Camadas: user agent declarado (listas da comunidade: `crawler-user-agents`, `ai.robots.txt`,
Matomo Device Detector, já via `isbot` e `device-detector-js`) → confirmação por faixa
oficial ou DNS reverso → política, que continua nas linhas do `bot` mantidas pelo dono.
Endereços e formatos das listas públicas foram citados de memória: confirmar ao implementar.

## Retenção

Dono, 20/12: "Sim, fecha".

| O que | Prazo |
| --- | --- |
| Visita anônima, sem ação | 6 meses |
| Visita de conta logada | 13 meses |
| Visita ligada a prova (voto, depoimento, denúncia, sanção, cadastro) | enquanto a prova existir |
| Visita de robô | 30 dias |
| `page_view` | 90 dias |
| `cookie_identifier` | 13 meses sem visita do cookie |
| Catálogos; resumos e totais por dia | sem prazo |

- Piso de 6 meses: Marco Civil da Internet, art. 15 (registro de acesso com IP, data e hora).
  Confirmar com advogado.
- 13 meses: reincidência já foi pega com meses de distância; permite comparar com o mesmo mês
  do ano anterior.
- Conta excluída a pedido: as visitas seguem o mesmo calendário; a ligação com o perfil sai
  na hora.
- Limpeza automática no laço horário, uma tabela por vez, em lotes pequenos.
- A política de privacidade precisa citar os prazos, o IP e a identificação de aparelho
  antes de o motor novo entrar no ar.
- Em regime: `visit` ~600–700 mil linhas, `page_view` ~2,7 milhões, `cookie_identifier`
  ~700 mil.

## Em aberto, para avaliar com calma (dono, 20/12)

- **Tabela `combination` separada da visita** (ideia do dono): "quem" numa tabela (cookie,
  conta, navegador, hardware, fuso, rede) e "quando e o quê" na visita, com o IP na visita.
  Medido em 5 meses (14/07 a 14/12, 444.706 visitas, 298.829 cookies): visitas por
  combinação 1,06 com IP exato, 1,17 com rede, 1,38 sem rede; 95% dos cookies vieram num dia
  só; dos que voltaram, 8% sempre com o mesmo IP e 20% sempre na mesma rede; ~30% das
  visitas vêm de cookie com mais de 7 dias. Eu recomendei não separar; ele não decidiu.
  **Só contas logadas (pedido do dono), 5 meses, sem admin:** iPhone 22.285 visitas de 704
  contas; Android 17.162 de 1.120; computador 5.273 de 608. Visitas por combinação:

  | Combinação | iPhone | Android | Computador |
  | --- | ---: | ---: | ---: |
  | conta + cookie + IP + user agent + hardware + fuso | 1,2 | 1,2 | 1,4 |
  | idem, com rede no lugar do IP | 1,9 | 1,9 | 2,3 |
  | idem, com operadora | 4,3 | 3,6 | 3,4 |
  | idem, sem rede nenhuma | 5,9 | 5,6 | 3,9 |
  | conta + cookie + navegador e sistema **sem versão** + hardware + fuso | 7,1 | 10,1 | 6,2 |
  | idem + operadora | 5,4 | 6,2 | 5,0 |
  | idem + rede | 2,1 | 2,1 | 2,6 |
  | só conta + cookie | 7,2 | 10,2 | 6,3 |

  O que quebra a repetição, somado a conta + cookie: rede (+243% iPhone, +390% Android,
  +138% computador), operadora (+32%, +64%, +24%), user agent com versão (+21%, +81%, +61%).
  Navegador e sistema sem versão, hardware e fuso quase não quebram (menos de 1%), mas o
  hardware hoje é herdado, então está subestimado. Cookies por conta: iPhone 4,4, Android
  1,5, computador 1,4. Leitura: para conta logada a tabela separada se paga (6 a 10 visitas
  por combinação) desde que a combinação não tenha IP, rede nem número de versão.
  **Direção do dono (21/12): "melhor não guardar nada de IP, rede, ASN na combinação".**
  A combinação fica só com o "quem": site, conta, cookie, navegador e sistema, hardware,
  fuso. IP, rede e operadora ficam na visita. Conferido em 117 computadores Windows de conta
  logada com 5+ dias de visita: valor típico de 11 IPs, 5 redes, 2 blocos largos, 1
  operadora; só 4% sempre no mesmo IP, 57% sempre na mesma operadora; 46% alternam entre
  IPv4 e IPv6 na mesma conexão.
  Ainda sem resposta dentro desse desenho: (a) navegador e sistema entram com ou sem número
  de versão (com versão: +21% iPhone, +81% Android, +61% computador em combinações);
  (b) trocar de IP no meio da navegação abre visita nova ou só atualiza a visita (em 05/12
  ele decidiu que abre; com a combinação sem rede vale rever); (c) onde fica o
  `human_proof_id`.
  **Direção do dono (21/12): "acho que nem precisa de janela de 30 min"**, porque o
  histórico está na `page_view`. Reabre a decisão de 20/12 (janela de 30 min). Sem corte de
  tempo a visita vira "esta combinação por este IP": ~419 mil linhas em 5 meses contra ~500
  mil com a janela. Consequências a avaliar: campos de "uma ida" (`entry_path`,
  `referrer_url`, `traffic_source`, `page_count`, `sign_in_method`) saem da visita e a
  origem passaria para a `page_view`; `page_view` dura 90 dias, então contagem de idas e
  origem mais antigas só por resumo; registro legal de 6 meses fica só com primeiro e
  último horário por IP (ponto para o advogado). Não fechado.
  **Direção do dono (21/12): "não precisa apagar os dados".** Reabre os prazos de retenção
  fechados em 20/12. Ele esclareceu em seguida ("pois nela teria as combinações") que fala
  da **visita e da combinação**: são o registro de quem é quem e ficam sem limite. O prazo
  da `page_view` ele não definiu; eu tinha lido como "tudo sem limite". Se a `page_view` for
  sem limite: tamanho estimado da `page_view`: ~1
  milhão de linhas por mês, 12 milhões por ano, na ordem de 2 GB por ano com índices
  (estimativa, não medida). A avaliar: páginas de robô (podem ser o grosso do volume no
  motor novo), IP de anônimo guardado sem prazo frente à LGPD e à regra europeia se o site
  abrir em inglês e espanhol (ponto para o advogado), e a política de privacidade.
  **Dono, 21/12: "page_view sem limite, vamos armazenar primeiro".** Desenho vigente (está
  no `diagram.html`, segunda versão; as seções de cima deste arquivo ainda descrevem o
  desenho de 20/12 e precisam ser reescritas quando os pontos abaixo fecharem):
  - `combination` (quem): `site_id`, `user_id`, `cookie_id`, `browser_id`, `os_id`,
    `hardware_id`, `timezone`. Sem limite.
  - `visit` (esta combinação por este IP): `combination_id`, `ip`, `network_id`,
    `started_at`, `last_seen_at`, `bot_id`, `acting_admin_id`, `user_agent_id`,
    `header_set_id`, `human_proof_id`. Linha nova só quando o IP muda. Sem dia, sem janela,
    sem limite.
  - `page_view`: `visit_id`, `at`, `path`, `locale`, `referrer_url` e `traffic_source` (só
    na página que chegou de fora), marcas de comportamento. Sem limite.
  - Casos contados: A (Android, chip e Wi-Fi) 1 combinação, 8 visitas, 52 páginas; B
    (Windows em casa) 1, 12, 38; C (iPhone, aba anônima) 1.618+, 2.105, 7.970.
  - Em aberto: (1) **decidido pelo dono em 21/12: na combinação, navegador e sistema sem
    número de versão** (consequência: os catálogos `browser` e `os` guardam só o nome, e a
    versão fica no catálogo `user_agent`; a confirmar com ele); (2) **decidido pelo dono em 21/12: `user_agent_id`
    fica na visita**; falta só definir se user agent novo na mesma combinação e IP atualiza
    a linha ou abre outra; (3) onde fica o comprovante; (4) método de entrada e
    saída da conta; (5) como agrupar quem chega sem cookie; volume de páginas de robô.
  - **Dono, 21/12: "referrer url e traffic source deveria estar associado ao cookie id",
    "não na tabela de page view".** Saem da `page_view`. Desenhei como tabela
    `cookie_origin` (`cookie_id`, `at`, `referrer_url`, `traffic_source`, `entry_path`), uma
    linha por chegada vinda de fora; a primeira linha do cookie é a origem de nascimento. O
    "uma linha por chegada" e o nome da tabela são escolha minha, para não perder as voltas
    por outro caminho (43% de quem volta em outro dia muda de origem); ele ainda não viu.
    A origem é capturada no primeiro pedido (antes da tela de 18+), viaja no cookie assinado
    e é gravada quando o cookie volta. A `page_view` fica com `visit_id`, `at`, `path`,
    `locale` e marcas de comportamento.
  - **Dono, 21/12: "e marcas de comportamento também"** ligadas ao cookie, fora da
    `page_view`. Desenhei como `cookie_flag` (`cookie_id`, `flag`, `count`, `first_seen_at`,
    `last_seen_at`), uma linha por cookie e por marca (raspagem, sondagem). Nome e formato
    são escolha minha; ele ainda não viu. A `page_view` fica só com `visit_id`, `at`, `path`,
    `locale`.
  - **Dono, 21/12: "locale também"** ligado ao cookie. Como é um valor só por navegador,
    desenhei a tabela `cookie` (`id`, `created_at`, `locale`), que até então não existia; o
    idioma é atualizado quando a pessoa troca, e o histórico sai do `path` (prefixo `/en`,
    `/es`). A tabela `cookie` é escolha minha; ele ainda não viu. **`page_view` final:
    `visit_id`, `at`, `path`.** Conjunto do cookie: `cookie`, `cookie_origin`, `cookie_flag`,
    `cookie_identifier`, `cookie_visitor`.
  - **Respostas do dono em 21/12 aos pontos em aberto:**
    - User agent novo na mesma combinação e IP: **só atualiza** a linha da visita.
    - Método de entrada e saída da conta: **na tabela `user`** (guarda o último; histórico de
      entradas, se um dia for preciso, é outra conversa).
    - Quem chega sem cookie: "não sei, acho que precisa ter cookies antes de liberar". É o
      que a tela de 18+ já faz hoje: sem aceite o servidor entrega a casca, e robô de busca
      conferido (user agent + operadora + DNS reverso) passa sem cookie. Proposta minha, a
      confirmar: sem cookie devolvido não nasce combinação nem visita de gente; robô
      conferido ganha combinação pelo `bot_id`; o resto fica só em contador.
    - Comprovante de humano: ele disse que ainda não entendeu o que é. Expliquei de novo
      (é o recibo do aceite da tela de 18+). **Decidido em seguida: `human_proof_id` fica na
      `combination`**, nasce vazio e é completado no aceite sem abrir outra combinação. Sai
      da lista de campos da `visit` acima.
- **Enxugar a visita de 29 para 23 campos** (superada pelo desenho acima) (proposta minha): tirar `browser_id`, `os_id`,
  `device_model_id` (estão no `user_agent`), `referrer_host`, `signed_in_at`,
  `signed_out_at`. Não decidido.
- **Visitante: ESTRUTURA FECHADA pelo dono em 21/12** ("fecha a estrutura do visitante"),
  depois de ver os casos reais e a medição de junção errada. Fechado: visitante = um
  aparelho; tabelas `visitor` e `cookie_visitor` como descritas abaixo; todo cookie nasce
  com um visitante provisório; junção = nova linha na `cookie_visitor` e `ended_at` na
  anterior; a visita nunca aponta para o visitante (fato fica antes do cookie, conclusão
  depois). Ele perguntou se o visitante substituiria a `combination` e se dava para entregar
  sempre o mesmo cookie no caso da anunciante das abas anônimas; ficaram as duas tabelas e o
  cookie como fato. **Decisão do dono em 21/12: "vamos manter vários cookies id para a Lana como está"**: sem
  troca de cookie na entrada da conta; um cookie por aba anônima, e a junção só no
  visitante. **As regras de junção continuam em avaliação.** Texto da proposta
  original: visitante = um aparelho; pessoa = `user`. Tabelas `visitor` (`id`,
  `created_at`) e `cookie_visitor` (`cookie_id`, `visitor_id`, `reason`, `linked_at`,
  `ended_at`), só com inserção, junção desfazível. Regras iniciais propostas: mesmo id do
  Fingerprint Pro; mesma conta + mesmo hardware + mesmo navegador e sistema. Nunca por IP,
  nem por hardware ou FingerprintJS sozinhos. Efeito medido da segunda regra em 5 meses:
  iPhone 3.104 cookies → 783 visitantes (704 contas); Android 1.678 → 1.232 (1.120);
  computador 836 → 660 (608). Limite: anel de contas em aba anônima só com o juiz ou o
  comparador.
  Medição de junção errada (21/12, contas logadas, 5 meses): a regra juntou 178 grupos no
  iPhone (2.424 cookies), 109 no Android (545), 61 no computador (232). Suspeitos (dois
  cookies do grupo a menos de 10 min em operadoras diferentes): 2 no iPhone, 0 nos outros.
  Grupos com dois fusos: 8, 2, 0. O teste só pega erro que deixa rastro; hardware herdado
  favorece o resultado. Caso real que a regra não pega: 5 contas, 5 cookies, um Windows,
  entradas com minutos de diferença no mesmo IP. Regra candidata levantada: mesmo hardware
  + mesmo IP + menos de 30 min; ligaria 41 pares de contas (20 computador, 13 Android, 8
  iPhone), sem gabarito para conferir; arriscada no iPhone. 190 de 2.211 contas usam
  celular e computador. Tudo isso está na seção 9 do `diagram.html`.
- **Tabela `cookie_visitor`** com `visitor_id` um para um desde o início (proposta minha).
  Não decidido.
- As cinco perguntas do inventário.

Nota: a cópia local do banco tem dado completo até 14/12/2026. Os "30 dias" medidos nesta
especificação têm na prática ~26 dias; volumes mensais estão ~15% abaixo do real (novembro
inteiro: 95.804 visitas). Proporções não mudam.

No projeto atual, desde 02–03/12 os dois cookies (`kp_did`, id que o navegador gera e o
servidor espelha; `kp_dfp`, id da linha do visitante) duram 400 dias e a visita já é
ancorada no `kp_did`. Não há troca pendente lá.

## Ainda em proposta (sem resposta do dono)

- `visitor`: grupo calculado e refazível que junta cookies; id fraco sozinho não liga; valor
  comum demais é ignorado.
- Coleta em modo sombra das bibliotecas gratuitas antes de definir pesos.
