# Registro de respostas e evidências da avaliação de CRM — v1

**Status:** modelo vazio para uso futuro. Nenhuma resposta de fornecedor recebida ou validada.  
**Escopo:** avaliação documental de Zoho CRM e Bitrix24, vinculada ao questionário e ao plano de prova funcional.  
**Restrição:** não autoriza envio de questionário, contato externo, abertura de conta, teste, contratação, integração ou inserção de dados reais.

## 1. Controle da avaliação

| Campo | Registro |
|---|---|
| Responsável pela avaliação | Pendente |
| Responsável pela aprovação | Pendente |
| Data de abertura | Pendente |
| Fornecedores avaliados | Zoho CRM e Bitrix24 (alvos preliminares; não contatados) |
| Questionário utilizado | QUESTIONARIO-ESCLARECIMENTOS-FORNECEDORES-CRM-V1.md |
| Plano de teste relacionado | PLANO-PROVA-FUNCIONAL-CRM-DADOS-FICTICIOS-V1.md |
| Limite orçamentário aprovado | Não informado |
| Decisão de fornecedor | Nenhuma |

## 2. Regras de evidência

Cada resposta deverá ser classificada como:
- **Confirmada documentalmente:** apoiada por documento oficial aplicável ao plano e à entidade contratante.
- **Confirmada em demonstração:** observada em ambiente de teste, com data, plano, perfil e evidência não sensível.
- **Declaração comercial:** resposta escrita do fornecedor ainda não corroborada por contrato ou teste.
- **Parcial:** responde apenas parte da pergunta.
- **Não respondida:** ausência de resposta.
- **Contraditória:** diverge de outra resposta ou documento.
- **Não aplicável:** justificativa registrada e validada.

Não classificar resposta como confirmada apenas com base em página promocional genérica. Registrar URL, título, data de consulta e versão do documento. Guardar cópias apenas em local autorizado, com acesso restrito, e não inserir segredos, credenciais ou dados pessoais desnecessários no repositório.

## 3. Registro de documentos

| ID | Fornecedor | Documento/evidência | Plano/versão aplicável | Data do documento | Data de recebimento/consulta | URL ou localização autorizada | Responsável | Classificação | Observações |
|---|---|---|---|---|---|---|---|---|---|
| DOC-001 | Zoho CRM | Pendente | Pendente | Pendente | Pendente | Pendente | Pendente | Não recebido | — |
| DOC-002 | Bitrix24 | Pendente | Pendente | Pendente | Pendente | Pendente | Pendente | Não recebido | — |

## 4. Matriz de respostas

Duplicar o bloco para cada fornecedor e preencher uma linha por pergunta do questionário (Q01–Q31).

| Pergunta | Resposta literal/resumo fiel | Evidência/ID | Plano/região | Classificação | Lacuna/risco | Pergunta complementar | Responsável |
|---|---|---|---|---|---|---|---|
| Q01–Q31 | Não recebida | — | — | Não respondida | Pendente | — | Pendente |

**Regra:** preservar a resposta do fornecedor sem reinterpretar como compromisso contratual. Se houver conflito entre marketing, suporte, proposta e contrato, registrar a divergência e solicitar esclarecimento.

## 5. Registro de prova funcional

Usar uma linha para cada teste T01–T20 do plano de prova funcional. Não marcar como aprovado sem execução observável.

| Teste | Plataforma/plano | Data | Perfil | Resultado | Evidência não sensível | Limitação/custo adicional | Responsável |
|---|---|---|---|---|---|---|---|
| T01–T20 | Não executado | — | — | Não testado | — | — | Pendente |

Resultados permitidos: **aprovado, reprovado, bloqueado, não testado**. Uma declaração do fornecedor não substitui o teste quando o plano exigir verificação prática.

## 6. Registro de riscos e pendências

| ID | Tema | Descrição objetiva | Evidência relacionada | Impacto | Mitigação/pergunta | Responsável | Status |
|---|---|---|---|---|---|---|---|
| R-001 | Permissões | Capacidade de impedir acesso entre pipelines ainda não verificada | — | Alto | Confirmar por documentação e teste de acesso direto | Pendente | Aberto |
| R-002 | Portabilidade | Exportação completa e preservação de relações ainda não verificadas | — | Alto | Solicitar especificação e testar exportação/reimportação | Pendente | Aberto |
| R-003 | Privacidade | DPA, região e suboperadores ainda não avaliados | — | Alto | Obter documentação aplicável e submeter à revisão competente | Pendente | Aberto |
| R-004 | Custos | Custo total do plano e licenças ainda não cotado | — | Médio | Solicitar proposta detalhada e comparar custo total | Pendente | Aberto |
| R-005 | Integrações | Capacidade de bloquear integrações e automações externas ainda não verificada | — | Alto | Confirmar controles administrativos e testar | Pendente | Aberto |

## 7. Critérios de bloqueio

Suspender a avaliação e não recomendar fornecedor enquanto existir:
- Falha ou incerteza material de segregação de acesso entre pipelines.
- Exportação sem controle compatível com a matriz de permissões.
- Ausência de caminho viável de exportação e encerramento.
- Falta de documentação suficiente sobre entidade contratante, DPA, localização ou suboperadores.
- Integração, automação ou compartilhamento que não possa ser desativado ou controlado.
- Custo total sem clareza ou incompatível com orçamento formalmente aprovado.
- Dependência de dados clínicos ou pessoais reais para demonstrar funcionalidades comerciais.

Questões jurídicas, regulatórias e de proteção de dados devem ser encaminhadas a profissionais competentes; a matriz não substitui parecer.

## 8. Quadro de decisão comparativa

| Dimensão | Peso | Zoho CRM | Bitrix24 | Evidência mínima |
|---|---:|---:|---:|---|
| Segregação dos pipelines e permissões | 30% | Não avaliado | Não avaliado | Testes T01–T05 |
| Exportação, integridade e portabilidade | 20% | Não avaliado | Não avaliado | T06, T11–T13, T17 |
| Segurança, MFA e auditoria | 15% | Não avaliado | Não avaliado | T07, T14–T15 e documentos |
| Privacidade, DPA e transparência | 15% | Não avaliado | Não avaliado | Q11–Q19 e documentos oficiais |
| Usabilidade e mobile | 10% | Não avaliado | Não avaliado | T18 |
| Custo total e previsibilidade | 10% | Não avaliado | Não avaliado | Q26–Q31 e proposta formal |

A nota ponderada só deverá ser preenchida após evidências suficientes. Critérios eliminatórios não podem ser compensados por pontuação alta.

## 9. Histórico e decisão humana

| Data | Evento | Evidência/PR | Responsável | Resultado |
|---|---|---|---|---|
| 2026-12-21 | Plano de prova funcional aprovado e integrado | PR #10 | Registro do projeto | Plano documental disponível |
| 2026-12-21 | Questionário a fornecedores aprovado e integrado | PR #11 | Registro do projeto | Modelo documental disponível |

### Situação atual

- Questionário enviado: **não**.
- Respostas recebidas: **nenhuma**.
- Demonstração executada: **não**.
- Prova funcional executada: **não**.
- Orçamento aprovado: **não informado**.
- Fornecedor escolhido: **nenhum**.
- Contratação autorizada: **não**.

### Próxima autorização necessária

Antes de qualquer contato, os responsáveis deverão aprovar expressamente:
1. Quais fornecedores poderão ser contatados.
2. Quem fará o contato e por qual canal institucional.
3. Quais dados institucionais podem ser compartilhados.
4. Quem receberá e avaliará as respostas.
5. Se e quando poderá ser criado ambiente gratuito de demonstração, sem conversão ou cobrança automática.

A autorização para contato não equivale à autorização para conta paga, integração, importação de contatos ou contratação.
