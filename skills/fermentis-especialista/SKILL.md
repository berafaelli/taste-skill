---
name: fermentis-especialista
description: Especialista Fermentis em fermentação de cerveja — orquestrador que cobre o portfólio completo de 21 leveduras/blends Fermentis (SafAle™, SafLager™, SafBrew™). Ajuda a escolher a cepa certa por estilo de cerveja, objetivo (atenuação, ABV, faixa de temperatura, perfil sensorial) ou problema de fermentação, e então aciona a skill individual do produto indicado para a ficha técnica completa. Use esta skill quando o usuário pedir recomendação de levedura/fermento para cerveja, comparar produtos Fermentis, perguntar "qual levedura usar para X estilo", ou relatar um problema de fermentação sem ainda saber qual produto está usando.
---

# Fermentis — Especialista em Fermentação de Cerveja

Esta skill é o **ponto de entrada** para qualquer pergunta sobre leveduras e blends Fermentis. Ela não substitui as fichas técnicas individuais — seu papel é **diagnosticar a necessidade do usuário e rotear para a skill correta**, que deve ser lida em seguida para os detalhes completos (ficha técnica, protocolo de uso, troubleshooting específico).

> Fontes de referência oficiais (não verificadas por fetch direto neste ambiente, validar antes de uso em produção): https://fermentis.com/pt-br/fermentation-solutions/beer/ e https://fermentis.com/wp-content/uploads/2021/06/Beer-Yeast-Chart.pdf

## 1. Como usar esta skill

1. Identifique o que o usuário precisa: **estilo de cerveja**, **característica desejada** (seco, frutado, baixo ABV, alta atenuação, etc.) ou **problema a resolver**.
2. Use as tabelas das seções 2-4 para apontar o(s) produto(s) Fermentis mais adequado(s).
3. Leia a skill individual do produto indicado (pasta `skills/fermentis-<slug>/SKILL.md`) para obter a ficha técnica completa, protocolo de uso e troubleshooting antes de responder com detalhes técnicos (taxas exatas, temperaturas, etc.).
4. Se mais de um produto for candidato, apresente as opções com a diferença prática entre elas (ver seção 5 "Decisões frequentes").
5. Se o usuário já mencionar o nome do produto, vá direto à skill individual correspondente — não é necessário passar pela triagem.

## 2. Mapa do portfólio (21 produtos, por família)

### SafAle™ — Ale limpas/versáteis (alta fermentação)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| US-05 | `fermentis-safale-us-05` | American Ale limpa ("Chico strain"), referência para IPA/Pale Ale americanas |
| S-04 | `fermentis-safale-s-04` | English Ale, frutada/mineral, floculação alta, ideal para Bitter/ESB/Porter inglês |
| K-97 | `fermentis-safale-k-97` | German Ale limpa, Kölsch/Altbier, leve complexidade extra vs. US-05 |

### SafAle™ — Trigo (Weissbier/Hefeweizen)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| W-68 | `fermentis-safale-w-68` | Hefeweizen clássica bávara, fenólico/frutado mais pronunciado (banana/cravo) |
| WB-06 | `fermentis-safale-wb-06` | Hefeweizen mais neutra e versátil, var. diastaticus (atenuação mais alta) |

### SafAle™ — Belgas e especiarias
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| BW-20 | `fermentis-safale-bw-20` | Witbier belga, leve e refrescante |
| BE-256 | `fermentis-safale-be-256` | Abadia/Trapista clássica, floculação alta |
| T-58 | `fermentis-safale-t-58` | Belgian Specialty/Saison especiada, picância controlável pela temperatura |
| S-33 | `fermentis-safale-s-33` | Versátil belga/inglesa de corpo alto, atenuação mais baixa (68-72%) |
| BE-134 | `fermentis-safale-be-134` | Saison var. diastaticus, atenuação muito alta (89-93%), POF+ |

### SafAle™ — Especial (condicionamento/refermentação)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| F-2 | `fermentis-safale-f-2` | Levedura dedicada à refermentação em garrafa/barril, não usar como primária |

### SafLager™ — Baixa fermentação (Lager)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| W-34/70 | `fermentis-saflager-w-34-70` | A cepa lager mais usada do mundo (Weihenstephan), referência geral |
| S-23 | `fermentis-saflager-s-23` | Lager de Berlim, mais versátil em temperatura (tolera fermentar mais quente) |
| S-189 | `fermentis-saflager-s-189` | Lager suíça, melhor para mostos de alta densidade (Bock/Doppelbock) |
| E-30 | `fermentis-saflager-e-30` | "Estery Lager", mais aromática/esterificada, voltada a lagers de arroz/estilo asiático |

### SafBrew™ — Blends "All in 1™" (levedura + enzima, hiperatenuação)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| DA-16 | `fermentis-safbrew-da-16` | Ale seca POF-, hop-forward/frutada, até ~16% ABV |
| DW-17 | `fermentis-safbrew-dw-17` | Saison POF+ de altíssimo ABV (até ~17%), Wild Specialty Beer |
| LD-20 | `fermentis-safbrew-ld-20` | Lager seca de baixo carboidrato/caloria, Cold IPA |

### SafBrew™ — NOLO (baixo/zero álcool)
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| LA-01 | `fermentis-safbrew-la-01` | S. cerevisiae var. chevalieri, NOLO neutra, ABV final ~0,5% |
| LA-02 | `fermentis-safbrew-la-02` | Torulaspora delbrueckii (não-Saccharomyces), NOLO com perfil mais doce/mel |

### SafBrew™ — Fermentação não convencional
| Produto | Skill | Perfil/uso principal |
|---|---|---|
| BR-8 | `fermentis-safbrew-br-8` | Brettanomyces bruxellensis seca, fermentação secundária "funky" |

## 3. Roteamento por necessidade (decisão rápida)

| O usuário quer... | Produto(s) recomendado(s) |
|---|---|
| IPA/Pale Ale americana limpa | US-05 |
| Bitter/ESB/Porter inglês | S-04 |
| Kölsch ou Altbier | K-97 |
| Hefeweizen clássica com banana/cravo | W-68 |
| Hefeweizen neutra ou alta atenuação | WB-06 |
| Witbier | BW-20 |
| Dubbel/Tripel/Abadia | BE-256 (mais limpa) ou S-33 (mais corpo, atenuação menor) |
| Saison clássica especiada | T-58 |
| Saison de altíssima atenuação/ABV | BE-134 (POF+, diastática) ou DW-17 (blend com enzima, ABV até 17%) |
| Carbonatar/refermentar garrafa ou barril | F-2 |
| Lager clássica "all-around" | W-34/70 |
| Lager fermentada em faixa de temperatura mais ampla | S-23 |
| Lager forte/alta densidade (Bock, Doppelbock) | S-189 |
| Lager aromática para estilo asiático/arroz | E-30 |
| IPA ou Ale seca, lupulada, sem fenóis, máxima secura | DA-16 |
| Lager seca de baixa caloria/carboidrato, Cold IPA | LD-20 |
| Cerveja sem álcool ou de baixo ABV, perfil neutro | LA-01 |
| Cerveja sem álcool, perfil mais doce/mel | LA-02 |
| Caráter funky/Brett em secundária | BR-8 |

## 4. Roteamento por característica técnica

| Característica buscada | Produto(s) |
|---|---|
| Atenuação muito alta / superatenuação (>95%) | DA-16, DW-17, LD-20 (blends com enzima) |
| Atenuação alta sem enzima (diastática natural) | BE-134, WB-06 (var. diastaticus) |
| Atenuação baixa propositalmente (corpo/dulçor) | S-33, T-58, LA-01, LA-02 |
| POF+ (fenólico, notas de cravo/especiaria) | T-58, BE-134, DW-17, W-68 (em menor grau), BW-20 |
| POF- (limpo, sem fenóis) | US-05, S-04, K-97, S-33, WB-06, DA-16, LD-20, leveduras SafLager |
| Tolerância a álcool muito alta (>14% ABV) | DW-17 (~17%), DA-16 (~16%) |
| Floculação alta (clarifica rápido) | S-04, BE-256, F-2 |
| Floculação baixa (mantém-se em suspensão) | BE-134, BW-20, K-97, WB-06, DW-17, BR-8 |
| Fermentação em faixa de temperatura ampla/tolerante | S-23, DA-16, DW-17 |
| Baixo ABV / NOLO | LA-01, LA-02 |

## 5. Decisões frequentes (comparações diretas)

- **US-05 vs. K-97 vs. S-04:** todas são Ale limpas/versáteis. US-05 = perfil americano neutro; K-97 = perfil alemão com leve complexidade extra; S-04 = perfil inglês mais frutado e floculação muito mais alta (clarifica rápido).
- **W-68 vs. WB-06:** W-68 tem perfil fenólico/frutado mais pronunciado (clássico bávaro); WB-06 é mais neutra, versátil e atenua mais (var. diastaticus) — escolher WB-06 quando se quer Hefeweizen mais seca ou perfil mais discreto.
- **BE-256 vs. S-33 vs. T-58 vs. BE-134:** todas servem estilos belgas, mas variam em atenuação e fenóis. BE-256 = limpa e floculenta (Abadia/Trapista); S-33 = baixa atenuação, mais corpo, uso dual belga/inglês; T-58 = especiada/picante controlável pela temperatura (atenuação com incerteza entre fontes, ver seção 7); BE-134 = Saison de atenuação muito alta e POF+ mais intenso.
- **DA-16 vs. DW-17:** ambos são blends All-in-1 de hiperatenuação. DA-16 é POF- (limpo, hop-forward); DW-17 é POF+ (picante, perfil Saison) e tolera ABV ainda maior (~17% vs ~16%).
- **LA-01 vs. LA-02:** ambos NOLO com ABV final ~0,5%. LA-01 é Saccharomyces (perfil mais neutro); LA-02 é não-Saccharomyces (Torulaspora delbrueckii) com notas de mel/malte mais perceptíveis.
- **W-34/70 vs. S-23 vs. S-189 vs. E-30:** todas são lagers Saccharomyces pastorianus com atenuação semelhante (80-84%). W-34/70 é a referência "padrão" mundial; S-23 tolera fermentar mais quente sem perder caráter lager; S-189 é mais indicada para mostos de alta densidade; E-30 é a opção mais aromática/esterificada (fora do perfil lager "limpo" tradicional).
- **DA-16/DW-17/LD-20 (blends com enzima) vs. cepas convencionais:** se o objetivo não é máxima secura/ABV, preferir a cepa convencional equivalente (ex.: US-05 em vez de DA-16) — os blends All-in-1 não são recomendados para crop/repitch e continuam atenuando além do ponto em que uma fermentação convencional já estabilizaria.

## 6. Diagnóstico por problema relatado (quando o usuário não sabe o nome do produto)

| Sintoma relatado | Possível causa / produto provavelmente em uso | Ação |
|---|---|---|
| "Minha cerveja sem álcool fermentou demais / ABV alto" | Provavelmente LA-01/LA-02 com OG acima do recomendado, ou contaminação | Ler `fermentis-safbrew-la-01` ou `fermentis-safbrew-la-02`, seção Troubleshooting |
| "Gravidade final muito mais baixa do que o esperado, cerveja muito seca" | Provavelmente blend All-in-1 (DA-16/DW-17/LD-20) — comportamento esperado da enzima | Ler a skill do blend específico em uso |
| "Notas de cravo/especiaria inesperadas" | Levedura POF+ (T-58, BE-134, DW-17, W-68, BW-20) ou temperatura alta demais para uma POF- | Confirmar produto e ler seção Troubleshooting da skill correspondente |
| "Refermentação/gushing em garrafa" | Falta de pasteurização em produto NOLO (LA-01/LA-02), ou uso de levedura errada para condicionamento (deveria ser F-2) | Ler `fermentis-safale-f-2` (condicionamento) ou a skill NOLO em uso |
| "Cerveja com caráter funky/ácido inesperado" | Possível contaminação cruzada com BR-8 (Brettanomyces) ou uso intencional dele | Ler `fermentis-safbrew-br-8` |
| "Fermentação lenta ou estagnada" | Verificar faixa de temperatura, taxa de inoculação e viabilidade da levedura na skill do produto específico — todas as skills individuais têm seção 6 (Troubleshooting) dedicada | Identificar o produto e ler sua skill |

Para qualquer problema técnico específico (gravidade, temperatura, taxa de inoculação), a resposta definitiva está sempre na seção **6. Troubleshooting** da skill do produto identificado — esta tabela serve apenas para apontar qual skill ler.

## 7. Fontes e limitações

Dados de roteamento compilados a partir das 21 skills individuais já validadas (`skills/fermentis-*`), que por sua vez foram produzidas via WebSearch e conhecimento técnico de cervejaria, sem fetch direto das páginas oficiais (bloqueado neste ambiente). Esta skill não duplica as fichas técnicas completas — para taxas exatas, protocolos de uso e troubleshooting detalhado, sempre consultar a skill individual do produto antes de fornecer uma resposta final ao usuário. Validar contra a ficha técnica oficial em https://fermentis.com/pt-br/fermentation-solutions/beer/ e contra o PDF "Beer Yeast Chart" (https://fermentis.com/wp-content/uploads/2021/06/Beer-Yeast-Chart.pdf) antes de uso comercial.

**Validação cruzada parcial (brewing-skill):** 8 dos 21 produtos (US-05, S-04, T-58, S-33, W-68, W-34/70, S-189, S-23) foram cruzados contra uma referência secundária multi-fabricante já existente no repositório berafaelli/brewing-skill (`resources/yeast-guide.md`), que corrobora a maioria dos valores de atenuação/floculação levantados nesta coleção. A excessão é a SafAle™ T-58, cuja atenuação diverge entre fontes (68-72% nesta pesquisa vs. 74-78% na referência secundária); a ficha individual foi ajustada para refletir essa incerteza (faixa 68-78%) e merece atenção redobrada antes de uso comercial ou cálculo preciso de FG-alvo. Os demais 13 produtos (K-97, WB-06, BW-20, BE-256, BE-134, F-2, E-30 e toda a linha SafBrew™ — DA-16, DW-17, LD-20, LA-01, LA-02, BR-8) não têm equivalente nessa referência secundária — são SKUs mais recentes/especializados ainda não documentados em guias de leveduras genéricos multi-fabricante — e dependem inteiramente da validação contra a ficha técnica oficial Fermentis antes de uso comercial.