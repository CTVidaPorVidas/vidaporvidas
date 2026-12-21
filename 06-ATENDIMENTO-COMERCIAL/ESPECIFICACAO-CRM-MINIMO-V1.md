# Especificação funcional do CRM mínimo — Vida por Vidas v1

**Status:** especificação para validação; não representa escolha de fornecedor nem autorização de implantação.

## 1. Arquitetura lógica: três pipelines separados

| Pipeline | Finalidade | Responsável |
|---|---|---|
| A — Central de encaminhamento | Receber contato, informar, consultar unidade e registrar encaminhamento | Central Vida por Vidas |
| B — Rede profissional B2B | Prospectar instituições, elaborar propostas e acompanhar contratos | Operação comercial da rede |
| C — Rede profissional B2C | Informar serviços, organizar contratação e agenda | Operação comercial/prestador responsável |

Os pipelines não devem compartilhar automaticamente contatos, notas, anexos ou históricos. Qualquer compartilhamento entre finalidades precisa de avaliação própria, transparência e fundamento jurídico aplicável.

## 2. Objetos e campos mínimos

### A. Contato da central
- contact_id: identificador interno aleatório.
- created_at: data/hora de entrada.
- source_channel: canal de origem.
- campaign_source: campanha/origem, se conhecida.
- contact_name: nome, somente se necessário ao retorno.
- contact_method: meio de contato necessário.
- contact_preference: preferência de horário/canal, se necessária.
- region_interest: região de interesse.
- pipeline_stage: etapa atual.
- owner_user_id: atendente responsável.
- next_action_at: próxima ação administrativa.
- privacy_notice_version: versão do aviso apresentado.
- privacy_event_status: registro de transparência/manifestação pertinente, sem presumir que consentimento seja sempre a base legal.
- closure_reason: motivo administrativo de encerramento.

### B. Instituição/unidade
- organization_id, organization_name, service_area.
- administrative_contact: canal institucional autorizado.
- verification_status: não verificado / em verificação / confirmado / suspenso.
- last_verified_at e verified_by.
- operational_notes: somente informações administrativas não pessoais.
- data_sharing_status: não avaliado / pendente / formalizado / suspenso.

Não presumir vínculo, licença, capacidade, preço, vaga ou disponibilidade a partir do cadastro.

### C. Encaminhamento
- referral_id e referências internas de contato/instituição.
- referral_created_at e information_confirmed_at.
- information_confirmed_by: responsável na instituição.
- shared_data_categories: categorias efetivamente compartilhadas.
- sharing_purpose: finalidade informada.
- sharing_basis_review: referência à validação da base legal e procedimento.
- secure_channel: canal autorizado.
- referral_status: rascunho / aguardando validação / autorizado para envio / enviado / recebido / retorno pendente / encerrado.
- administrative_outcome: conectado / sem retorno / pessoa desistiu / indisponibilidade confirmada / outro motivo objetivo.

### D. Usuários e permissões
- Conta individual, sem login compartilhado.
- Perfis: administrador, supervisor, atendente e leitura/indicadores.
- Acesso limitado por pipeline e necessidade de função.
- Exportação restrita a perfis autorizados e registrada quando possível.
- Desativação imediata no desligamento ou mudança de função.
- MFA habilitada sempre que disponível.

## 3. Etapas do pipeline A — central
1. Novo contato.
2. Apresentação da central realizada.
3. Necessidade administrativa identificada.
4. Consulta à instituição pendente.
5. Informação institucional confirmada.
6. Transparência e compartilhamento avaliados.
7. Encaminhamento enviado.
8. Recebimento/retorno pendente.
9. Encerrado — conectado.
10. Encerrado — não encaminhado.

A etapa “compartilhamento avaliado” não substitui validação jurídica nem permite envio se os controles exigidos estiverem pendentes.

## 4. Etapas dos pipelines B2B e B2C

**B2B:** organização prospectada → contato institucional → necessidade/escopo → serviço e prestador validados → proposta em elaboração → proposta enviada → negociação → contrato em validação → contrato formalizado → execução administrativa → renovação/encerramento.

**B2C:** solicitação recebida → informações gerais → serviço e prestador confirmados → condições/disponibilidade confirmadas → contratação pendente → contratação confirmada → agendamento → atendimento administrativo concluído → cancelado/encerrado.

Não armazenar conteúdo de sessões, avaliações clínicas, diagnóstico ou prontuário nos pipelines B2B/B2C.

## 5. Campos proibidos no CRM comercial
Não criar campos para diagnóstico, CID, hipótese clínica, substâncias utilizadas, frequência ou histórico de consumo, medicações, doses, sintomas, histórico médico, relatos de trauma/violência/intimidade, conteúdo de sessões, prontuário, avaliação clínica ou imagens de documentos de saúde.

Se a pessoa espontaneamente enviar informações sensíveis, não copiá-las para campos comerciais nem replicá-las em notas. Aplicar procedimento de minimização definido na política de privacidade.

## 6. Automações permitidas e bloqueios

**Permitidas após configuração e teste:** gerar identificador; registrar data/hora e mudanças de etapa; alertar próxima ação; lembrar confirmação institucional vencida; gerar relatórios agregados; notificar registros sem responsável ou próxima ação.

**Bloqueadas:** diagnosticar, pontuar risco clínico, recomendar instituição/tratamento por inferência clínica, decidir elegibilidade/admissão/alta, enviar dados automaticamente sem validação aplicável, disparar mensagens promocionais sem avaliação, enviar dados pessoais/sensíveis a pixels/analytics/IA ou criar públicos com base em saúde.

## 7. Requisitos para escolher plataforma
Avaliar com evidência: custo total e limites do plano; localização e condições de armazenamento; perfis de acesso; MFA e logs; contrato e suboperadores; retenção, exclusão e backup; exportação aberta e migração; integrações e bloqueio de pixels; usabilidade mobile; suporte e continuidade.

**Critério eliminatório:** se não for possível separar pipelines, controlar acessos, exportar dados ou impedir uso indevido para publicidade/IA, a solução não atende ao desenho mínimo.

## 8. Testes de aceitação com dados fictícios
- [ ] Criar contato fictício sem campo clínico.
- [ ] Registrar origem, responsável, etapa e próxima ação.
- [ ] Cadastrar instituição como não verificada.
- [ ] Bloquear divulgação de vaga/condição até confirmação atual.
- [ ] Impedir envio com validação de compartilhamento pendente.
- [ ] Confirmar isolamento entre pipelines.
- [ ] Testar permissões por perfil.
- [ ] Testar exportação e exclusão conforme política aprovada.
- [ ] Confirmar ausência de dados pessoais em analytics/integrações.
- [ ] Testar desativação de usuário e registro de alterações.

## 9. Dependências antes de produção
Definição dos agentes e responsabilidades; base legal e transparência por finalidade; aviso de privacidade e canal dos titulares; retenção e descarte; contratos com instituições e fornecedores; plano de incidentes; testes técnicos e treinamento.

**Conclusão:** especificação suficiente para comparar ferramentas e construir protótipo com dados fictícios. Não autoriza importar contatos reais nem iniciar operação.


## 0. Fronteira entre CRM comercial e sistema próprio das clínicas

O responsável definiu que haverá um **sistema próprio para todas as operações das clínicas, incluindo CRM**. Esta especificação de CRM de mercado trata exclusivamente das jornadas comerciais da Vida por Vidas (central independente e rede profissional B2B/B2C); não especifica nem substitui o sistema operacional das clínicas.

O sistema próprio das clínicas deverá ser tratado como produto/linha de desenvolvimento independente, com levantamento próprio de requisitos, módulos, usuários, permissões, dados, integrações, segurança, auditoria, implantação e suporte. Não presumir que a lista de módulos ou requisitos deste CRM comercial cubra as necessidades clínicas.

**Regra de não duplicidade:** não contratar CRM externo para gerir pacientes, internações, prontuários, prescrições, farmácia, equipe, rotinas ou demais operações internas das clínicas. Essas capacidades pertencem ao sistema próprio planejado. Integrações entre o sistema próprio e ferramentas comerciais não são presumidas e exigem avaliação e autorização específicas.
