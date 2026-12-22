# N3-02 — Revisão documental integrada v0.4: autorização e enquadramento da reabertura

**Versão:** 0.4 — complemento normativo à prova interna v0.3  
**Data:** 2026-12-22  
**Documento-base:** `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.3.md`  
**Origem da revisão:** achado A-06, registrado na análise de consistência do reteste T-09D.  
**Natureza:** revisão documental conceitual, com cenários integralmente fictícios.  
**Status:** proposta para revisão e aprovação; não é validação operacional.

## 1. Objetivo e regra de prevalência

Esta revisão incorpora o achado A-06 e explicita a separação entre: (a) recebimento de pedido de revisão ainda não autorizado; (b) autorização da reabertura; e (c) decisão do estado de retorno após autorização.

A v0.3 permanece preservada como histórico e continua aplicável em todos os pontos não alterados por este complemento. Esta v0.4 prevalece somente quanto às fases, registros e critérios de aceite relacionados à autorização e ao enquadramento da reabertura.

A pendência de enquadramento após autorização é uma **pendência decisória interna**, não um novo estado do processo. Não autoriza início de execução.

## 2. Fases distintas do procedimento

### 2.1 Pedido de revisão recebido — ainda não autorizado

O recebimento do pedido não equivale à autorização de reabertura. Nesta fase:

- registrar ID da solicitação, data/hora do recebimento, motivo apresentado e função responsável pela análise;
- verificar a existência e suficiência inicial do motivo, sem presumir autorização;
- registrar a fase como pedido em análise, sem alterar o estado vigente nem registrar evento de reabertura autorizada;
- não selecionar estado de retorno;
- não iniciar ou retomar execução com fundamento exclusivo no pedido;
- encaminhar à função revisora/gestora competente para decisão de autorização.

**Campos mínimos:** ID; data/hora do pedido; motivo; função que recebeu/registrou; função responsável pela análise; situação “aguardando decisão de autorização”; eventual informação faltante.

### 2.2 Reabertura autorizada — enquadramento do retorno pendente

Quando a função revisora/gestora autorizar expressamente a reabertura, mas os elementos ainda não permitirem selecionar um dos três estados de retorno da v0.3:

- registrar a autorização, a função autorizadora e a data/hora;
- registrar que a decisão de enquadramento do retorno permanece pendente;
- identificar a função responsável por concluir essa decisão e os elementos/avaliações que faltam;
- preservar o encerramento anterior e todo o histórico;
- não iniciar execução nem atribuir estado alternativo;
- não tratar a pendência decisória como um estado permanente ou como autorização implícita para execução.

A pendência termina somente quando a função competente documentar a seleção justificada de um dos três estados permitidos na v0.3: “Em conferência”, “Em andamento” ou “Aguardando informação”. Se os elementos continuarem insuficientes, a execução permanece bloqueada e a pendência deve ser mantida e reavaliada pela função competente.

**Campos mínimos:** ID; referência ao pedido; motivo; decisão expressa de autorização; função autorizadora; data/hora da autorização; indicação “enquadramento do retorno pendente”; função responsável pela decisão de enquadramento; informação/avaliação faltante; registro de que não houve início de execução.

### 2.3 Reabertura autorizada e retorno enquadrado

Somente após autorização expressa e seleção fundamentada de um estado permitido, registrar o evento completo e aplicar os critérios da v0.3:

- **Em conferência:** quando escopo, informação, classificação, enquadramento ou suficiência precisarem ser revalidados;
- **Em andamento:** somente com objeto claro, conferência satisfeita e responsável funcional novamente designado e apto a retomar;
- **Aguardando informação:** quando a continuidade depender de complemento identificado, com pedido e evidência/referência de comunicação.

Registrar estado escolhido, justificativa, função autorizadora, data/hora, responsável funcional quando aplicável e demais evidências exigidas pela v0.3. O estado anterior ao encerramento não é restaurado automaticamente.

## 3. Regra de bloqueio e rastreabilidade

Em nenhuma das duas primeiras fases (pedido ainda não autorizado; ou reabertura autorizada com enquadramento pendente) pode haver início ou retomada de execução.

O histórico deve preservar eventos cronológicos, sem apagar ou alterar registros anteriores. Cada registro deve permitir identificar claramente a fase em que se encontra, quem praticou ou analisou o ato, quando ocorreu, qual decisão foi tomada e qual providência permanece pendente.

É vedado:
- registrar pedido recebido como se fosse autorização;
- presumir autorização pelo simples recebimento ou análise do pedido;
- registrar reabertura autorizada sem identificar a função autorizadora e a data/hora;
- selecionar estado de retorno sem base suficiente;
- criar estado alternativo para contornar a falta de enquadramento;
- iniciar execução enquanto a autorização ou o enquadramento necessário estiver pendente.

## 4. Atualizações vinculantes para leitura e uso da v0.3

### 4.1 Procedimento de reabertura

A orientação genérica de receber pedido, obter autorização e selecionar retorno deve ser interpretada em três etapas sequenciais:

1. **Recebimento e análise do pedido:** registrar o pedido, motivo, data/hora e funções envolvidas; ainda não há reabertura autorizada.
2. **Decisão de autorização:** registrar decisão expressa, função autorizadora e data/hora. Se não autorizado, não reabrir. Se autorizado, seguir para enquadramento.
3. **Enquadramento do retorno:** selecionar um dos três estados permitidos pela v0.3, com justificativa. Se não houver base suficiente, registrar pendência decisória interna, identificar responsável e elementos faltantes, e bloquear a execução.

### 4.2 Formulário — campos por fase

**Fase A — pedido ainda não autorizado:** ID; data/hora do pedido; motivo; função registradora; função responsável pela análise; situação da autorização; informação faltante, quando aplicável.

**Fase B — reabertura autorizada, enquadramento pendente:** referência ao pedido; decisão de autorização; função autorizadora; data/hora; função responsável pelo enquadramento; elementos faltantes; confirmação de bloqueio de execução.

**Fase C — retorno enquadrado:** todos os campos de autorização e os campos de estado de retorno, justificativa, responsável funcional e comunicação aplicáveis, conforme v0.3.

Os campos de autorização não podem ser preenchidos retroativamente por inferência. Quando não houver autorização, registrar expressamente “não autorizada” ou “aguardando decisão”, conforme o caso.

### 4.3 Checklist complementar

- [ ] O pedido foi distinguido de uma reabertura autorizada.
- [ ] A decisão de autorização está explícita e tem função e data/hora identificadas.
- [ ] Se não autorizado ou aguardando decisão, nenhum estado de retorno foi selecionado.
- [ ] Se autorizado, mas sem base para enquadramento, a pendência decisória e o responsável estão registrados.
- [ ] Nenhuma execução começou enquanto autorização ou enquadramento necessário estava pendente.
- [ ] Quando enquadrado, foi selecionado exclusivamente um dos três estados da v0.3, com justificativa.
- [ ] O encerramento anterior e o histórico foram preservados.

### 4.4 Critérios de aceite complementares

O fluxo atende quando:
- pedido recebido não é confundido com autorização;
- autorização, quando concedida, é expressa e rastreável por função e data/hora;
- pedido não autorizado permanece sem evento de reabertura e sem estado de retorno;
- reabertura autorizada sem base de enquadramento permanece em pendência decisória interna, sem estado alternativo e sem execução;
- a função responsável e os elementos faltantes são identificados na pendência;
- após enquadramento, somente um dos três estados definidos na v0.3 é aplicado, com justificativa;
- histórico e encerramento anterior permanecem íntegros.

## 5. Reteste documental complementar T-09D1 e T-09D2

Após aprovação desta revisão, realizar reteste manual, conceitual e fictício, registrando evidências separadas:

| Cenário | Condição | Resultado esperado |
|---|---|---|
| T-09D1 | Pedido recebido, ainda sem autorização | Pedido em análise; sem reabertura autorizada, sem estado de retorno e sem execução. |
| T-09D2 | Reabertura expressamente autorizada, mas sem base para escolher estado | Autorização, função e data/hora registradas; enquadramento pendente com responsável e elementos faltantes; sem estado alternativo ou execução. |

Classificar cada cenário separadamente como “Atende”, “Atende parcialmente”, “Não atende” ou “Não testado”. Não antecipar resultados: a classificação depende da execução documental do reteste e das evidências registradas.

## 6. Limites e salvaguardas

- Todos os cenários, registros, funções, IDs e horários são fictícios.
- Não utilizar dados de pacientes, acolhidos, familiares ou pessoas reais.
- Não realizar contato externo, entrevista, oferta, contratação ou piloto.
- Esta revisão não comprova capacidade operacional, eficácia comercial ou validação de mercado.
- N3-02 permanece sem autorização para oferta comercial ou piloto externo.
- Qualquer uso em organização real exigiria diagnóstico, adaptação, aprovação, definição de papéis e validações próprias.

## 7. Rastreabilidade

- Prova interna v0.2: `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.2.md`.
- Revisão documental v0.3: `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.3.md`.
- Reteste T-09: `01-ESTRATEGIA/N3-02-REGISTRO-RETESTE-T09-V1.md`.
- Análise do achado A-06: `01-ESTRATEGIA/N3-02-ANALISE-CONSISTENCIA-T09D-A06-V1.md`.
- Próxima etapa: reteste manual e fictício dos subcenários T-09D1 e T-09D2, em registro separado.

**Status:** revisão v0.4 aprovada e incorporada à `main` pelo PR #34 (merge commit `7a3b3dc69f6ce168da859676ee0e7abd9bb8d3cc`). Os retestes complementares T-09D1 e T-09D2 foram registrados no documento `01-ESTRATEGIA/N3-02-REGISTRO-RETESTE-T09D1-D2-V1.md` e incorporados à `main` pelo PR #35 (merge commit `a7a307e219e56fda2f8dc349486205d7284ac803`). O ramo de autorização expressamente negada foi retestado separadamente em `01-ESTRATEGIA/N3-02-REGISTRO-RETESTE-T09E-NEGATIVA-AUTORIZACAO-V1.md`, ainda sujeito à revisão humana. Os resultados permanecem limitados à consistência documental fictícia; não representam validação operacional nem autorização de piloto.
