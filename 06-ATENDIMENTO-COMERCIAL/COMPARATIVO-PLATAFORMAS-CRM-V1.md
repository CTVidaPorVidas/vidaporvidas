# Comparativo preliminar de plataformas CRM — v1

**Data da pesquisa:** 21/12/2026  
**Status:** pesquisa exploratória; não representa contratação, homologação jurídica, teste prático ou escolha de fornecedor.

## 1. Objetivo e requisitos de referência

Comparar opções para suportar a especificação funcional do CRM mínimo da Vida por Vidas, mantendo três operações separadas:

1. Central independente de conexão e encaminhamento.
2. Rede profissional — relacionamento institucional B2B.
3. Rede profissional — relacionamento B2C.

Critérios obrigatórios para a próxima fase:
- Três pipelines separados, com etapas e campos próprios.
- Permissões por função e visibilidade suficiente para impedir acesso indevido entre operações.
- Campos obrigatórios, histórico de alterações e trilha de auditoria.
- Exportação de dados e possibilidade de saída/migração sem dependência excessiva do fornecedor.
- Controles de autenticação, acesso, cópia de segurança e resposta a incidentes.
- Documentação contratual de tratamento de dados, suboperadores e transferências internacionais.
- Custo total previsível: licenças, usuários, implantação, suporte, integrações, impostos e eventuais módulos adicionais.

**Regra de privacidade:** o CRM comercial deve conter somente dados administrativos mínimos. Não inserir diagnóstico, substâncias utilizadas, prontuários, conteúdo de sessões, histórico médico ou outros dados sensíveis de pacientes. A pesquisa não autoriza inserir dados reais em contas de teste.

## 2. Comparativo executivo

| Plataforma | Entrada/preço público consultado | Aderência funcional observada | Pontos de atenção |
|---|---|---|---|
| **Zoho CRM** | Gratuito para até 3 usuários; Standard anunciado a US$ 14/usuário/mês na página oficial (cobrança anual). Página comparativa brasileira apresenta referência de R$ 80/usuário/mês no Standard, sujeita a confirmação no checkout. | O Standard lista vários pipelines, módulos personalizados e importação/exportação. Há exportação por módulo em CSV/XLSX e opção de backup completo. | Confirmar preço final brasileiro, edição necessária para permissões por equipe/campo, localização do data center, DPA, suboperadores e escopo do backup. |
| **Bitrix24** | Gratuito para 1–2 usuários; Basic anunciado por R$ 279/mês no anual (5 usuários) e R$ 399/mês no mensal. | Planos pagos anunciam funis de vendas; há permissões de acesso por função e exportação de elementos CRM conforme permissões/plano. | Produto amplo, com muitos módulos; testar simplicidade e segregação real. A documentação informa hospedagem nos EUA para contas da zona .com.br. Confirmar contrato, transferências internacionais e plano necessário para exportações e controles. |
| **HubSpot** | CRM gratuito para até 2 usuários; Sales Hub Starter anunciado a partir de US$ 7/licença/mês em oferta anual, com preço de referência também exibido como US$ 20; Professional a partir de US$ 90/licença/mês em anual e taxa obrigatória de onboarding de US$ 1.500 indicada na página consultada. | CRM gratuito inclui contatos, negócios/pipelines e dashboards. Starter acrescenta campos obrigatórios e conjuntos de permissões; níveis superiores oferecem controles mais avançados. | Limite de usuários no gratuito; confirmar quantidade de pipelines, granularidade das permissões e custo real para a equipe. Data center atribuído por geolocalização no cadastro; contas brasileiras podem exigir confirmação de região e transferência internacional. |
| **Pipedrive** | Lite anunciado a US$ 14/usuário/mês com cobrança anual; teste grátis de 14 dias. | Foco em leads, negócios, contatos e gestão comercial. Planos superiores incluem campos, automações e controles adicionais. | Grupos de visibilidade e permissões personalizadas mais granulares aparecem nos níveis Premium/Ultimate; validar custo para segregar as três operações. A empresa informa que contas do restante do mundo tendem a ficar nos EUA, mas a região exata deve ser confirmada com suporte. |

**Observação sobre preços:** valores são referências públicas capturadas na data da pesquisa, não propostas comerciais. Podem variar por moeda, impostos, promoções, número de licenças, ciclo de cobrança, região, pacote e alterações do fornecedor. Não comparar diretamente USD e BRL sem cotação e custo total.

## 3. Leitura por plataforma

### Zoho CRM — melhor candidato para prova funcional inicial

Pontos favoráveis:
- Plano gratuito com até três usuários, útil para exploração com dados fictícios.
- A edição Standard anuncia vários pipelines, o que se aproxima da necessidade de separar central, B2B e B2C.
- Exportação de módulos em CSV/XLSX e backup completo documentados.
- Possibilidade de solicitar DPA ao fornecedor e identificação do data center da conta.

Pontos que precisam ser demonstrados:
- Separação de registros e campos por operação e por papel de usuário.
- Se os controles necessários estão no Standard ou exigem edição superior.
- Exportação de todos os objetos, anexos, histórico e configurações relevantes para migração.
- Região efetiva de armazenamento e lista de suboperadores aplicáveis à conta brasileira.

### Bitrix24 — candidato para custo fixo por equipe

Pontos favoráveis:
- Plano gratuito para exploração inicial de 1–2 usuários.
- Preço fixo por organização nos planos pagos consultados, com limites de usuários definidos.
- Funis e permissões por função documentados.
- Exportação de elementos CRM com permissões específicas.

Pontos que precisam ser demonstrados:
- Se a interface e o conjunto de módulos não geram complexidade desnecessária.
- Se o plano escolhido permite três pipelines e permissões de leitura/edição/exportação suficientemente granulares.
- Se a hospedagem nos EUA e os mecanismos contratuais de transferência internacional são aceitáveis após análise jurídica.
- Quais dados, anexos, históricos e configurações são efetivamente exportáveis no plano contratado.

### HubSpot — referência de usabilidade e evolução

Pontos favoráveis:
- CRM gratuito com contatos, negócios, pipelines e dashboards.
- Caminho de evolução entre plano gratuito e planos pagos.
- Starter lista campos obrigatórios e conjuntos de permissões.

Pontos que precisam ser demonstrados:
- Quantidade e configuração de pipelines no plano aplicável.
- Se a segregação de dados entre as três operações exige plano superior.
- Custo real por usuário e eventuais taxas obrigatórias de onboarding.
- Região de hospedagem atribuída à conta brasileira, suboperadores e transferências.

### Pipedrive — referência de operação comercial

Pontos favoráveis:
- Ferramenta focada em gestão de leads e negócios.
- Planos superiores oferecem recursos de visibilidade e permissões em grupos.
- DPA público inclui disposições específicas para transferências originadas do Brasil.

Pontos que precisam ser demonstrados:
- Custo total do nível necessário para criar grupos de visibilidade independentes.
- Se os três fluxos cabem sem customização excessiva.
- Exportação completa de dados, anexos, atividades e histórico.
- Data center efetivo da conta e subprocessadores envolvidos.

## 4. Privacidade, segurança e transferência internacional

A existência de DPA, certificações ou menções a GDPR/HIPAA não comprova, isoladamente, conformidade da operação da Vida por Vidas com a LGPD. Antes de qualquer cadastro real, exigir e revisar:

1. Identificação da entidade contratada e papéis de controlador/operador conforme o fluxo real.
2. DPA/contrato de tratamento, instruções documentadas, confidencialidade e responsabilidades.
3. Países de armazenamento, acesso remoto, suporte, backup e suboperadores.
4. Mecanismo válido para transferência internacional, quando aplicável, incluindo cláusulas-padrão contratuais da ANPD quando exigidas.
5. Prazo de retenção, exclusão, devolução e assistência em solicitações de titulares.
6. Controles de acesso, MFA, logs, criptografia, backups, incidentes e continuidade.
7. Possibilidade de restringir exportação, downloads, integrações e acesso por função.
8. Processo de encerramento contratual e exportação de dados em formato utilizável.

Achados públicos que merecem atenção:
- Zoho informa que o data center é selecionado com base no país escolhido no cadastro e que o DPA pode ser solicitado.
- Bitrix24 informa que contas da zona .com.br armazenam dados nos Estados Unidos.
- HubSpot informa que a região de hospedagem é atribuída no cadastro com base na geolocalização do IP; a região exata deve ser confirmada.
- Pipedrive informa que contas do restante do mundo tendem a ser hospedadas nos EUA, com possibilidade de confirmação da região exata junto ao suporte; seu DPA menciona cláusulas-padrão brasileiras para transferências aplicáveis.

Esses pontos são alertas de diligência, não conclusões jurídicas nem avaliação de adequação final.

## 5. Recomendação de encaminhamento — sem escolha de fornecedor

**Levar Zoho CRM e Bitrix24 para uma prova funcional comparativa**, mantendo HubSpot e Pipedrive como referências de experiência e custo. A indicação é apenas para organizar a próxima avaliação, não para contratar.

A prova deve usar exclusivamente dados fictícios e demonstrar:
- Criação dos três pipelines e seus campos independentes.
- Usuário da central sem acesso aos registros internos B2B/B2C, e vice-versa, conforme matriz de permissões.
- Restrição de exportação por função.
- Histórico de alterações e atribuição de responsável.
- Relatórios separados por pipeline.
- Exportação e reimportação de registros fictícios, verificando caracteres, relacionamentos e anexos.
- Exclusão de um registro de teste e evidência do fluxo de exclusão.
- MFA, logs, recuperação e encerramento de acesso de usuário.
- Custo para o número real de usuários, com impostos, onboarding e integrações discriminados.

## 6. Perguntas para fornecedores

Solicitar resposta escrita, vinculada ao plano e região cotados:
1. Quantos pipelines independentes estão incluídos?
2. É possível restringir registros, campos, relatórios e exportação por equipe/função?
3. É possível manter os três fluxos sem compartilhamento automático de contatos ou negócios?
4. Quais formatos e objetos podem ser exportados? Incluem anexos, atividades, notas, relacionamentos e histórico?
5. Qual o data center exato da conta e onde ficam backups e suporte?
6. Quais suboperadores podem acessar dados e em quais países?
7. Há DPA disponível em português ou com cláusulas aplicáveis à LGPD e transferências internacionais?
8. Como funcionam retenção, exclusão, devolução e exportação após encerramento?
9. Qual o preço final para 2, 3 e 5 usuários, mensal e anual, incluindo impostos e implantação?
10. Quais recursos críticos dependem de add-ons ou planos superiores?

## 7. Critérios de decisão e bloqueios

Nenhuma plataforma deve ser escolhida até que:
- a prova funcional passe nos testes de segregação e exportação;
- o custo total esteja documentado;
- a região de dados e os suboperadores estejam identificados;
- o DPA e os mecanismos de transferência tenham sido revisados por responsável jurídico;
- a matriz de acessos e a governança operacional estejam aprovadas;
- exista plano de saída/migração testado.

**Bloqueio explícito:** não criar conta com dados reais, importar planilhas de contatos, conectar WhatsApp/e-mail, instalar pixels ou liberar acesso de parceiros durante esta etapa.

## 8. Fontes públicas consultadas

### Preços e funcionalidades
- Zoho CRM — preços e edições: https://www.zoho.com/pt-br/crm/zohocrm-pricing.html
- Zoho CRM — exportar dados: https://help.zoho.com/portal/pt/kb/crm/data-administration/export-data/articles/exportar-dados-do-crm
- Bitrix24 — preços Brasil: https://www.bitrix24.com.br/prices/
- Bitrix24 — permissões por função: https://helpdesk.bitrix24.com.br/open/24552588/
- Bitrix24 — exportação CRM: https://helpdesk.bitrix24.com.br/open/20992184/
- HubSpot — preços Sales Hub: https://br.hubspot.com/pricing/sales
- HubSpot — infraestrutura e hospedagem: https://knowledge.hubspot.com/account-security/hubspot-cloud-infrastructure-and-data-hosting-frequently-asked-questions
- Pipedrive — preços: https://www.pipedrive.com/en/pricing
- Pipedrive — visibilidade e permissões: https://support.pipedrive.com/en/article/visibility-and-permissions-overview

### Privacidade, segurança e localização
- Zoho — segurança e data centers: https://www.zoho.com/security-faq.html
- Zoho — privacidade/DPA: https://www.zoho.com/gdpr.html
- Bitrix24 — infraestrutura e regiões: https://www.bitrix24.com/gdpr/
- Bitrix24 — segurança: https://www.bitrix24.com/security/
- HubSpot — DPA: https://legal.hubspot.com/dpa
- Pipedrive — DPA: https://www.pipedrive.com/en/privacy/dpa
- Pipedrive — segurança e regiões: https://support.pipedrive.com/en/article/how-secure-is-my-data-in-pipedrive

---
**Nota de atualização:** preços, planos, recursos, termos e regiões de hospedagem devem ser reconfirmados diretamente com cada fornecedor antes de qualquer decisão ou contratação.


## 0. Limite de escopo atualizado — 21/12/2026

A comparação de Zoho CRM, Bitrix24 e demais ferramentas comerciais deve ser interpretada exclusivamente como avaliação de apoio às operações comerciais da Vida por Vidas: central independente de relacionamento/encaminhamento e rede profissional B2B/B2C.

O projeto terá também um **sistema próprio para administrar todas as operações das clínicas, incluindo CRM**. Portanto, este comparativo não é uma seleção de plataforma para gestão clínica ou administrativa das unidades e não deve gerar duplicidade com o sistema próprio. Não usar CRM comercial externo para pacientes, prontuários, internações, prescrições, farmácia, evolução terapêutica ou operação interna das clínicas.

A decisão de contratar uma ferramenta externa depende de demonstrar necessidade e vantagem para as jornadas comerciais da Vida por Vidas, considerando inclusive a possibilidade de desenvolver essas funções na própria plataforma do negócio. Nenhuma contratação está aprovada.
