# N3-02 — Registro da segunda rodada de testes de mesa

**Versão do registro:** 1.0  
**Data:** 2026-12-21  
**Documento testado:** `N3-02-PROVA-INTERNA-METODO-V0.2.md`  
**Natureza:** simulação manual, conceitual e exclusivamente fictícia.  
**Status:** rodada concluída com ressalva documental identificada.

## 1. Objetivo

Repercorrer os quatro casos classificados como “Atende parcialmente” na primeira rodada (registro V1), utilizando as regras incorporadas à versão 0.2. A avaliação verifica se as regras agora permitem conduzir o cenário fictício e identificar evidências mínimas.

Não houve execução de software, uso de sistema real, entrevista, contato externo, operação com cliente ou validação institucional. Os resultados abaixo são avaliações documentais de mesa, não evidência de desempenho operacional.

## 2. Resultado consolidado

| Caso | Resultado | Síntese |
|---|---|---|
| T-03 — Duplicidade | Atende | Dois IDs permanecem preservados, com principal definido e referências cruzadas. |
| T-04 — Ausência de responsável | Atende | Exceção “Aguardando designação” registra escalonamento, data/hora e próximo ponto de revisão, sem inventar SLA. |
| T-07 — Correção antes do encerramento | Atende | Correção permanece em “Em andamento”, como novo ciclo, sem confundir com reabertura. |
| T-09 — Reabertura após encerramento | Atende parcialmente | Motivo, data/hora e autorização são exigidos, mas falta critério operacional explícito para selecionar o estado de retorno. |

**Total:** 3 atende; 1 atende parcialmente; 0 não atende.

## 3. Execução conceitual por caso

### T-03 — Duplicidade

**Cenário:** uma solicitação fictícia é registrada duas vezes, gerando os IDs ADM-2026-014 e ADM-2026-019.

**Percurso simulado:**
1. A conferência identifica que os registros representam a mesma solicitação.
2. O registro ADM-2026-014 é mantido como principal por já concentrar o acompanhamento válido.
3. O registro ADM-2026-019 recebe o marcador “Duplicada — vinculada ao ID principal”.
4. O ID principal é registrado no duplicado e a referência ao duplicado é adicionada ao principal.
5. Os dois históricos permanecem preservados.

**Evidências verificadas:** principal identificado; referências cruzadas; motivo documentado; nenhum registro ou evento apagado.

**Resultado:** **Atende.**

### T-04 — Ausência de responsável

**Cenário:** uma solicitação fictícia foi classificada, mas nenhuma pessoa/função executora está disponível para assumi-la.

**Percurso simulado:**
1. O registro passa a “Aguardando designação”.
2. A função escalada é registrada.
3. Data/hora do escalonamento e próximo ponto de revisão são anotados.
4. O registro permanece ativo e não é marcado como “Encaminhada”.
5. Quando há designação, registra-se o responsável funcional e o encaminhamento.

**Evidências verificadas:** estado de exceção; função escalada; data/hora; próximo ponto de revisão; ausência de SLA inventado; distinção entre designação e encaminhamento.

**Resultado:** **Atende.**

### T-07 — Correção antes do encerramento

**Cenário:** uma providência fictícia foi executada, mas a conferência identificou necessidade de correção antes de qualquer encerramento.

**Percurso simulado:**
1. O registro permanece/retorna a “Em andamento”.
2. A necessidade de correção e seu motivo são registrados como novo evento.
3. O novo ciclo de execução é identificado.
4. O evento anterior permanece no histórico.
5. Somente após conferência do resultado corrigido pode ocorrer encerramento.

**Evidências verificadas:** motivo da correção; novo ciclo; preservação do histórico; ausência de evento de reabertura.

**Resultado:** **Atende.**

### T-09 — Reabertura após encerramento

**Cenário:** uma solicitação fictícia anteriormente encerrada como “Concluída” recebe pedido válido de revisão.

**Percurso simulado:**
1. O pedido de revisão é registrado.
2. O motivo, data/hora e função autorizadora são documentados.
3. É criado evento de reabertura, preservando o encerramento anterior.
4. O documento prevê retorno a “Em conferência” ou a outro estado de trabalho indicado na decisão.

**Evidências verificadas:** motivo; data/hora; autorização funcional; evento de reabertura; preservação do encerramento anterior.

**Lacuna identificada:** a regra não define como escolher entre “Em conferência” e outro estado de trabalho. Sem critério, duas pessoas podem encaminhar o mesmo tipo de reabertura de formas diferentes.

**Resultado:** **Atende parcialmente.**

## 4. Achado novo

### A-05 — Critério de estado de retorno após reabertura

**Problema:** a versão 0.2 exige que a decisão indique o estado de retorno, mas não apresenta critério mínimo para essa escolha.

**Ajuste recomendado:**
- retornar a “Em conferência” quando for necessário revalidar escopo, informações, classificação ou enquadramento;
- retornar a “Em andamento” somente quando o objeto da providência já estiver claro, o responsável funcional estiver novamente designado e a revisão puder prosseguir sem nova conferência;
- se a reabertura exigir complemento do solicitante, utilizar “Aguardando informação”, registrando o pedido e a evidência de comunicação;
- registrar no evento de reabertura o estado de retorno escolhido e a justificativa;
- não restaurar automaticamente o estado anterior sem nova avaliação.

**Critério de aceite proposto:** toda reabertura deve identificar estado de retorno permitido, motivo da escolha, função autorizadora, data/hora e responsável funcional quando aplicável.

## 5. Conclusão da rodada

A versão 0.2 resolveu documentalmente três dos quatro pontos parcialmente atendidos na rodada inicial. O caso de reabertura melhorou, mas permanece parcialmente atendido pela falta de critério explícito de seleção do estado de retorno.

**Decisão técnica recomendada:** incorporar A-05 à documentação, abrir uma nova revisão controlada e repetir somente T-09 após o ajuste. Não declarar a prova integralmente aprovada enquanto o reteste não estiver registrado.

## 6. Limites e salvaguardas

- Cenário, IDs e situações são inteiramente fictícios.
- A rodada é manual e conceitual; não é teste automatizado nem execução de processo real.
- Não houve dados de pacientes, acolhidos, familiares ou qualquer pessoa real.
- Não houve acesso a sistemas, documentos ou contas de terceiros.
- Não houve contato externo, oferta, contratação ou piloto.
- O resultado não demonstra capacidade operacional, eficácia comercial ou validação de mercado.
- A N3-02 continua sem autorização para oferta comercial ou piloto externo.

## 7. Rastreabilidade

- Primeira rodada: `01-ESTRATEGIA/N3-02-REGISTRO-TESTES-MESA-V1.md`.
- Documento revisado: `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V0.2.md`.
- Revisão documental: PR #29.
- Próxima ação: incorporar A-05 e repetir T-09, mantendo o restante do histórico.

**Status final:** segunda rodada de mesa registrada; 3 casos atendidos e 1 parcialmente atendido; melhoria A-05 pendente de incorporação e reteste.
