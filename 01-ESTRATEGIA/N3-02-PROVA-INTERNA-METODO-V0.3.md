# N3-02 — Revisão documental integrada v0.3: critério de retorno após reabertura

**Versão:** 0.3 — complemento normativo à prova interna v0.2  
**Data:** 2026-12-21  
**Documento-base:** `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.2.md`  
**Origem da revisão:** achado A-05, registrado na segunda rodada de testes de mesa (PR #30).  
**Natureza:** revisão documental conceitual, com cenário integralmente fictício.  
**Status:** proposta para revisão e aprovação; não é validação operacional.

## 1. Objetivo e regra de prevalência

Esta revisão incorpora o achado A-05 e estabelece critérios explícitos para selecionar o estado de retorno após uma reabertura. O documento v0.2 permanece preservado como histórico. Este complemento deve ser lido em conjunto com a v0.2 e **prevalece somente** nos pontos relativos à reabertura, ao estado de retorno e aos respectivos campos e critérios de aceite.

Nenhuma outra regra da v0.2 é alterada por este complemento.

## 2. Critérios obrigatórios para selecionar o estado de retorno

Após autorização da reabertura, a função revisora/gestora deve avaliar a situação atual. O estado anterior ao encerramento não é restaurado automaticamente.

| Estado de retorno | Quando utilizar | Evidência/registro necessário |
|---|---|---|
| **Em conferência** | Quando for necessário revalidar escopo, informações, classificação, enquadramento ou suficiência do pedido. | Qual ponto precisa ser revalidado e por quê. |
| **Em andamento** | Somente quando o objeto da providência estiver claro, a conferência necessária já estiver satisfeita e houver responsável funcional novamente designado, apto a retomar a execução sem nova conferência. | Identificação da função responsável e justificativa para retomada direta. |
| **Aguardando informação** | Quando a continuidade depender de complemento do solicitante ou de outra fonte identificada no fluxo fictício. | Informação solicitada, destinatário funcional, data/hora e evidência ou referência da comunicação. |

Não utilizar outro estado como destino de retorno. Se a avaliação não permitir enquadramento em um dos três estados, manter a reabertura pendente de decisão da função revisora/gestora, sem iniciar execução e sem inventar estado alternativo. A decisão e sua pendência devem ser registradas no histórico.

## 3. Evento obrigatório de reabertura

Toda reabertura deve gerar um novo evento cronológico, sem apagar ou modificar o encerramento anterior. O evento deve conter:

1. ID da solicitação;
2. data e hora da solicitação e do registro da reabertura;
3. motivo objetivo da revisão;
4. função que autorizou a reabertura;
5. estado anterior ao encerramento, apenas para rastreabilidade;
6. estado de retorno selecionado;
7. justificativa vinculada ao critério da seção 2;
8. responsável funcional atual, quando aplicável;
9. informação solicitada e evidência/referência de comunicação, quando o retorno for “Aguardando informação”;
10. função responsável pelo registro do evento.

A reabertura é um **evento**, não um estado permanente. O estado vigente passa a ser o estado de retorno selecionado, conforme os critérios acima.

## 4. Atualizações vinculantes nas seções da v0.2

Para manter os artefatos harmonizados, aplicar as seguintes atualizações na leitura e uso da v0.2:

### 4.1 Seção 5.2 — Estados do processo

A descrição de “Reaberta” fica substituída por:

> **Reaberta — evento, não estado permanente:** evento autorizado após encerramento. A função revisora/gestora seleciona o estado de retorno entre “Em conferência”, “Em andamento” ou “Aguardando informação”, aplicando os critérios da revisão v0.3. O evento registra motivo, autorização, data/hora, estado escolhido e justificativa. O encerramento anterior permanece no histórico.

### 4.2 Seção 5.3 — Transição de reabertura

A transição de “Concluída” ou “Não atendida com justificativa” para reabertura fica condicionada a:
- pedido de revisão válido;
- motivo documentado;
- autorização da função revisora/gestora;
- avaliação do estado de retorno conforme seção 2 deste documento;
- registro completo do evento conforme seção 3.

O retorno não pode ser automático nem baseado exclusivamente no estado anterior.

### 4.3 Seção 8 — POP

No passo de reabertura após encerramento, substituir a orientação genérica por:

1. receber e registrar o pedido de revisão;
2. verificar se há motivo válido e obter autorização da função revisora/gestora;
3. avaliar se é necessária nova conferência, se a execução pode ser retomada com responsável designado ou se falta informação;
4. selecionar exclusivamente “Em conferência”, “Em andamento” ou “Aguardando informação”, conforme os critérios da seção 2;
5. registrar justificativa, função autorizadora, data/hora, estado de retorno e responsável funcional quando aplicável;
6. quando o retorno for “Aguardando informação”, registrar o conteúdo solicitado e a evidência/referência de comunicação;
7. preservar integralmente o histórico e o evento de encerramento anterior.

### 4.4 Seção 9 — Formulário

Para evento de reabertura, tornam-se obrigatórios os campos:
- motivo da reabertura;
- função autorizadora;
- data/hora;
- estado de retorno;
- justificativa da escolha;
- responsável funcional, quando aplicável;
- informação solicitada e evidência de comunicação, se “Aguardando informação”.

### 4.5 Seção 10 — Checklist

Acrescentar à lista de encerramento, cancelamento e reabertura:
- [ ] Estado de retorno escolhido entre os três permitidos, conforme critério documentado.
- [ ] Justificativa demonstra por que o critério se aplica.
- [ ] Responsável funcional está identificado quando o retorno for “Em andamento”.
- [ ] Pedido e evidência de comunicação estão registrados quando o retorno for “Aguardando informação”.
- [ ] Encerramento anterior e histórico permanecem preservados.

### 4.6 Seção 13 — Critérios de aceite

O critério genérico de reabertura passa a exigir que:
- toda reabertura tenha motivo, data/hora e autorização funcional;
- o estado de retorno seja um dos três permitidos;
- a justificativa corresponda ao critério de seleção;
- “Em andamento” somente seja escolhido com responsável funcional designado e objeto claro;
- “Aguardando informação” contenha pedido e evidência/referência de comunicação;
- o encerramento anterior permaneça preservado;
- não haja restauração automática do estado anterior.

## 5. Reteste documental T-09 — roteiro

Após a incorporação desta revisão, repetir manualmente o caso T-09 com cenários fictícios independentes:

| Cenário | Condição apresentada | Resultado esperado |
|---|---|---|
| T-09A | Escopo, informação ou classificação precisa ser revalidado | Retorno a “Em conferência”, com ponto de revalidação justificado. |
| T-09B | Objeto claro, conferência satisfeita e responsável funcional designado | Retorno a “Em andamento”, com função responsável e justificativa. |
| T-09C | Falta complemento do solicitante | Retorno a “Aguardando informação”, com pedido e evidência/referência de comunicação. |
| T-09D | Não há base suficiente para escolher um dos três estados | Não iniciar execução; registrar pendência de decisão da função revisora/gestora. |

**Evidências mínimas:** motivo; autorização; data/hora; estado escolhido; justificativa; responsável funcional quando aplicável; comunicação quando aplicável; preservação do encerramento e do histórico.

Cada cenário deve ser classificado separadamente como “Atende”, “Atende parcialmente”, “Não atende” ou “Não testado”. O reteste é manual, conceitual e fictício; não deve ser descrito como teste de software ou validação em operação real.

## 6. Limites e salvaguardas

- Todos os cenários, registros, funções e situações são fictícios.
- Não utilizar dados de pacientes, acolhidos, familiares ou pessoas reais.
- Não realizar contato externo, entrevista, oferta, contratação ou piloto.
- Esta revisão não comprova capacidade operacional, eficácia comercial ou validação de mercado.
- N3-02 permanece sem autorização para oferta comercial ou piloto externo.
- Qualquer uso em organização real exigiria diagnóstico, adaptação, aprovação, definição de papéis e validações próprias.

## 7. Rastreabilidade

- Prova interna v0.2: `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.2.md`.
- Primeira rodada: `01-ESTRATEGIA/N3-02-REGISTRO-TESTES-MESA-V1.md`.
- Segunda rodada: `01-ESTRATEGIA/N3-02-REGISTRO-TESTES-MESA-V2.md` (PR #30).
- Achado incorporado: A-05 — critério de estado de retorno após reabertura.
- Próxima etapa: reteste manual e fictício dos cenários T-09A a T-09D, em registro separado.

**Status:** revisão v0.3 proposta, aguardando aprovação. Não declarar a prova integralmente aprovada antes do reteste e de sua avaliação documentada.
