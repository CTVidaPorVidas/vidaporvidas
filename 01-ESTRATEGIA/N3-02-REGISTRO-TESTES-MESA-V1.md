# N3-02 — Registro dos testes de mesa da prova interna

**Versão:** 0.1  
**Data:** 2026-12-21  
**Base:** `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V1.md`  
**Natureza:** simulação documental manual, com cenários integralmente fictícios.  
**Status:** rodada inicial concluída; ajustes documentais recomendados. Não é teste em sistema, auditoria de organização real ou validação com cliente.

## 1. Objetivo e método

Percorrer os dez casos de teste previstos na prova interna para verificar se o fluxo TO-BE, o POP, o formulário e o checklist oferecem orientação suficiente para tratar solicitações administrativas fictícias do início ao encerramento.

A simulação foi conduzida por leitura estruturada das regras documentadas e percurso lógico de cada caso. Não foram usados sistemas, dados pessoais, documentos ou instituições reais. Não houve execução automatizada nem coleta empírica.

### Critério de avaliação

- **Atende:** a documentação atual permite percorrer o cenário e identificar a ação esperada sem criar regra nova.
- **Atende parcialmente:** o caminho geral é compreensível, mas falta uma regra, campo ou evidência para concluir o cenário com rastreabilidade.
- **Não atende:** a documentação não fornece caminho minimamente seguro para o caso.

## 2. Resultado consolidado

| Nº | Cenário fictício | Resultado | Observação |
|---:|---|---|---|
| 1 | Solicitação completa recebida e encaminhada | Atende | Registro, classificação, designação e histórico estão previstos. |
| 2 | Solicitação com campos obrigatórios ausentes | Atende | O POP orienta solicitar complemento e usar “Aguardando informação”. |
| 3 | Solicitação duplicada | Atende parcialmente | Há orientação para vincular ao registro principal, mas falta definir qual registro prevalece e como preservar o vínculo. |
| 4 | Solicitação sem responsável disponível | Atende parcialmente | Há escalonamento ao responsável pelo processo, mas falta registrar prazo/retorno esperado ou estado de exceção específico. |
| 5 | Solicitação aguardando informação | Atende | O estado e a ação de solicitar complemento estão previstos; falta apenas evidência padronizada da solicitação de complemento. |
| 6 | Solicitação fora do escopo | Atende | O POP orienta registrar e encaminhar ao canal competente, quando conhecido. |
| 7 | Solicitação concluída com necessidade de correção | Atende parcialmente | A devolução para correção está prevista, mas não há regra explícita para reabrir, preservar a conclusão anterior e contar ciclos de correção. |
| 8 | Solicitação cancelada | Atende | Existe estado “Cancelada pelo solicitante”; a data e o motivo devem constar no histórico. |
| 9 | Solicitação reaberta | Atende parcialmente | A reabertura é citada, mas faltam gatilho, responsável pela autorização e regra de retorno ao fluxo. |
| 10 | Solicitação encerrada com comunicação registrada | Atende | O fluxo exige comunicação ao solicitante; a evidência deve ser registrada no histórico. |

**Resultado:** 6 casos atendem e 4 atendem parcialmente. Nenhum caso foi classificado como “Não atende”. Essa contagem descreve somente a leitura simulada do pacote documental e não representa desempenho operacional.

## 3. Achados e melhorias necessárias

### A-01 — Registro de eventos e histórico

**Achado:** o formulário prevê “última atualização” e histórico, mas não define um registro de eventos com data, estado anterior/novo, responsável e observação.

**Melhoria:** adotar histórico cronológico append-only no desenho do processo, sem sobrescrever eventos anteriores. Cada evento deve conter: data/hora, ID da solicitação, ação, estado anterior, estado novo, função responsável e observação objetiva.

**Critério de aceite:** um revisor consegue reconstruir toda a trajetória do registro sem depender de memória ou mensagens externas.

### A-02 — Solicitações duplicadas

**Achado:** há orientação para vincular ao registro principal, mas não há critério para escolher o registro principal ou tratar o registro duplicado.

**Melhoria:** definir que o responsável pelo registro verifica duplicidade; mantém um ID principal; registra no duplicado a referência cruzada ao principal e encerra o duplicado com motivo “Duplicidade”, sem apagar nenhum histórico. A regra deverá ser aprovada antes de uso real.

**Critério de aceite:** ambos os IDs permanecem rastreáveis e o registro principal concentra o acompanhamento.

### A-03 — Ausência temporária de responsável

**Achado:** o escalonamento está previsto, mas o estado e a evidência de tratamento da exceção não estão padronizados.

**Melhoria:** manter a solicitação ativa, marcar “Aguardando designação” como estado de exceção proposto, registrar a função escalada, a data e o próximo ponto de revisão. Não inventar prazo de SLA.

**Critério de aceite:** a solicitação não é considerada encaminhada nem encerrada enquanto não houver responsável ou decisão funcional registrada.

### A-04 — Correção e reabertura

**Achado:** a documentação não distingue claramente correção antes do encerramento, reabertura após encerramento e cancelamento.

**Melhoria:** separar os eventos:
- **Correção antes do encerramento:** retorna ao estado “Em andamento”, preservando a tentativa anterior no histórico.
- **Reabertura após encerramento:** exige motivo, data e responsável funcional que autorizou a reabertura.
- **Cancelamento:** somente por solicitação ou motivo válido registrado; preserva o histórico e não equivale a conclusão do serviço.

**Critério de aceite:** os três caminhos são identificáveis e não apagam registros anteriores.

## 4. Ajustes de consistência documental recomendados

1. Incluir no formulário campos de data/hora do evento, função responsável pela atualização e evidência de comunicação/encaminhamento.
2. Acrescentar os estados de exceção “Aguardando designação” e “Duplicada — vinculada ao ID principal”, ou documentar seu tratamento como marcadores sem alterar a taxonomia principal.
3. Definir transições permitidas entre estados, especialmente para correção, cancelamento e reabertura.
4. Distinguir “concluída” de “não atendida com justificativa” e de “cancelada”.
5. Acrescentar motivo obrigatório para cancelamento, reabertura, duplicidade e não atendimento.
6. Definir um padrão de histórico cronológico que preserve o registro anterior.
7. Alinhar os campos e estados do formulário, POP, checklist e fluxo TO-BE.

## 5. Matriz de rastreabilidade dos critérios

| Critério de aceite da prova | Resultado da rodada | Evidência/observação |
|---|---|---|
| ID e histórico em todas as simulações | Parcial | ID previsto; histórico precisa de estrutura mínima de eventos. |
| Nenhuma solicitação sem estado | Parcial | Estados principais existem; falta estado/controle claro para ausência de designação e duplicidade. |
| Ativas com responsável ou exceção escalada | Parcial | Escalonamento previsto; falta evidência padronizada e estado de exceção. |
| Encerramento com resultado ou justificativa | Atende | POP prevê providência ou razão de não atendimento. |
| Consistência de campos e estados entre documentos | Parcial | Há alinhamento geral, mas faltam campos de evento e transições. |
| Exceções com tratamento | Parcial | Há tratamento textual; alguns casos carecem de regras operacionais detalhadas. |
| Versão e status documental identificados | Atende | Os documentos possuem versão/status. |
| Nenhum dado real ou sensível utilizado | Atende | Simulação inteiramente fictícia. |
| Processo compreensível sem explicação oral | Parcial | Fluxo principal é compreensível; exceções identificadas precisam de detalhamento. |

## 6. Conclusão da rodada

A prova documental apresenta uma estrutura inicial coerente para o fluxo principal de solicitações administrativas. Os testes de mesa identificaram lacunas pontuais de rastreabilidade e tratamento de exceções, especialmente em duplicidade, ausência de responsável, correção e reabertura.

**Conclusão:** o método é promissor como protótipo documental interno, mas a versão 0.1 ainda precisa de ajustes antes de ser considerada pacote demonstrativo consistente. Não declarar a prova aprovada ou concluída integralmente.

## 7. Próxima revisão documental

Na próxima revisão da prova N3-02:
- incorporar as sete melhorias de consistência;
- atualizar o fluxo de estados e transições;
- revisar POP, formulário e checklist em conjunto;
- repetir os quatro casos parcialmente atendidos;
- registrar evidências de aceite por critério.

A próxima revisão permanece interna e fictícia. Não autoriza contato externo, divulgação, contratação, acesso a sistemas/dados reais ou piloto em instituição.

## 8. Limitações e guardrails

- O teste foi manual e conceitual; não houve execução de sistema.
- Os resultados não comprovam desempenho, economia, redução de erros ou resultados de qualquer organização.
- Não houve validação por usuário externo, auditor, cliente ou especialista independente.
- Não foram definidos custos, prazos, SLA, metas, equipe ou capacidade de execução.
- A N3-02 permanece não liberada comercialmente; qualquer piloto externo depende de autorização humana específica e dos portões definidos na matriz de seleção e auditoria de prontidão.
