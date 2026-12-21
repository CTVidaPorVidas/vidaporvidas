# N3-02 — Prova interna de método: processos, documentação e rotina de gestão

**Versão:** 0.2  
**Data:** 2026-12-21  
**Status:** revisão documental integrada para nova rodada de testes de mesa; permanece protótipo fictício e interno.  
**Candidata:** N3-02 — Processos, documentação e rotina de gestão.  
**Base:** versão 0.1 e registro da primeira rodada de testes de mesa (PR #28).  
**Natureza:** exercício conceitual com cenário integralmente fictício.

## 1. Objetivo e controle desta revisão

Esta versão incorpora os quatro achados da primeira rodada de testes de mesa — histórico de eventos, duplicidade, ausência de responsável e distinção entre correção, reabertura e cancelamento — e harmoniza fluxo TO-BE, estados, POP, formulário, checklist e critérios de aceite.

A revisão documental não equivale à repetição dos testes. Os quatro casos parcialmente atendidos deverão ser percorridos novamente em nova rodada, com resultados e evidências registrados separadamente.

A prova busca avaliar clareza, consistência, rastreabilidade, tratamento de exceções, usabilidade documental e controle de versão. Não comprova experiência com clientes, resultados institucionais, capacidade operacional instalada, disponibilidade de equipe ou autorização para prestar serviços.

## 2. Cenário fictício, premissas e limites

**Organização fictícia:** Instituto Horizonte Administrativo, nome inventado exclusivamente para este exercício.  
**Contexto:** organização de pequeno porte que recebe solicitações administrativas internas de diferentes áreas e precisa evitar pedidos dispersos, perda de informações, ausência de responsável e falta de retorno.  
**Processo:** recebimento, registro, classificação administrativa, encaminhamento, acompanhamento e encerramento de solicitações internas.

Exemplos hipotéticos: manutenção de equipamento administrativo, reposição de material de escritório, atualização de cadastro institucional não sensível e pedido de apoio logístico.

Todas as situações, pessoas, áreas, registros, datas e exemplos são hipotéticos. Não representam a rotina, estrutura ou desempenho de qualquer instituição real.

### Fora do escopo

- pacientes, acolhidos, familiares, prontuários, dados de saúde ou informações clínicas;
- admissão, tratamento, prescrição, evolução terapêutica ou decisão profissional;
- movimentação bancária, aprovação de pagamentos, escrituração, contabilidade ou parecer jurídico;
- documentos reais, credenciais, sistemas, contas ou repositórios de terceiros;
- implantação em organização real, contratação, divulgação ou compromisso comercial.

**Princípio:** registrar somente informações necessárias à finalidade administrativa. Não inserir dados pessoais reais ou informações sensíveis.

## 3. Escopo e fronteiras

**Início:** recebimento de uma solicitação administrativa pelo canal interno fictício.  
**Fim:** conclusão comunicada; ou encerramento como não atendida com justificativa; ou cancelamento válido registrado. A duplicidade é tratada por vínculo ao registro principal, sem apagar o histórico do registro duplicado.

**Entradas mínimas:** ID, data/hora de recebimento, área solicitante fictícia, categoria, descrição objetiva, prioridade declarada sujeita a validação funcional, responsável ou exceção de designação, estado e histórico de eventos.

**Saídas:** registro identificável, classificação, encaminhamento, acompanhamento, resultado ou justificativa, comunicação registrada e histórico preservado.

## 4. Diagnóstico AS-IS — hipótese fictícia

| Etapa hipotética | Problema simulado | Efeito possível |
|---|---|---|
| Pedido informal | Informações incompletas | Retrabalho |
| Encaminhamento verbal | Responsável não registrado | Falta de acompanhamento |
| Atualização por mensagens | Histórico fragmentado | Dificuldade de reconstrução |
| Conclusão sem confirmação | Falta de retorno padronizado | Dúvida ou reabertura |
| Arquivamento informal | Encerramento sem padrão | Baixa rastreabilidade |

São premissas didáticas, não achados de auditoria de organização real.

## 5. Fluxo TO-BE e modelo de estados

### 5.1 Fluxo principal

1. Receber a solicitação no canal fictício.
2. Registrar e gerar ID único.
3. Conferir os campos mínimos.
4. Solicitar complemento quando houver informação insuficiente.
5. Verificar duplicidade antes de criar ou encaminhar novo acompanhamento.
6. Classificar a solicitação dentro das categorias administrativas fictícias.
7. Designar responsável funcional; se indisponível, aplicar a exceção “Aguardando designação”.
8. Analisar administrativamente escopo e suficiência das informações.
9. Executar/acompanhar a providência, registrando cada evento relevante.
10. Conferir resultado; se houver pendência de correção antes do encerramento, retornar a “Em andamento”.
11. Encerrar com resultado ou justificativa, ou registrar cancelamento válido.
12. Comunicar o solicitante e preservar o histórico.
13. Se houver pedido válido após encerramento, registrar reabertura como evento e retornar ao fluxo com autorização funcional documentada.

### 5.2 Estados do processo

| Estado | Natureza | Significado e regra |
|---|---|---|
| Recebida | Principal | Solicitação registrada com ID e data/hora. |
| Em conferência | Principal | Verificação de campos, escopo e possível duplicidade. |
| Aguardando informação | Principal | Depende de complemento solicitado; registrar o que foi pedido e a evidência de comunicação. |
| Classificada | Principal | Categoria administrativa definida. |
| Aguardando designação | Exceção ativa | Ainda não há responsável designado; registrar função escalada, data e próximo ponto de revisão, sem inventar SLA. |
| Encaminhada | Principal | Responsável funcional designado e encaminhamento registrado. |
| Em andamento | Principal | Providência em execução ou acompanhamento. |
| Concluída | Final | Providência realizada, conferida e comunicada. |
| Não atendida com justificativa | Final | Não foi possível atender; motivo e comunicação registrados. Não equivale a conclusão da providência. |
| Cancelada | Final | Cancelamento válido registrado com motivo, data/hora e origem. Não equivale a conclusão. |
| Duplicada — vinculada ao ID principal | Marcador de encerramento | Registro duplicado vinculado ao principal; preservar ambos os IDs e seus históricos. |
| Reaberta | Evento, não estado permanente | Evento autorizado após encerramento; o registro retorna a “Em conferência” ou ao estado de trabalho indicado na decisão, mantendo o encerramento anterior no histórico. |

Os estados são uma proposta documental fictícia. Não definem SLA, prazos de atendimento ou regra aprovada para organização real.

### 5.3 Transições permitidas

| Origem | Destino/ação | Condição e registro obrigatório |
|---|---|---|
| Recebida | Em conferência | ID e recebimento registrados. |
| Em conferência | Aguardando informação | Campo ausente ou dúvida objetiva; registrar solicitação de complemento e evidência de envio. |
| Aguardando informação | Em conferência | Complemento recebido; registrar data/hora e conteúdo administrativo necessário. |
| Em conferência | Duplicada — vinculada ao ID principal | Duplicidade confirmada; registrar ID principal, motivo e referência cruzada. |
| Em conferência | Classificada | Dados mínimos suficientes e escopo administrativo confirmado. |
| Classificada | Aguardando designação | Nenhum responsável disponível; registrar escalonamento, função acionada e próximo ponto de revisão. |
| Aguardando designação | Encaminhada | Responsável funcional designado e encaminhamento documentado. |
| Classificada | Encaminhada | Responsável funcional designado. |
| Encaminhada | Em andamento | Recebimento/assunção pelo responsável registrado. |
| Em andamento | Aguardando informação | Dependência de complemento; registrar o pedido e a evidência. |
| Aguardando informação | Em andamento | Informação recebida e conferida. |
| Em andamento | Em andamento | Correção antes do encerramento; registrar motivo, ciclo de correção e preservação do evento anterior. |
| Em andamento | Concluída | Providência conferida e comunicação registrada ou preparada conforme fluxo fictício. |
| Em andamento | Não atendida com justificativa | Impedimento ou impossibilidade fundamentada; registrar motivo e comunicação. |
| Recebida, Em conferência, Aguardando informação, Classificada, Aguardando designação, Encaminhada ou Em andamento | Cancelada | Solicitação de cancelamento ou motivo válido; registrar origem, motivo e responsável pelo registro. |
| Concluída ou Não atendida com justificativa | Reaberta (evento) | Solicitação de revisão válida; registrar motivo, data/hora e função que autorizou; retornar ao estado de trabalho indicado. |
| Qualquer estado não final | Duplicada — vinculada ao ID principal | Somente após verificação; preservar histórico e referência cruzada. |

**Bloqueios:** não encerrar como “Concluída” sem resultado conferido; não usar “Cancelada” para mascarar não atendimento; não apagar nem sobrescrever eventos; não considerar solicitação encaminhada enquanto não houver responsável designado; não reabrir sem motivo e autorização funcional registrados.

### 5.4 Regra de escolha do registro principal

Quando dois registros representarem a mesma solicitação:
1. comparar conteúdo e data/hora de recebimento;
2. manter como principal o registro que já concentre o acompanhamento válido ou, se ambos estiverem no início, o registro mais antigo;
3. se a regra anterior não resolver, o responsável pelo processo registra a decisão e o motivo;
4. no registro duplicado, inserir o ID principal e encerrar com o marcador “Duplicada — vinculada ao ID principal”;
5. no registro principal, inserir referência ao ID duplicado;
6. preservar os históricos dos dois IDs. Não excluir registros nem transferir eventos apagando a origem.

## 6. Histórico cronológico de eventos

O histórico deve ser cronológico, cumulativo e não sobrescrito (*append-only* no desenho do processo). Uma correção é registrada como novo evento; não se edita silenciosamente o evento anterior.

Cada evento deve conter, no mínimo:

- data e hora;
- ID da solicitação;
- ação/evento realizado;
- estado anterior;
- estado novo ou indicação de que não houve mudança de estado;
- função responsável pelo registro;
- observação objetiva e motivo, quando aplicável;
- evidência/referência da comunicação ou encaminhamento, quando houver;
- ID relacionado, quando envolver duplicidade ou vínculo.

Se houver erro em um registro, acrescentar evento de retificação que identifique o evento corrigido, o motivo e a informação correta. Preservar a entrada original. O modelo não especifica tecnologia, política de retenção ou controle de acesso; esses pontos dependeriam de definição e validação próprias antes de qualquer uso real.

## 7. Papéis funcionais

| Papel fictício | Responsabilidade | Limite |
|---|---|---|
| Solicitante | Descrever necessidade, complementar informação e solicitar cancelamento/revisão | Não define sozinho prioridade ou executor |
| Registro administrativo | Registrar, conferir campos, verificar duplicidade e manter histórico | Não aprova despesa nem decide assunto técnico |
| Responsável de área | Avaliar enquadramento e indicar encaminhamento | Atua dentro da alçada fictícia |
| Executor designado | Realizar providência autorizada e atualizar andamento | Não amplia escopo sem validação |
| Revisor/gestor funcional | Conferir conclusão e tratar exceções, inclusive autorizar reabertura conforme regra fictícia | Não substitui decisão técnica especializada |
| Responsável pelo processo | Resolver impasses de designação, revisar documentos e indicadores | Não assume automaticamente funções legais, financeiras ou técnicas |

Em operação real, papéis, alçadas, substituições, segregação de funções e autorizações precisariam ser definidos e validados pela organização responsável.

## 8. POP-N3-02-001 — Gestão de solicitações administrativas internas

**Finalidade:** padronizar recebimento, registro, classificação, encaminhamento, acompanhamento e encerramento.  
**Responsável pelo processo:** função a definir pela organização.  
**Frequência:** conforme demanda fictícia.  
**Registros:** formulário de solicitação e histórico cronológico.

### Procedimento operacional

1. Receber a solicitação pelo canal fictício definido.
2. Criar ID único e registrar data/hora de recebimento.
3. Conferir os campos mínimos e a pertinência administrativa.
4. Verificar possível duplicidade antes de abrir acompanhamento independente.
5. Se faltarem informações, registrar o que precisa ser complementado, comunicar o solicitante e usar “Aguardando informação”.
6. Se for duplicada, aplicar a regra da seção 5.4, registrar referências cruzadas e preservar os dois históricos.
7. Classificar a solicitação em categoria controlada.
8. Designar responsável funcional e registrar a função e o encaminhamento.
9. Se não houver responsável disponível, manter ativa em “Aguardando designação”, registrar a função escalada, data/hora e próximo ponto de revisão. Não criar prazo de SLA.
10. O responsável designado registra o recebimento/assunção e inicia “Em andamento”.
11. Registrar cada mudança relevante como novo evento, com estado anterior/novo, função responsável e observação.
12. Se houver necessidade de correção antes do encerramento, manter/retornar a “Em andamento”, indicar o ciclo e preservar a tentativa anterior.
13. Se a providência for realizada, conferir o resultado, encerrar como “Concluída” e registrar evidência da comunicação.
14. Se não for possível atender, encerrar como “Não atendida com justificativa”, com motivo e comunicação registrados.
15. Se houver cancelamento válido, registrar origem, motivo, data/hora e função que documentou; usar “Cancelada”.
16. Após encerramento, eventual reabertura exige motivo, data/hora e autorização da função revisora/gestora. Registrar o evento “Reabertura” e o estado de retorno.
17. Arquivar conforme política que venha a ser definida pela organização responsável, preservando o histórico.

### Tratamento de exceções

- **Informação insuficiente:** “Aguardando informação”; registrar pedido e evidência de comunicação.
- **Fora do escopo:** registrar motivo e encaminhar ao canal competente, quando conhecido; não assumir decisão técnica.
- **Ausência de responsável:** “Aguardando designação”; registrar escalonamento e próximo ponto de revisão.
- **Duplicidade:** preservar dois IDs, referência cruzada e motivo; não apagar histórico.
- **Correção antes do encerramento:** registrar novo ciclo em “Em andamento”; não caracterizar como reabertura.
- **Reabertura após encerramento:** exigir motivo e autorização funcional documentados.
- **Cancelamento:** registrar origem, motivo e data/hora; não classificar como conclusão.
- **Divergência ou reclamação:** registrar evento, responsável e ação de tratamento.
- **Matéria técnica, jurídica, contábil, clínica ou regulada:** interromper decisão administrativa e encaminhar à instância competente.

## 9. Formulário mínimo de solicitação e controle

| Campo | Regra de preenchimento |
|---|---|
| ID da solicitação | Identificador único, não reutilizado |
| Data/hora de recebimento | Registro do recebimento |
| Área solicitante fictícia | Nome da área do cenário |
| Categoria | Lista administrativa controlada |
| Descrição | Necessidade objetiva, sem dados excessivos |
| Prioridade declarada | Informada pelo solicitante e validada pela função competente |
| Estado atual | Um dos estados definidos na seção 5.2 |
| Responsável funcional atual | Função designada; se ausente, registrar exceção “Aguardando designação” |
| ID principal relacionado | Obrigatório quando houver duplicidade |
| Motivo/justificativa | Obrigatório para cancelamento, reabertura, duplicidade e não atendimento |
| Data/hora do evento | Para cada atualização do histórico |
| Ação/evento | Recebimento, conferência, encaminhamento, correção, comunicação etc. |
| Estado anterior | Estado imediatamente anterior ao evento |
| Estado novo | Estado após o evento, ou “sem alteração” |
| Função responsável pelo registro | Papel funcional que realizou a atualização |
| Observação objetiva | Informação necessária para reconstruir a ação |
| Evidência de comunicação/encaminhamento | Referência ou descrição do registro de comunicação, sem anexar dados desnecessários |
| Resultado/conclusão | Providência realizada ou justificativa de não atendimento |
| Data/hora de encerramento | Quando aplicável |
| Referência ao evento retificado | Quando houver correção de lançamento anterior |

**Regra de integridade:** o formulário-resumo não substitui o histórico de eventos. Atualizações relevantes devem gerar novos eventos; campos atuais podem refletir o estado vigente, mas não podem apagar a sequência histórica.

Não incluir CPF, endereço residencial, dados de saúde, relatos de atendimento, prontuários, senhas ou documentos pessoais.

## 10. Checklist operacional harmonizado

### Entrada e conferência
- [ ] Solicitação recebida pelo canal fictício definido.
- [ ] ID único e data/hora de recebimento registrados.
- [ ] Área solicitante, categoria e descrição preenchidas.
- [ ] Informações limitadas ao necessário.
- [ ] Possível duplicidade verificada.
- [ ] Se incompleta, complemento solicitado e evidência registrada.

### Classificação e designação
- [ ] Escopo administrativo verificado.
- [ ] Categoria definida.
- [ ] Responsável funcional designado e encaminhamento registrado.
- [ ] Se não houver responsável, “Aguardando designação” aplicado.
- [ ] Função escalada, data/hora e próximo ponto de revisão registrados.

### Acompanhamento e histórico
- [ ] Cada evento relevante possui data/hora, ID, ação, estado anterior/novo, função responsável e observação.
- [ ] Comunicação/encaminhamento possui evidência ou referência.
- [ ] Histórico anterior preservado.
- [ ] Correções antes do encerramento registradas como novo ciclo.
- [ ] Duplicidade possui referência cruzada entre os IDs.

### Encerramento, cancelamento e reabertura
- [ ] Conclusão possui providência conferida e comunicação registrada.
- [ ] Não atendimento possui justificativa e comunicação registradas.
- [ ] Cancelamento possui origem, motivo e data/hora.
- [ ] Reabertura possui motivo, data/hora e autorização funcional.
- [ ] Estado final corresponde ao resultado real do cenário.
- [ ] Registro e histórico preservados para revisão.

## 11. Indicadores candidatos e cautelas

| Indicador | Definição proposta | Cuidado |
|---|---|---|
| Solicitações recebidas | Quantidade de IDs criados no período | Contar IDs únicos |
| Registros completos na entrada | Registros com campos mínimos completos / recebidos | Definir campos obrigatórios |
| Solicitações aguardando designação | Registros ativos nesse estado | Não confundir com atraso sem SLA aprovado |
| Tempo de ciclo | Intervalo entre recebimento e encerramento | Não fixar meta sem linha de base |
| Solicitações duplicadas | Quantidade de IDs encerrados como duplicados | Manter vínculo com principal |
| Solicitações corrigidas | Quantidade de ciclos de correção registrados | Não confundir correção com reabertura |
| Solicitações reabertas | Quantidade de eventos de reabertura | Registrar motivo e autorização |
| Encerramentos com comunicação | Encerramentos com evidência / total encerrado | Definir evidência aceitável |

Não há metas nem resultados reais. Não atribuir SLA ou desempenho sem coleta válida e aprovação. Indicadores não devem ser usados para inferir qualidade clínica ou resultados terapêuticos.

## 12. Controle documental e melhoria

Cada documento deve conter código, título, versão, data, responsável funcional, aprovador da organização, resumo de alterações e status (rascunho, em revisão, aprovado ou obsoleto).

Regras propostas:
1. manter uma única versão vigente claramente identificada;
2. preservar histórico de alterações;
3. revisar documentos quando o processo mudar ou uma falha relevante for identificada;
4. retirar versões obsoletas do uso corrente sem destruir histórico necessário;
5. registrar quem aprovou e quando;
6. manter nomes de estados, campos e eventos consistentes em todos os artefatos.

Política de retenção, descarte, acesso e segurança deve ser definida pela organização responsável e validada conforme obrigações aplicáveis.

## 13. Nova rodada de testes de mesa — plano, não resultado

Esta seção define a repetição dos quatro casos que tiveram resultado “Atende parcialmente” na primeira rodada. A execução e o resultado deverão ser documentados em registro próprio, após percorrer esta versão 0.2.

| Caso | Simulação a repetir | Evidência mínima para avaliar |
|---|---|---|
| T-03 — Duplicidade | Dois IDs para a mesma solicitação | Principal definido; referência cruzada nos dois registros; duplicado encerrado sem apagar histórico |
| T-04 — Sem responsável | Solicitação classificada sem executor disponível | Estado “Aguardando designação”; função escalada; data/hora; próximo ponto de revisão; sem SLA inventado |
| T-07 — Correção | Providência em andamento exige correção antes do encerramento | Novo ciclo em “Em andamento”; motivo; histórico anterior preservado |
| T-09 — Reabertura | Solicitação já encerrada recebe pedido válido de revisão | Motivo; data/hora; autorização funcional; evento de reabertura; estado de retorno |

### Critérios de aceite revisados

- cada solicitação possui ID único e histórico cronológico;
- cada evento contém os campos mínimos da seção 6;
- nenhuma solicitação ativa fica sem estado;
- toda solicitação ativa possui responsável ou exceção de designação registrada;
- duplicidade preserva os dois IDs e a referência cruzada;
- correção antes do encerramento é distinta de reabertura após encerramento;
- reabertura exige motivo, data/hora e autorização funcional;
- cancelamento, não atendimento e conclusão são resultados distintos;
- não há encerramento como concluída sem providência conferida;
- formulário, POP, checklist e fluxo usam os mesmos campos, estados e regras;
- comunicação e encaminhamento possuem evidência ou referência;
- nenhum dado real ou sensível é utilizado;
- a documentação pode ser percorrida sem explicação oral adicional.

**Regra de avaliação:** cada caso será classificado como “Atende”, “Atende parcialmente”, “Não atende” ou “Não testado”, com evidência objetiva. Não declarar aprovação integral antes de registrar a nova rodada.

## 14. Autoavaliação da metodologia

| Dimensão | Pergunta |
|---|---|
| Clareza | Início, fim, entradas e saídas estão claros? |
| Consistência | Fluxo, POP, formulário e checklist usam a mesma lógica? |
| Responsabilidades | É possível identificar quem recebe, encaminha, executa e revisa? |
| Rastreabilidade | O histórico permite reconstruir todos os eventos? |
| Exceções | Duplicidade, falta de responsável, correção e reabertura possuem tratamento? |
| Usabilidade | Uma pessoa fictícia consegue seguir os documentos sem ajuda? |
| Controle documental | Versão, aprovação e histórico estão identificados? |
| Mensuração | Indicadores possuem definição e limitações? |
| Segurança e privacidade | O desenho evita dados desnecessários e acessos indevidos? |
| Reversibilidade | O protótipo pode ser revisado sem afetar operação real? |

Registrar evidência para cada avaliação. Não atribuir nota final nem declarar sucesso sem testes documentados.

## 15. Riscos e limitações

- Cenário simplificado, sem diversidade de processos reais.
- Sem entrevistas, observação, auditoria ou validação com instituição.
- Sem linha de base, métricas reais, prazo, custo, orçamento ou dimensionamento de equipe.
- Sem validação jurídica, trabalhista, contábil, fiscal, regulatória ou de segurança especializada.
- A documentação não prova que a Vida por Vidas possua equipe, capacidade ou disponibilidade para prestar o serviço.
- Não reutilizar em instituição real sem diagnóstico, adaptação, autorização e validação.
- Mudanças em organização real exigiriam escopo, contrato, responsável, permissões, proteção de dados, critérios de aceite e aprovações específicas.

## 16. Portões antes de qualquer evolução externa

Esta prova interna não altera a auditoria de prontidão nem libera N3-02 para oferta. Antes de qualquer piloto externo continuam necessários, conforme a matriz de seleção:

- responsável e capacidade demonstrados;
- escopo, público, entregáveis, exclusões e aceite aprovados;
- esforço, custos, recursos, dependências e riscos avaliados;
- validações jurídicas, contratuais, de privacidade e segurança;
- protocolo, suporte, tratamento de falhas e encerramento;
- autorização humana expressa e separada para o piloto.

**Status desta versão:** revisão documental integrada para nova rodada de testes de mesa, ainda não executada. Nenhum contato externo, divulgação, contratação, coleta de dados reais, acesso a sistemas ou execução com clientes está autorizado.

## 17. Referências internas

- `01-ESTRATEGIA/N3-02-PROVA-INTERNA-METODO-V1.md` — versão inicial preservada como histórico.
- `01-ESTRATEGIA/N3-02-REGISTRO-TESTES-MESA-V1.md` — registro da primeira rodada.
- `01-ESTRATEGIA/MATRIZ-SELECAO-CANDIDATAS-PILOTO-V1.md`
- `01-ESTRATEGIA/AUDITORIA-PRONTIDAO-OFERTAS-CAPACIDADE-V1.md`
- `01-ESTRATEGIA/MODELO-OPERACIONAL-QUATRO-NUCLEOS-V1.md`
- `01-ESTRATEGIA/CATALOGO-COMERCIAL-CONSOLIDADO-V2.md`
- `01-ESTRATEGIA/MATRIZ-MESTRE-DE-SERVICOS.md`
- `00-GESTAO/STATUS-DE-CONSOLIDACAO.md`
- `00-GESTAO/HISTORICO-DE-DECISOES.md`

**Regra de controle:** a prova avalia o método e identifica lacunas. Não é estudo de caso real, portfólio comprovado, validação de mercado ou autorização comercial.
