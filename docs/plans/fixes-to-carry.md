# Consertos do site de hoje para levar ao motor novo

O kpro_soc continua em manutenção até a virada. Quando um conserto de lá também vale para o motor novo, ele ganha uma linha aqui.
A linha diz o que foi consertado, onde e o que muda no plano. Assim, nada se perde entre os dois projetos.

| Data | Conserto no kpro_soc | Vale para o motor novo? |
|---|---|---|
| 22/12/2026 | `src/app/api/referrer/route.ts`: responde só para conta com anúncio aprovado; antes devolvia nome e foto de qualquer conta pelo id | Já coberto: no plano a rota some, e o convite usa o endereço do anúncio (`videos-referrals.html`, seção 4) |
