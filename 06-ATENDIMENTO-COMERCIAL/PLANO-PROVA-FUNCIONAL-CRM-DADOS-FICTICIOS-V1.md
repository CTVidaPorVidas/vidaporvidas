# Plano de prova funcional comparativa de CRM — v1

**Status:** roteiro de homologação em ambiente de demonstração, ainda não executado.  
**Plataformas-alvo:** Zoho CRM e Bitrix24.  
**Dados:** exclusivamente fictícios e sem correspondência intencional com pessoas ou organizações reais.  
**Bloqueio:** este plano não autoriza contratação, criação de conta paga, integração de canais ou uso de dados reais.

## 1. Objetivo

Verificar, por evidências reproduzíveis, se cada plataforma consegue suportar os três pipelines separados definidos na especificação funcional:
- A — Central independente de conexão e encaminhamento.
- B — Rede profissional institucional (B2B).
- C — Rede profissional externa (B2C).

A avaliação deve considerar o plano comercial exato, não apenas funcionalidades anunciadas no site do fornecedor.

## 2. Pré-condições e limites

Antes de iniciar qualquer teste prático:
1. Obter autorização expressa para criar ambiente de demonstração.
2. Confirmar que o ambiente pode ser usado sem inserir dados reais.
3. Registrar nome do plano, região/data center, duração do teste e condições de encerramento.
4. Não conectar WhatsApp, e-mail institucional, formulários públicos, pixels, analytics, IA ou qualquer fonte de contatos.
5. Não importar planilhas existentes.
6. Não cadastrar pacientes, familiares, profissionais reais, instituições parceiras reais ou funcionários identificáveis.
7. Não testar recursos com dados sensíveis, mesmo que o fornecedor ofereça campos de saúde.
8. Ao final, exportar os dados fictícios, documentar evidências e excluir o ambiente de teste conforme o procedimento do fornecedor.

Se não for possível confirmar região, termos de teste, controles de acesso ou exclusão, suspender o teste e registrar como bloqueio.

## 3. Conjunto de dados fictícios

Usar somente os registros abaixo, claramente marcados como teste:

| ID | Tipo | Nome fictício | Dados adicionais |
|---|---|---|---|
| VV-TST-A-001 | Contato pipeline A | Pessoa Teste Alfa | canal fictício: formulário de demonstração; região: Grande SP; etapa: novo contato |
| VV-TST-A-002 | Instituição simulada | Unidade Demonstração Norte | status: não verificado; sem endereço, telefone ou alegação de operação |
| VV-TST-A-003 | Encaminhamento simulado | Encaminhamento Alfa | vinculado apenas aos IDs fictícios A-001 e A-002; status: rascunho |
| VV-TST-B-001 | Organização B2B | Organização Exemplo Beta | necessidade: proposta institucional fictícia; etapa: prospectada |
| VV-TST-B-002 | Oportunidade B2B | Projeto Demonstração Beta | valor: R$ 0,00 (marcador de teste, não preço comercial); etapa: escopo |
| VV-TST-C-001 | Contato B2C | Pessoa Exemplo Gama | modalidade: serviço demonstrativo genérico; etapa: solicitação recebida |
| VV-TST-C-002 | Oportunidade B2C | Solicitação Demonstração Gama | sem profissional, agenda ou serviço real; etapa: informações gerais |

Não usar e-mails, telefones, documentos, endereços, datas de nascimento ou outros identificadores reais. Se o sistema exigir um e-mail, usar domínio reservado para exemplos (por exemplo, `example.invalid`) e verificar que nenhuma mensagem será enviada.

## 4. Perfis de teste

Criar usuários de teste individuais, sem compartilhar credenciais:
- Administrador de demonstração: configura o ambiente e visualiza os três pipelines.
- Supervisor A: acesso de leitura/edição apenas ao pipeline A.
- Atendente A: acesso operacional mínimo ao pipeline A, sem exportação.
- Supervisor B: acesso de leitura/edição apenas ao pipeline B.
- Supervisor C: acesso de leitura/edição apenas ao pipeline C.
- Auditor de demonstração: leitura dos relatórios autorizados, sem edição nem exportação, se o plano suportar.

Se a quantidade mínima de licenças ou o plano necessário impedir essa matriz, registrar o custo adicional e não simplificar silenciosamente o requisito.

## 5. Casos de teste e critérios de aceitação

| ID | Teste | Procedimento | Aceitação |
|---|---|---|---|
| T01 | Três pipelines | Criar A, B e C com etapas próprias | Os três fluxos coexistem sem misturar etapas ou registros |
| T02 | Campos independentes | Configurar campos mínimos diferentes por pipeline | Campos e obrigatoriedade podem ser definidos sem expor dados desnecessários |
| T03 | Separação por usuário | Entrar como Supervisor A, B e C | Cada supervisor visualiza somente os registros autorizados |
| T04 | Acesso direto | Tentar abrir registro de outro pipeline por URL/ID | A plataforma nega acesso sem autorização; ocultar apenas o menu não basta |
| T05 | Edição cruzada | Tentar editar registro de outro pipeline | Edição bloqueada conforme matriz |
| T06 | Exportação | Tentar exportar como atendente e supervisor | Exportação bloqueada para perfil não autorizado e disponível apenas ao papel aprovado |
| T07 | Auditoria | Alterar etapa, responsável e campo de teste | Histórico registra usuário, data/hora e alteração |
| T08 | Relatórios | Gerar painel por pipeline | Relatórios separados; usuário não acessa dados fora de sua permissão |
| T09 | Automações seguras | Configurar alerta de próxima ação com registro fictício | Alerta interno funciona sem enviar dado a terceiro ou canal externo |
| T10 | Bloqueio de automação sensível | Verificar automações de pontuação, decisão ou envio automático | Não há decisão clínica, elegibilidade, admissão ou compartilhamento automático |
| T11 | Exportação/migração | Exportar objetos fictícios em formato aberto | Registros, identificadores e relações relevantes podem ser recuperados |
| T12 | Reimportação | Reimportar cópia em ambiente limpo | Campos, acentos e relações mantêm integridade ou limitações ficam documentadas |
| T13 | Anexos e histórico | Verificar exportabilidade sem anexar documentos pessoais | Limites para anexos, notas, atividades e histórico são conhecidos |
| T14 | MFA | Habilitar MFA nos perfis disponíveis | MFA habilitável e obrigatória quando o plano permitir |
| T15 | Desativação de usuário | Desativar perfil de teste | Acesso revogado sem apagar indevidamente os registros de auditoria |
| T16 | Retenção e exclusão | Excluir registros fictícios e testar lixeira/recuperação | Fluxo, prazo e limites de exclusão documentados |
| T17 | Encerramento | Simular encerramento do ambiente | Procedimento de exportação, exclusão e confirmação de término conhecido |
| T18 | Mobile | Repetir tarefas essenciais em navegador móvel/aplicativo | Operação essencial utilizável sem ampliar permissões |
| T19 | Custo total | Cotar plano e licenças que passaram nos testes | Preço, moeda, impostos, onboarding, add-ons e ciclo de cobrança documentados |
| T20 | Privacidade/contrato | Revisar DPA, data center, suboperadores e transferências | Documentos obtidos e encaminhados para validação competente; sem presumir conformidade |

## 6. Registro obrigatório de evidências

Para cada teste registrar:
- Plataforma e nome exato do plano.
- Data e responsável pela execução.
- Configuração e perfil usados.
- Resultado: aprovado / reprovado / não testado / bloqueado.
- Evidência não sensível (captura de tela sem dados pessoais, exportação fictícia ou referência documental).
- Limitação encontrada e impacto.
- Custo adicional necessário para passar.
- Ação corretiva ou pergunta ao fornecedor.

Não incluir tokens, senhas, links privados de convite ou informações de conta no repositório.

## 7. Pontuação e critérios eliminatórios

Pontuar cada dimensão de 0 a 5:
- Segregação dos três pipelines e permissões: peso 30%.
- Exportação, integridade e portabilidade: peso 20%.
- Segurança, MFA e auditoria: peso 15%.
- Privacidade, DPA e transparência sobre localização/suboperadores: peso 15%.
- Usabilidade e operação mobile: peso 10%.
- Custo total e previsibilidade: peso 10%.

Fórmula: soma de (nota da dimensão ÷ 5 × peso). Registrar também a justificativa de cada nota.

**Critérios eliminatórios (não compensáveis por pontuação):**
- Usuário de um pipeline consegue acessar dados de outro sem autorização.
- Exportação não pode ser controlada conforme função.
- Não há caminho viável de exportação e saída.
- Fornecedor não esclarece entidade contratada, DPA, região ou suboperadores em nível suficiente para avaliação.
- Plano necessário torna o custo incompatível com o limite orçamentário que os responsáveis vierem a aprovar.
- A plataforma exige inserir dados clínicos no CRM comercial ou não permite impedir integrações/compartilhamentos indevidos.

Não definir limite orçamentário fictício. O valor deve ser aprovado pelos responsáveis antes da decisão.

## 8. Modelo de ficha de resultado

| Campo | Preenchimento |
|---|---|
| Plataforma/plano | Pendente |
| Data/responsável | Pendente |
| T01–T20 | Não testados |
| Nota por dimensão | Não avaliada |
| Critério eliminatório | Não avaliado |
| Custo total estimado | Pendente de cotação |
| DPA/região/suboperadores | Pendente |
| Exportação/saída | Pendente |
| Conclusão | Não homologada |

Duplicar a ficha para cada plataforma e anexar evidências fictícias controladas fora do repositório público, quando necessário.

## 9. Próximos passos

1. Responsáveis aprovam a execução de teste em ambiente de demonstração e definem limite de custo para eventual licença temporária.
2. Solicitar aos fornecedores confirmação escrita de plano, região, DPA, suboperadores, exportação e exclusão.
3. Executar T01–T20 em Zoho CRM e Bitrix24, sem integrações externas.
4. Registrar evidências e pontuação.
5. Comparar resultados e recomendar continuidade, renegociação ou descarte.
6. Submeter decisão final de fornecedor à aprovação humana e validação jurídica/privacidade.

**Status final desta versão:** roteiro preparado; testes ainda não executados; nenhum fornecedor homologado ou selecionado.
