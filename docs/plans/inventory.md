# Motor novo: inventário de módulos

Levantado em 20/12/2026 no `develop` (commit `74de7538`) e no banco local (espelho de
produção, última visita em 19/12). Serve para o dono marcar o que entra no projeto novo.

- **Linhas** = TS/TSX do módulo no projeto atual (391 mil no total).
- **Visitas** = visitas de pessoas (sem bot) que passaram pela seção em 30 dias
  (19/11 a 19/12), lidas de `Visit.recentPaths`. Guarda no máximo 50 caminhos por visita:
  vale a proporção, não o número exato. "/[slug]" inclui qualquer caminho fora das seções
  nomeadas.
- **Classe**: `porta` (leva o código adaptando ao schema novo) · `refaz` (mesma função,
  escrita de novo) · `depois` (fica fora da primeira versão, entra como satélite) ·
  `fora` (não vai).

Nada aqui está decidido. A coluna Classe é recomendação.

## 1. Fundação

| Módulo | Onde está hoje | Linhas | Classe | Observação |
| --- | --- | ---: | --- | --- |
| Login e sessão | `core/auth`, `features/user-auth`, `password`, `email-change`, `(auth)` | 6.800 | refaz | Better Auth (decidido em 22/11). Hash de senha migra; sessões caem uma vez |
| Estado da conta | `lib/account-state`, `features/trust` | 3.000 | porta | regra de quem escreve o estado da conta; tem testes |
| Casca do app | `features/app-shell`, `app/layout.tsx` | 4.000 | refaz | header, menu do avatar, rodapé; nasce com site por host e idioma |
| Componentes | `shared/ui` (70 itens), `shared/ui/form`, `globals.css` (4.290 linhas) | 14.000 | refaz | shadcn + Tailwind lendo os tokens; as regras do DS (pílula, badge) viram tema |
| Catálogo de atributos | `config/attr-registry.ts`, `lib/attr-registry`, `config/services.ts` | 5.600 | refaz | vira tabela com texto por idioma e por site; `db_value` não muda |
| Mídia e armazenamento | `core/media`, `core/storage`, `lib/stories`, worker de mídia | 7.800 | porta | mesmos buckets do R2; nada é copiado |
| E-mail | `core/email`, `lib/email-templates`, `admin/emails` | 13.500 | porta | modelos ganham marca e idioma |
| Cache, log, erros | `core/cache`, `core/logme`, `core/errors` | 2.400 | porta | |
| Camada de IA | `lib/ai-providers.ts`, `lib/ai-text.ts`, `api/ai` | 1.500 | porta | |

## 2. Site público

| Módulo | Onde está hoje | Linhas | Visitas | Classe | Observação |
| --- | --- | ---: | ---: | --- | --- |
| Perfil público | `features/creator-profile`, `[slug]`, `lib/perfil` | 12.900 | 66.782 | porta | slugs e apelidos antigos preservados |
| Feed e busca | `features/feed-system`, `lib/feed-paths`, `feed` | 7.100 | 42.914 | porta | regras de URL rastreável e redirect vão juntas |
| Home | `features/home`, `landing`, `weekly-highlights`, `featured-services` | 8.400 | 36.054 | porta | inclui o visor de stories, usado em 8 telas |
| Double Trouble | `double-trouble`, `shared/ui/dupla`, `PartnershipInvitation` | 4.000 | 7.921 | porta | |
| Depoimentos | `features/reviews`, `admin/reviews` | 11.600 | 85 (página) | porta | o depoimento vive no perfil; a página `/reviews` quase não é aberta |
| Curtidas | `lib/likes`, `shared/ui/like-fx`, `api/media-like` | 900 | — | porta | só `MediaLike`; `StoryLike` já não existe |
| Página de links | `features/link-bio`, `link-domains`, `admin/link-domains` | 2.900 | — | porta | altmodel.bio |
| Imagem de compartilhamento | `features/og-editor`, `app/og`, `shared/og`, `admin/ogimage` | 5.900 | — | porta | por marca |
| SEO | sitemaps, `robots.ts`, `lib/seo`, `StructuredData` | 1.500 | — | refaz | por domínio, com `hreflang` |
| Consentimento e portão de idade | `consent-shell`, `api/consent`, `lib/consent-*` | 1.500 | — | porta | texto por marca e idioma |
| Páginas legais e Sobre | `info`, `sobre` | 2.900 | 1.705 | refaz | texto próprio por site |
| Vídeos | `features/videos`, `videos` | 900 | 125 | porta (22/12) | proposta em `videos-referrals.html` |
| Guia | `guia`, `config/guiaData.ts` | 500 | 117 | porta (22/12) | é a lista de parceiros, não texto de fetiche; vai junto com os eventos; só no kinkspro por enquanto |
| Outros nichos | `outros-nichos` | 450 | 43 | fora | o segundo site ocupa esse lugar |
| Kit de marca | `brand` | 2.200 | 20 | depois | |

## 3. Painel do anunciante (`/me`)

5.109 visitas em 30 dias; 94% no celular.

| Módulo | Onde está hoje | Linhas | Classe | Observação |
| --- | --- | ---: | --- | --- |
| Início, editor do anúncio, stories | `me`, `me/edit`, `me/stories` | 15.800 | porta | telas refeitas em shadcn; regras portadas |
| Verificação (KYC) | `features/verification`, `models/` | 12.300 | porta | documento, rosto, prova de vida, QR e C2PA |
| Números | `features/ad-insights`, `ad-summary`, `numbers` | 5.600 | porta | |
| Notificações | `features/notifications` | 4.500 | porta | |
| Ouvidoria | `features/feedback`, `admin/feedback` | 7.900 | porta | |
| Viagens, atendimento e cachês | `features/trips`, `PerfilTrip` | 200 | porta | |
| Enriquecimento de bio | `features/enrichment` | 1.400 | porta | |
| Indicações | `me/referrals`, `admin/referrals` | 500 | porta (22/12) | 14% dos ativos abrem; proposta em `videos-referrals.html` |

## 4. Satélites

| Módulo | Onde está hoje | Linhas | Visitas | Classe | Observação |
| --- | --- | ---: | ---: | --- | --- |
| Awards e votação | `features/awards`, `awards`, `admin/awards` | 54.400 | 1.136 | porta (22/12) | maior módulo do projeto (14%); 1 prêmio cadastrado, 11.663 votos; entra nesta rodada, com as tabelas revistas |
| Estúdio | `features/studio`, `admin/studio2`, `admin/studio` | 25.700 | — | porta (22/12) | ferramenta interna; **só o Studio 2** (`admin/studio2`, ~12,6 mil linhas) migra. O Estúdio antigo (`admin/studio`, `features/studio`, `StudioPiece` vazia, `StudioAudio` com 1 linha) e o editor do vídeo do topo do Awards (`admin/awards/[id]/studio`) ficam para trás (dono, 22/12). Proposta em `studio.html` |
| Motéis | `features/venues`, `motels`, `admin/motels` | 15.300 | 378 | porta (22/12) | 949 locais. Proposta em `motels.html` |
| Eventos e parceiros | `features/events`, `partners`, `events` | 11.300 | 426 | porta (22/12) | primeira versão, junto com o Guia; aceita evento fora do Brasil |
| Notícias | `features/news`, `admin/news` | 2.900 | — | depois | |

## 5. Segurança, tráfego e desempenho

| Módulo | Onde está hoje | Linhas | Classe | Observação |
| --- | --- | ---: | --- | --- |
| Identidade de visita | `lib/identity`, `api/visit`, `api/beacon`, `lib/track` | 5.000 | refaz | nasce no desenho v4 de 05/12 (sem `IpRegistry`, `UaRegistry`, `DeviceFingerprint`, `Device`); as etapas 3 a 5 não precisam ser feitas no projeto atual |
| Regras anti-fraude e anti-bot | `lib/*.ts` soltos, `core/security`, `features/fraud`, `proxy.ts` | 13.000 | porta | regras calibradas; levar com os testes |
| Ligações entre contas | `features/account-links`, `account-audit`, `account-trail` | 4.900 | porta | |
| Centro de Segurança | `admin/traffic`, `threats`, `activity`, `devices`, `ips`, `ua`, `phone` | 18.800 | refaz | telas enxutas sobre o modelo novo |
| KinkScore e ranking | `admin/kinkscore`, `admin/likes`, `admin/stats` | 4.200 | porta | o nome do ranking muda por marca |
| Medição de desempenho | `admin/wcv`, `WebVitalsTracker`, `InpLog`, `ClsLog`, `InteractionLog` | 5.000 | refaz | uma tabela (`perf_log`) |

## 6. Administração

| Módulo | Onde está hoje | Linhas | Classe | Observação |
| --- | --- | ---: | --- | --- |
| Usuários e cadastros | `features/admin-users`, `admin/users` | 12.100 | porta | |
| Mídias | `features/admin-media2`, `admin/media2` | 9.700 | porta | |
| Configuração | `admin/config`, `SystemConfig` | 3.500 | porta | ganha a dimensão "site" |
| Início do admin e pendências | `features/admin-home`, `shared/ui/admin` | 1.500 | porta | |
| Slugs | `admin/slugs` | 1.200 | porta | |
| Catálogo do design system | `admin/ds` | 5.700 | fora | substituído pelo shadcn |
| Consertos de banco | `admin/db-fixes` | 460 | fora | |

## 7. Fica de fora (sem decisão a tomar)

- Rotas de prova: `reviews2`, `css-guide`, `consent-preview`, `gate-preview`, `admin/preview`.
- Pastas vazias: `admin/plataformas`, `admin/seo-auditor`, `admin/query-perf`.
- `attic/` e `legacy/`.
- Scripts de uso único (backfills e consertos) entre os 184 de `scripts/`. Os testes de
  regra (`test:*`) vão junto com o módulo que testam.

## 8. Dados

O banco local tem 108 tabelas e cerca de 3 GB. Cinco tabelas de telemetria somam 2,4 GB.

| Grupo | Tabelas | Linhas | Migra? |
| --- | --- | ---: | --- |
| Contas | `User`, `Account`, `ClientPhone` | 3.464 · 1.865 · 1.156 | sim |
| Anúncios | `Perfil`, `PerfilURL`, `PerfilSlugAntigo`, `PerfilTrip`, `PartnershipInvitation` | 712 · 1.441 · 262 · 100 · 212 | sim |
| Mídia | `Media`, `MediaPost`, `MediaVision`, `MediaLike` | 29.263 · 48.383 · 21.546 · 31.364 | sim |
| Depoimentos e telefone | `Review`, `PhoneReport` | 688 · 992 | sim |
| Conta e moderação | `AccountEvent`, `AccountLink`, `Sanction`, `SecurityActor`, `platform_feedbacks`, `Notification` | 398 · 268 · 118 · 313 · 165 · 22.673 | sim |
| Operação | `SystemConfig`, `EmailLog`, `EmailComunicado` | 124 · 41.584 · 7 | sim |
| Satélites | awards, eventos, motéis, estúdio | pequenas | junto com o módulo |
| Telemetria | `TrackEvent`, `Visit`, `TrafficBucket`, `IpRegistry`, `DeviceFingerprint` | 1,2 mi · 453 mil · 730 mil · 377 mil · 304 mil | só o resumo (`TrackEventSummary`) e a janela que as regras leem |
| Legado de mídia | `Story`, `StoryVision`, `MediaLegacy`, `StorageSnapshot`, `StorageJob` | 31.897 · 3.716 · 29.894 · 49.619 · 9 | não, depois de conferir que tudo está em `Media` |
| Mortas | 9 `Contest*`, `Session`, `VerificationRequest`, `Follow`, `Favorite`, `Block`, `Message`, `Conversation`, `StoryRepost`, `ContentReport`, `PerfilDailyStat`, `PerfilDailyStatLink` | vazias ou sem leitor | não |

## 9. Totais

| Classe | Linhas | Parte do projeto |
| --- | ---: | ---: |
| Porta ou refaz na primeira versão | ~269 mil | 69% |
| Depois (satélites) | ~97 mil | 25% |
| Decisão do dono | ~17 mil | 4% |
| Fora | ~8 mil | 2% |

"Porta ou refaz" é o que sobra das 391 mil depois de tirar as outras três classes. Inclui
código que as tabelas acima não listam linha a linha (`app/api`, `app/actions`, páginas
menores do admin).

## 10. Decisões pedidas ao dono

1. **Awards** fica para depois? É o maior módulo e tem 1.136 visitas em 30 dias fora de
   temporada. Se houver edição marcada para antes da virada do kinkspro, ele precisa entrar.
   *Respondido em 22/12: entra já nesta rodada, com as tabelas revistas.*
2. **Estúdio** segue rodando no projeto atual até o fim da obra? *Respondido em 22/12: migra, só o Studio 2.*
3. **Motéis**: entra na primeira versão do dosevip, fica para depois ou só no kinkspro? *Respondido em 22/12: migra.*
4. **Guia, Vídeos, Indicações**: entram ou saem? *Respondido em 22/12: os três migram; o Guia vai junto com os eventos.*
5. **Telemetria**: confirma que o histórico bruto não migra, só o resumo? *22/12: fica para pensar depois.*

## 11. Regras para as telas do admin

Combinadas com o dono para quando a frente de telas for desenhada.

### Tradução com ajuda da IA (dono, 22/12)

Pedido do dono: "todos os textos que precisam ser traduzidos eu preciso contar com ajuda da IA".
Toda tela do admin que edita texto traduzível tem duas ações de tradução:

- **Traduzir este registro:** traduz um item para os idiomas que faltam. Exemplos: uma opção do
  catálogo, um prêmio, um equipamento dos motéis, uma pergunta do FAQ.
- **Traduzir a tabela toda:** traduz de uma vez todos os itens daquela tabela que ainda não têm o
  texto num idioma.

Como funciona por baixo:

- Quem traduz é o worker, com o trabalho `text.translate` da fila (`jobs.html`). A tela só põe na
  fila e mostra o andamento.
- O texto traduzido fica marcado como tradução automática. O admin revisa e corrige na mesma tela.
- Nenhuma das duas ações sobrescreve um texto já revisado ou corrigido à mão. Para refazer um texto
  revisado, a tela pede confirmação item por item.

Onde vale: em toda tabela `_text` e em todo texto do site guardado no banco. Exemplos:

- catálogo do perfil (`option_text`, `option_group_text`, `option_field_text`);
- lugares (`place_text`);
- Awards (`award_text`, `award_phase_text`, `award_category_text`, `award_sponsor_tier_text`);
- equipamentos dos motéis (`venue_equipment_text`);
- FAQ e depoimentos do `/about` (`content.html`);
- textos de parceiros e de eventos (`addresses.html`, seções 10 e 11).

Os textos fixos do código (arquivos de tradução) também são traduzidos com IA. Isso acontece quando
o código é escrito, não numa tela do admin.

Nomes que o dono escolheu e que precisam passar por ele em outro idioma: as faixas dos motéis e a
frase do encerramento do Estúdio, entre outros. Esses saem da tradução em massa e ficam marcados
para revisão dele.

## 12. Ideias do ensaio de novembro

O dono pediu, em 22/12, uma comparação com o `core_engine` e o `core_engine_cc` para achar boas ideias.
O resultado está em `core-engine-ideas.html`: 7 ideias para trazer (o método da migração, as regras de índice, a dupla e a cifra do documento) e 5 para avaliar.

## 13. Índices

As quatro regras de índice foram exploradas em `indexes.html` (dono, 22/12: "ok, vamos explorar isso"). Valem para todas as tabelas do plano.
