# Hub motor dianteiro — registro fotográfico e reparo do cabo

- **Data:** 2026-09-11
- **Projeto:** Furiosa (triciclo) — motor dianteiro, hub Citycoco ~3 kW (sensorless FOC por especificação)
- **Motivo:** substituir o cabo/chicote do motor (rompido) — issue [#14 Substituir cabo do hub motor (rompido)](https://github.com/oangelo/furiosa/issues/14)
- **Relacionadas:** [#15 sensores Hall](https://github.com/oangelo/furiosa/issues/15), [#16 eixo do motor](https://github.com/oangelo/furiosa/issues/16), [#17 teste em bancada](https://github.com/oangelo/furiosa/issues/17), [#11 garfo + hub motor](https://github.com/oangelo/furiosa/issues/11)

## Fotos

### 01 — motor aberto (estator, fases e chicote) — `01-motor-aberto-fase-hall.jpg`
- Estator exposto, enrolamentos de cobre com cor uniforme: **sem sinal de queima, verniz derretido ou fio solto**.
- Núcleo circular com dentes para fora; placa central preta com furos de alívio e eixo de aço saindo pelo centro.
- Eixo com ponta roscada e porca presentes; **sem empeno/corrosão aparente** (confirmar com relógio comparador — #16).
- Chicote com capa externa cinza; **capa rompida/descascada junto à entrada do motor**, expondo os condutores internos.
- Condutores visíveis: finos coloridos (amarelo, verde, azul, branco) = provável hall; grossos (rosado/vermelho em laço e laranja seccionado) = provável fase.
- Conector branco plástico (provável JST de Hall) na ponta superior do chicote.
- Placa verde dos sensores Hall visível junto ao estator, aparentemente íntegra; os 3 sensores não estão nítidos na foto.
- Rotor/carcaça com ímãs não aparece → sem avaliação de ímãs, rolamentos e vedação.

### 02..N — pendentes
(adicionar conforme Angelo enviar)

## Medições em campo

- **Polos contados no rotor (por Angelo, 11/09/2026): 48 polos → 24 pares de polos.**
  - Consequência no VESC: o campo **Motor Poles** do VESC Tool deve ser **48** (o VESC Tool recebe o número de polos, que é o dobro dos pares). RPM mecânico = ERPM ÷ 24.
  - Efeito de não corrigir: velocímetro/odômetro e cálculo de eficiência ficam errados (com o default 14, a velocidade lida sai ~3,4x acima do real). O controle FOC em si não usa polos — trabalha em ERPM — então nada quebra, só mede errado.
  - Limite de ERPM do FSESC 75200 é 150.000 → 6.250 RPM mecânicos na roda.

## ALERTA — cabo comprado: fios de fase aparentam ser finos demais

Angelo relatou (11/09) que **os 3 fios de força do cabo novo são bem mais finos que os originais — "parece metade"**.

**Specs confirmadas do cabo comprado** (link registrado no comentário da issue #14, 22/08):
- AliExpress item **1005008054930523** — "Extensão de motor 8 núcleos (3 fases + 5 hall), 2 m, alta temperatura, chicote de cobre" (MHome Store).
- Listagem: seção **3 / 4 / 5 / 6 mm²**; variante visível na página = **"2m length 3mm2"** → **3 mm² por fase**.
- 3 mm² ≈ **AWG 12 nominal** (3,31 mm²) = exatamente o padrão de cabo de eixo de hub motor de fábrica. Ou seja: **nominalmente NÃO está subdimensionado** — a impressão de "metade" provavelmente é a espessura do isolamento (o cabo original tem capa grossa).
- Queda de tensão calculada a 50 A em 2 m: **0,57 V com 3 mm²** vs **2,09 V com 0,8 mm²** (≈100 W de calor no cabo — o cenário que mata).
- Não foi possível confirmar qual variante foi comprada: os e-mails da Alipay não listam os itens, e a página do pedido exige login.
- **Atualização 11/09:** Angelo confirmou que **pediu a versão de 4 mm²**, e está considerando comprar a de **6 mm²**.

### Análise 4 mm² vs 6 mm² (2 m de cabo, 3 fases somadas)

| Cabo | mΩ/m | ΔV por fase a 40 A | Perda a 40 A | Perda a 58 A (~3 kW el.) | ΔT a 90 A por 10 s |
|------|------|--------------------|--------------|--------------------------|--------------------|
| 3 mm² | 5,73 | 0,459 V | 55 W | 116 W | ~45 K |
| 3,31 mm² (AWG 12) | 5,20 | 0,416 V | 50 W | 105 W | ~37 K |
| 4 mm² | 4,30 | 0,344 V | 41 W | 87 W | ~25 K |
| 6 mm² | 2,87 | 0,229 V | 28 W | 58 W | ~11 K |

- 4 mm² já é **21% mais cobre que o AWG 12** de fábrica → atende 3 kW.
- Mas o **Battery Max de 40 A limita a ~2,4 kW (60 V × 40 A)**; fase sustentada fica perto de 40 A. O 6 mm² economiza ~30 W de calor — melhor, não decisivo.
- Diâmetro do cobre: 4 mm² = **2,26 mm**; 6 mm² = **2,76 mm**. Dá para identificar com uma broca (2,25 / 2,8 mm).
- **Fator decisivo: o diâmetro do cabo original.** Se o original for 6 mm², o furo do eixo comprovadamente aceita 6 mm² (foi ele que passou), e o novo 4 mm² é downgrade.
- **Risco do 6 mm²:** é mais rígido. A falha do original foi **fadiga na saída do eixo**, não amperagem — cabo mais grosso piora nesse ponto. Exige alívio de tração (curva suave + abraçadeira no garfo a 3-5 cm).

### CORREÇÃO do diagnóstico (11/09, pelo Angelo)

**A causa raiz NÃO foi fadiga do cabo.** O que aconteceu: **a peça que segurava o eixo quebrou (garfo), o eixo rodou dentro do dropout e estraçalhou o cabo.** O cabo é vítima, não causa.

Isso muda a prioridade:
- O conserto real é **garfo + braço de torque** (issues #11, #12, #13) — exatamente a cadeia já planejada. Sem isso, qualquer cabo novo vai pelo mesmo caminho.
- **Checagem crítica decorrente do giro do eixo:** o eixo tem faces planas ("flats") que engatam no dropout. Ao rodar, elas **provavelmente foram usinadas/arredondadas** — se estiverem comprometidas, o braço de torque não engata e é preciso eixo novo (ou braço do tipo abraçadeira, que agarra a parte redonda).
- Verificar também se o **slot do dropout abriu/deformou**.
- Como o cabo foi arrancado, vale testar se o motor ainda gira livre e reavaliar os halls (#15) depois da montagem.
- **Regen:** a Furiosa tem Battery Regen −12A. Com regen ativo, o torque de reação no eixo **inverte** em relação à tração — o braço de torque precisa segurar os dois sentidos (ou usar um de cada lado). Braço unidirecional pode afrouxar com regen.
- Alívio de tração do cabo continua boa prática, mas deixa de ser o ponto central: **com braço de torque, o eixo não roda e o cabo não é mais estraçalhado.**

### Conclusão sobre a bitola (11/09)

**6 mm² é o teto prático — não precisa nem vale ir além.**

| I (fase) | ΔV/fase em 2 m | Perda total (3 fases) | W/m por condutor |
|----------|----------------|-----------------------|------------------|
| 40 A (limite do Battery Max hoje) | 0,229 V | 27,5 W | 4,6 |
| 50 A | 0,287 V | 43,0 W | 7,2 |
| 58 A (≈3 kW elétricos a 60 V) | 0,333 V | 57,9 W | 9,6 |
| 90 A (pico do Motor Max) | 0,516 V | 139,3 W | 23,2 |

- A 58 A a perda é **58 W dentro de 3 kW = 1,9%** — irrelevante. Com silicone 200 °C está folgado.
- Ganho de 4→6 mm² a 50 A: 21 W. Ganho de 6→10 mm²: só 17 W — e custa rigidez e **não passa no eixo** (OD ~5,2 mm por fio, ~11 mm para as 3 fases em triângulo).
- **O limite não é o cabo externo, é o enrolamento interno do motor** (fio esmaltado, fração de mm). Superdimensionar o cabo por fora não compra nada.
- 6 mm² ≈ AWG 9/10; suporta com folga os 40-58 A contínuos e o pico de 90 A.
- **Atenção aos terminais:** com 6 mm², use bala de ≥4 mm (ideal 5,5 mm) ou terminal de anel — conector fino vira o novo gargalo.
- Confirmar que a variante de 6 mm² do anúncio mantém os 8 núcleos (3 fases + 5 halls) e o isolamento de silicone.

Referência de dimensionamento (fase do dianteiro: Motor Max 90A, Battery Max 40A — ver `specs/especificacoes.md`):

| AWG | Seção de cobre | Contínuo (livre) | Pico 10s |
|-----|----------------|------------------|----------|
| 14 | ~2,1 mm² | 15 A | 25 A |
| 12 | ~3,3 mm² | 20 A | 35 A |
| 10 | ~5,3 mm² | 35 A | 55 A |
| 8 | ~8,4 mm² | 50 A | 80 A |

- Cabos de eixo de hub motor de fábrica costumam ser **12 AWG** — já é o limite para passar pelo eixo oco.
- Se "metade" for **metade do diâmetro do cobre**, a área cai para ~1/4: um 12 AWG (3,3 mm²) viraria ~0,8 mm² (≈18 AWG), que aguenta ~10-15 A contínuos. Insuficiente para 40-50 A reais de fase.
- Diâmetro de cobre medido (feixe, sem isolamento) → seção aproximada: 1,0 mm ≈ 0,8 mm² | 1,2 mm ≈ 1,1 mm² | 1,6 mm ≈ 2,0 mm² | 2,0 mm ≈ 3,1 mm² | 2,6 mm ≈ 5,3 mm².
- Verificar também o isolamento: **silicone** (flexível, aguenta solda, 200 °C) vs **PVC** (derrete dentro do eixo — desclassifica o cabo).
- Julgar pelo cobre, não pela capa: cabo original costuma ter isolamento grosso, o que engana a comparação visual.

**Fios de Hall podem ser finos** (corrente de mA; 24-26 AWG é o normal) — o problema é só nas 3 fases.
