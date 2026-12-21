# N3-02 — Prova interna de método: processos, documentação e rotina de gestão

**Versão:** 0.1  
**Data:** 2026-12-21  
**Status:** protótipo documental fictício em desenvolvimento; não é oferta comercial, piloto externo ou comprovação de capacidade institucional.  
**Candidata:** N3-02 — Processos, documentação e rotina de gestão.  
**Base decisória:** PR #26 merged; priorização da N3-02 aprovada pelo responsável nesta etapa.

## 1. Objetivo

Demonstrar, em ambiente exclusivamente documental e com cenário inteiramente fictício, um método reproduzível para compreender, mapear, padronizar e acompanhar um processo administrativo.

A prova deverá permitir avaliar:
- clareza do diagnóstico e dos limites do processo;
- coerência entre fluxo, papéis, procedimento e formulários;
- rastreabilidade de solicitações e decisões;
- facilidade de uso dos documentos;
- possibilidade de revisão, controle de versão e melhoria;
- qualidade dos critérios de aceite e indicadores propostos.

O protótipo não demonstra experiência comprovada em cliente, resultados institucionais, capacidade operacional instalada, disponibilidade de equipe ou autorização para prestar consultoria.

## 2. Cenário fictício e premissas

**Organização fictícia:** Instituto Horizonte Administrativo (nome inventado exclusivamente para este exercício).  
**Contexto:** organização de pequeno porte que recebe solicitações administrativas internas de diferentes áreas e precisa evitar pedidos dispersos, perda de informações, ausência de responsável e falta de retorno.

**Processo escolhido:** recebimento, registro, classificação administrativa, encaminhamento, acompanhamento e encerramento de solicitações internas.

**Exemplos fictícios de solicitação:** manutenção de equipamento administrativo, reposição de material de escritório, atualização de cadastro institucional não sensível e pedido de apoio logístico.

Todas as situações, pessoas, áreas, registros, prazos e exemplos deste documento são hipotéticos. Não representam a rotina, estrutura ou desempenho de qualquer instituição real.

### Fora do escopo

- pacientes, acolhidos, familiares, prontuários, dados de saúde ou informações clínicas;
- admissão, tratamento, prescrição, evolução terapêutica ou decisão profissional;
- movimentação bancária, aprovação de pagamentos, escrituração, contabilidade ou parecer jurídico;
- documentos reais, credenciais, sistemas, contas ou repositórios de terceiros;
- implantação em organização real, contratação, divulgação ou compromisso comercial.

## 3. Escopo e fronteiras do processo

**Evento de início:** uma pessoa de uma área fictícia identifica uma necessidade administrativa e envia uma solicitação pelo canal interno definido no cenário.

**Evento de encerramento:** a solicitação é concluída e comunicada ao solicitante, ou encerrada com justificativa registrada e possibilidade de reabertura conforme regra fictícia.

**Entradas mínimas:**
- identificador da solicitação;
- data de recebimento;
- área solicitante fictícia;
- categoria administrativa;
- descrição objetiva da necessidade;
- prioridade administrativa declarada, sujeita à validação do responsável funcional;
- responsável pelo encaminhamento;
- situação e histórico de atualizações.

**Saídas:**
- solicitação registrada;
- classificação e responsável definidos;
- encaminhamento documentado;
- atualização de andamento;
- conclusão comunicada ou encerramento justificado;
- registro preservado para consulta e melhoria.

**Princípio:** registrar somente informações necessárias à finalidade administrativa. O cenário não deve incluir dados pessoais reais ou informações sensíveis.

## 4. Diagnóstico do processo atual — AS-IS (hipótese fictícia)

A hipótese de partida é que os pedidos chegam por canais dispersos, sem identificador único nem padrão mínimo de informação.

| Etapa hipotética atual | Problema simulado | Efeito possível |
|---|---|---|
| Pedido informal | Informações incompletas | Necessidade de retrabalho |
| Encaminhamento verbal | Não há responsável claramente registrado | Pedido pode ficar sem acompanhamento |
| Atualização por mensagens | Histórico fragmentado | Dificuldade para reconstruir o andamento |
| Conclusão sem confirmação | Solicitante não recebe retorno padronizado | Reabertura ou insatisfação |
| Arquivamento informal | Não há padrão de encerramento | Baixa rastreabilidade |

Esses problemas são premissas didáticas do cenário, não achados de auditoria de uma instituição real.

## 5. Fluxo futuro proposto — TO-BE

1. **Receber:** acolher a solicitação pelo canal fictício definido.
2. **Registrar:** atribuir identificador único e data de entrada.
3. **Conferir:** verificar se os campos mínimos foram preenchidos; devolver para complementação quando necessário.
4. **Classificar:** enquadrar a solicitação em categoria administrativa previamente definida.
5. **Designar:** encaminhar ao responsável funcional compatível com o tipo de solicitação.
6. **Analisar administrativamente:** verificar se a solicitação está dentro do escopo e se há informação suficiente para prosseguir.
7. **Acompanhar:** registrar mudança de situação, responsável e observação objetiva.
8. **Concluir:** registrar a providência realizada ou a razão de não atendimento.
9. **Comunicar:** informar o solicitante sobre o encerramento.
10. **Arquivar e revisar:** manter o registro conforme regra de retenção que venha a ser definida pela organização responsável.

### Estados sugeridos

Recebida → Em conferência → Classificada → Encaminhada → Em andamento → Concluída.

Estados alternativos: Aguardando informação; Não atendida com justificativa; Cancelada pelo solicitante; Reaberta.

Os estados são uma proposta para o protótipo. Não representam SLA, prazo de atendimento ou regra aprovada para uma organização real.

## 6. Papéis funcionais

Os papéis são funções hipotéticas, não pessoas ou cargos existentes.

| Papel | Responsabilidade no cenário | Limite |
|---|---|---|
| Solicitante | Descrever a necessidade e complementar informações | Não define sozinho prioridade ou executor |
| Registro administrativo | Registrar, conferir campos e manter histórico | Não aprova despesa nem decide assunto técnico |
| Responsável de área | Avaliar enquadramento e indicar encaminhamento | Atua apenas dentro de sua alçada |
| Executor designado | Realizar a providência autorizada e atualizar andamento | Não amplia escopo sem validação |
| Revisor/gestor funcional | Verificar conclusão e tratar exceções | Não substitui decisão técnica especializada |
| Responsável pelo processo | Revisar indicadores, documentos e oportunidades de melhoria | Não assume automaticamente funções legais, financeiras ou técnicas |

Em uma operação real, a matriz de responsabilidades, alçadas, substituições e segregação de funções precisaria ser validada pela organização contratante.

## 7. Procedimento operacional padrão — POP (minuta)

**POP-N3-02-001 — Gestão de solicitações administrativas internas**

**Finalidade:** estabelecer uma sequência uniforme para receber, registrar, encaminhar, acompanhar e encerrar solicitações administrativas.

**Responsável pelo processo:** função responsável pelo processo, a definir pela organização.  
**Frequência:** contínua, conforme demanda.  
**Registros:** formulário de solicitação e controle de acompanhamento.

### Procedimento

1. Receber a solicitação no canal institucional definido.
2. Verificar se a descrição permite compreender a necessidade administrativa.
3. Registrar os dados mínimos e gerar identificador.
4. Se faltarem informações, solicitar complemento e manter o estado “Aguardando informação”.
5. Classificar a solicitação conforme categorias aprovadas.
6. Encaminhar ao responsável funcional e registrar data e responsável.
7. Acompanhar o andamento sem alterar a solicitação original; registrar atualizações.
8. Quando houver dependência, registrar o motivo e a próxima ação esperada.
9. Ao receber confirmação de conclusão, conferir se a providência corresponde ao pedido.
10. Registrar o encerramento e comunicar o solicitante.
11. Em caso de divergência, devolver para correção ou submeter ao responsável funcional.
12. Arquivar o registro conforme política aprovada pela organização.

### Tratamento de exceções

- **Informação insuficiente:** devolver para complemento, sem inventar dados.
- **Pedido fora do escopo:** registrar e encaminhar ao canal competente, quando conhecido.
- **Ausência de responsável:** escalar ao responsável pelo processo.
- **Solicitação duplicada:** vincular ao registro principal, preservando histórico.
- **Divergência ou reclamação:** registrar, atribuir responsável e acompanhar a resolução.
- **Pedido que envolva matéria técnica, jurídica, contábil, clínica ou regulada:** interromper a decisão administrativa e encaminhar ao profissional ou instância competente.

## 8. Formulário mínimo de solicitação

| Campo | Regra |
|---|---|
| ID | Gerado sequencialmente no cenário |
| Data de entrada | Data de recebimento |
| Área solicitante | Nome fictício da área |
| Categoria | Lista administrativa controlada |
| Descrição | Necessidade objetiva, sem dados excessivos |
| Prioridade declarada | Informada pelo solicitante; validada pela função competente |
| Responsável atual | Função designada |
| Situação | Um dos estados definidos |
| Última atualização | Data e resumo objetivo |
| Conclusão | Providência ou justificativa de encerramento |

Não incluir CPF, endereço residencial, dados de saúde, relatos de atendimento, prontuários, senhas ou documentos pessoais.

## 9. Checklist operacional

### Entrada e registro
- [ ] Solicitação recebida pelo canal definido.
- [ ] Identificador único atribuído.
- [ ] Data e área solicitante registradas.
- [ ] Categoria e descrição compreensíveis.
- [ ] Dados limitados ao necessário.

### Encaminhamento e acompanhamento
- [ ] Responsável funcional definido.
- [ ] Encaminhamento registrado.
- [ ] Pendências e dependências documentadas.
- [ ] Atualizações registradas sem apagar histórico.
- [ ] Exceções encaminhadas à instância competente.

### Encerramento
- [ ] Providência conferida ou justificativa registrada.
- [ ] Solicitante informado.
- [ ] Situação final atualizada.
- [ ] Registro arquivado conforme regra definida.
- [ ] Possibilidade de revisão/reabertura tratada.

## 10. Indicadores candidatos

Os indicadores abaixo servem para demonstrar como medir o processo. Não há metas ou resultados reais.

| Indicador | Definição proposta | Cuidados |
|---|---|---|
| Solicitações recebidas | Quantidade de registros criados no período | Contar por ID único |
| Registros completos na entrada | Registros com todos os campos mínimos / registros recebidos | Definir previamente os campos obrigatórios |
| Solicitações sem responsável | Registros ativos sem responsável designado | Revisar exceções e transições |
| Tempo de ciclo | Intervalo entre recebimento e encerramento | Não fixar meta sem linha de base |
| Solicitações reabertas | Quantidade de registros reabertos no período | Registrar motivo |
| Encerramentos com comunicação | Encerramentos com evidência de comunicação / total encerrado | Definir evidência aceitável |
| Pendências por categoria | Quantidade de registros aguardando ação por categoria | Evitar usar como avaliação individual sem contexto |

Não atribuir metas, SLA ou desempenho sem coleta válida e aprovação. Indicadores não devem ser usados para inferir qualidade clínica ou resultados terapêuticos.

## 11. Controle documental e melhoria

Cada documento do processo deverá conter:
- código e título;
- versão;
- data de emissão/revisão;
- responsável funcional;
- aprovador da organização;
- descrição resumida da alteração;
- status: rascunho, em revisão, aprovado ou obsoleto.

Regras propostas:
1. manter uma única versão vigente claramente identificada;
2. preservar histórico de alterações;
3. revisar o documento quando o processo mudar ou uma falha relevante for identificada;
4. retirar versões obsoletas do uso corrente, sem destruir o histórico necessário;
5. registrar quem aprovou e quando.

A política de retenção, descarte e acesso deve ser definida pela organização responsável e validada conforme as obrigações aplicáveis.

## 12. Plano de implantação — somente exercício fictício

| Etapa | Atividade demonstrativa | Evidência esperada |
|---|---|---|
| 1. Preparar | Confirmar escopo, papéis e premissas | Briefing fictício aprovado no exercício |
| 2. Mapear | Desenhar AS-IS e TO-BE | Fluxos revisáveis |
| 3. Documentar | Produzir POP, formulário e checklist | Pacote documental coerente |
| 4. Simular | Percorrer solicitações inteiramente fictícias | Registros de teste e exceções |
| 5. Revisar | Aplicar critérios de qualidade | Lista de achados e correções |
| 6. Encerrar | Consolidar versão e limitações | Relatório da prova interna |

Nenhuma etapa envolve cliente, fornecedor, instituição real, acesso a sistema ou dado real.

## 13. Testes de mesa e critérios de aceite

Executar simulações com registros fictícios para verificar, no mínimo:

1. solicitação completa recebida e encaminhada;
2. solicitação com campos obrigatórios ausentes;
3. solicitação duplicada;
4. solicitação sem responsável disponível;
5. solicitação aguardando informação;
6. solicitação fora do escopo;
7. solicitação concluída com necessidade de correção;
8. solicitação cancelada;
9. solicitação reaberta;
10. solicitação encerrada com comunicação registrada.

**Critérios de aceite do protótipo:**
- todas as simulações possuem identificador e histórico;
- nenhuma solicitação fica sem estado definido;
- toda solicitação ativa possui responsável funcional ou exceção escalada;
- o fluxo não permite encerramento sem resultado ou justificativa;
- formulários, POP e fluxo usam os mesmos nomes de campos e estados;
- exceções estão descritas e possuem tratamento;
- documentos apresentam versão e status;
- nenhuma informação real ou sensível é usada;
- um revisor consegue compreender o processo sem explicação oral adicional.

## 14. Autoavaliação da metodologia

Após os testes de mesa, avaliar cada dimensão como **Atende**, **Atende parcialmente**, **Não atende** ou **Não testado**:

| Dimensão | Pergunta de avaliação |
|---|---|
| Clareza | O início, o fim, as entradas e saídas estão claros? |
| Consistência | Fluxo, POP, formulário e checklist usam a mesma lógica? |
| Responsabilidades | É possível identificar quem recebe, encaminha, executa e revisa? |
| Rastreabilidade | O histórico permite reconstruir o caminho da solicitação? |
| Exceções | Os casos fora do fluxo normal possuem tratamento? |
| Usabilidade | Uma pessoa fictícia consegue seguir os documentos sem ajuda? |
| Controle documental | Versão, aprovação e histórico estão identificados? |
| Mensuração | Os indicadores têm fórmula e limitações explícitas? |
| Segurança e privacidade | O desenho evita dados desnecessários e acessos indevidos? |
| Reversibilidade | É possível corrigir o protótipo sem afetar operação real? |

Registrar evidência para cada avaliação. Não atribuir nota final ou declarar sucesso antes de executar e documentar os testes de mesa.

## 15. Riscos e limitações

- O cenário é simplificado e não contempla a diversidade de processos de uma organização real.
- Não houve entrevista, observação, auditoria ou validação com instituição.
- Não há linha de base, métricas reais, prazo, custo, orçamento ou dimensionamento de equipe.
- Não há validação jurídica, trabalhista, contábil, fiscal, regulatória ou de segurança especializada.
- A documentação não prova que a Vida por Vidas possua equipe, capacidade ou disponibilidade para prestar o serviço.
- Um processo administrativo fictício não deve ser reutilizado em instituição real sem diagnóstico, adaptação, autorização e validação.
- A execução de mudanças em organização real exigiria escopo, contrato, responsável, permissões, proteção de dados, critérios de aceite e aprovação específicos.

## 16. Portões antes de qualquer evolução

Esta prova interna não altera a auditoria de prontidão nem libera N3-02 para oferta. Antes de qualquer piloto externo, continuam necessários, conforme a matriz de seleção:
- responsável e capacidade demonstrados;
- escopo, público, entregáveis, exclusões e aceite aprovados;
- esforço, custos, recursos, dependências e riscos avaliados;
- validações jurídicas, contratuais, de privacidade e segurança;
- protocolo, suporte, tratamento de falhas e encerramento;
- autorização humana expressa e separada para o piloto.

**Status final desta versão:** desenho de método fictício para revisão interna. Nenhum contato externo, divulgação, contratação, coleta de dados reais, acesso a sistemas ou execução com clientes está autorizado.

## 17. Referências internas

- `01-ESTRATEGIA/MATRIZ-SELECAO-CANDIDATAS-PILOTO-V1.md`
- `01-ESTRATEGIA/AUDITORIA-PRONTIDAO-OFERTAS-CAPACIDADE-V1.md`
- `01-ESTRATEGIA/MODELO-OPERACIONAL-QUATRO-NUCLEOS-V1.md`
- `01-ESTRATEGIA/CATALOGO-COMERCIAL-CONSOLIDADO-V2.md`
- `01-ESTRATEGIA/MATRIZ-MESTRE-DE-SERVICOS.md`
- `00-GESTAO/STATUS-DE-CONSOLIDACAO.md`
- `00-GESTAO/HISTORICO-DE-DECISOES.md`

**Regra de controle:** a prova interna serve para avaliar o método e identificar lacunas. Não é estudo de caso real, portfólio comprovado, validação de mercado ou autorização comercial.
