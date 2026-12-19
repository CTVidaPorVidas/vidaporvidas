# Pipeline inicial de atendimento e CRM

**Status:** modelo proposto para validação  
**Objetivo:** organizar contatos sem transformar atendimento em pressão comercial e sem misturar CRM de marketing com prontuário clínico.

## Etapas sugeridas
1. **Novo contato:** chegou por WhatsApp, telefone, site, rede social ou indicação.
2. **Primeira resposta:** atendimento acolhedor iniciado; registrar horário.
3. **Entendimento administrativo:** identificar região/unidade de interesse e informações estritamente necessárias.
4. **Validação com unidade:** confirmar modalidade, critérios administrativos, disponibilidade e condições atuais.
5. **Opção apresentada:** compartilhar informações corretas e explicar próximos passos.
6. **Encaminhado:** contato direcionado à unidade com ciência da pessoa.
7. **Retorno pendente:** aguardar resposta da unidade ou da pessoa, conforme combinado.
8. **Concluído:** encaminhamento finalizado ou contato encerrado.
9. **Não convertido / não encaminhado:** registrar motivo administrativo objetivo, sem julgamento.

## Campos mínimos propostos
- ID interno do contato.
- Data e hora de entrada.
- Canal e campanha/origem, quando conhecidos.
- Responsável pelo atendimento.
- Região e unidade de interesse.
- Etapa atual.
- Data/hora da primeira resposta.
- Próxima ação e prazo.
- Status do encaminhamento.
- Motivo administrativo de encerramento, se aplicável.
- Registro de aviso/consentimento quando necessário.

## SLA proposto
Definir horário de cobertura e meta de primeira resposta após mapear equipe e volume. Não assumir atendimento 24 horas sem capacidade comprovada. Mensagens automáticas devem informar horário e expectativa realista de retorno.

## Regras de segurança
- Não registrar diagnóstico, medicação, histórico de consumo, prontuário ou detalhes clínicos no CRM de marketing.
- Não solicitar documentos pessoais antes de existir necessidade legítima e canal adequado.
- Restringir acesso por função e registrar quem consulta/edita.
- Definir base legal, transparência, retenção e descarte com orientação adequada.
- Encaminhar dúvidas clínicas à equipe habilitada; atendimento não faz triagem clínica.
- Vaga, preço, transporte e condições devem ser confirmados com a unidade no momento do contato.

## Indicadores
Contatos recebidos, tempo de resposta, taxa de resposta, encaminhamentos concluídos, retorno da unidade e motivos administrativos de encerramento. Resultados clínicos não são métricas de marketing.
