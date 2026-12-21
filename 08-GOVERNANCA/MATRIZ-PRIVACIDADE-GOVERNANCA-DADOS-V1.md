# Matriz de privacidade e governança de dados — Vida por Vidas v1

**Status:** matriz preliminar de desenho; requer validação jurídica, técnica e operacional antes de uso real.  
**Referência:** LGPD (Lei nº 13.709/2018). Este documento não é parecer jurídico.

## 1. Regra central

A central deve operar com minimização de dados desde o primeiro contato. Dados de saúde são dados pessoais sensíveis. O CRM de marketing/encaminhamento não deve funcionar como prontuário, ficha clínica ou repositório de relatos íntimos.

Não presumir que consentimento é sempre a base legal adequada. A base legal deve ser definida por finalidade, contexto, papel de cada agente e fluxo concreto, com orientação especializada.

## 2. Mapa preliminar de tratamento

| Processo | Finalidade | Dados previstos | Restrição / validação |
|---|---|---|---|
| Recepção de contato | Retornar solicitação | Canal, data/hora, meio de contato e nome se necessário | Minimizar; definir base legal e aviso |
| Entendimento administrativo | Identificar região e preferência | Região, instituição de interesse, preferência de contato | Não coletar história clínica |
| Consulta à instituição | Confirmar informação operacional | Instituição consultada, serviço/condição confirmada e data | Não transmitir dados pessoais sem necessidade |
| Encaminhamento | Permitir contato da instituição | Somente dados mínimos necessários ao contato | Definir base legal, transparência, destinatário e canal seguro |
| Acompanhamento | Informar status administrativo | Etapa, data, responsável e retorno | Não registrar desfecho clínico |
| Métricas | Avaliar operação | Contagens e indicadores agregados | Evitar identificadores e pequenos grupos reidentificáveis |
| Rede profissional B2B/B2C | Gerir proposta, agenda e contratação | Dados cadastrais e comerciais necessários | Pipeline separado; registros clínicos fora do CRM comercial |

## 3. Classificação e tratamento

- **Dados cadastrais/de contato:** acesso restrito a quem precisa realizar o atendimento.
- **Dados de interesse administrativo:** região, canal, instituição pretendida e etapa; acesso conforme função.
- **Dados pessoais sensíveis:** evitar coletar na central. Se uma necessidade concreta e legítima exigir tratamento, interromper o fluxo comum e submeter a desenho específico, base legal, controles e ambiente apropriado.
- **Dados clínicos e prontuários:** não armazenar no CRM comercial, em planilhas de marketing, GPTs, pixels, ferramentas de analytics ou repositório Git.
- **Dados de crianças/adolescentes ou pessoas vulneráveis:** não criar fluxo padrão sem avaliação jurídica e salvaguardas específicas.

## 4. Controles mínimos de segurança

1. Contas individuais; vedado compartilhar login.
2. Autenticação multifator sempre que disponível.
3. Acesso por função e princípio do menor privilégio.
4. Remover acessos imediatamente quando a pessoa deixar a função.
5. Não usar planilhas públicas ou links abertos para dados pessoais.
6. Não inserir dados pessoais, tokens, senhas ou chaves em GitHub, prompts, GPTs ou ferramentas não aprovadas.
7. Evitar exportações locais; quando indispensáveis, proteger, limitar acesso e apagar ao fim da finalidade.
8. Usar canal seguro e destinatário confirmado para compartilhamento.
9. Manter registro de acessos/alterações quando a ferramenta permitir.
10. Testar integrações para garantir que campos pessoais não sejam enviados a pixels, analytics ou plataformas de anúncios.

## 5. Retenção e descarte

**Prazo ainda não definido.** Não inventar prazo universal. Antes do piloto, estabelecer uma tabela por finalidade e categoria de dado, considerando necessidade, obrigações legais/regulatórias, defesa de direitos e término do tratamento.

A tabela deve indicar: categoria, finalidade, evento inicial, prazo aprovado, fundamento, responsável, método de descarte/anonimização e exceções de preservação. Ao final, eliminar ou anonimizar de forma segura, quando cabível.

## 6. Transparência e direitos dos titulares

Antes da coleta, disponibilizar aviso claro com: identidade e contato do agente responsável; finalidades; categorias de dados; compartilhamentos; direitos; canal de atendimento; retenção em termos compreensíveis; e informações relevantes sobre decisões automatizadas, se houver.

Definir um canal institucional de privacidade e um procedimento para receber, autenticar proporcionalmente, encaminhar e responder solicitações. Não divulgar contato, encarregado ou prazo de resposta até confirmação formal.

## 7. Compartilhamento com instituições

Antes de qualquer integração ou envio recorrente, documentar:
- identidade da instituição destinatária;
- finalidade específica;
- categorias mínimas de dados;
- base legal validada;
- informação dada à pessoa;
- papel e responsabilidade de cada agente;
- canal e medidas de segurança;
- retenção e descarte;
- procedimento de incidente e atendimento de direitos.

A relação de parceria ou remuneração não autoriza, por si só, o compartilhamento de dados pessoais.

## 8. Incidentes de segurança

Criar procedimento interno para: identificar, conter, preservar evidências, avaliar dados e titulares afetados, escalar ao responsável designado, documentar decisões e cumprir comunicações legalmente exigidas. Definir responsáveis, canal interno, fornecedores e prazos com assessoria especializada antes do piloto. Não improvisar comunicação pública nem ocultar incidentes.

## 9. Proibições explícitas

- Upload de listas de pacientes, prontuários ou dados clínicos para GPTs.
- Uso de dados sensíveis para segmentação de anúncios ou públicos personalizados.
- Envio de dados pessoais para pixels ou analytics.
- Compartilhamento por grupos pessoais ou planilhas abertas.
- Coleta de diagnóstico ou histórico de consumo como requisito de atendimento comercial.
- Uso de dados para finalidade incompatível sem avaliação e transparência adequadas.

## 10. Checklist de prontidão

- [ ] Mapear agentes e papéis em cada fluxo.
- [ ] Validar base legal por finalidade.
- [ ] Aprovar aviso de privacidade.
- [ ] Designar canal de privacidade e responsáveis.
- [ ] Aprovar tabela de retenção e descarte.
- [ ] Avaliar fornecedores, contratos, localização e transferência de dados, quando aplicável.
- [ ] Configurar controle de acesso, MFA, logs e cópias de segurança.
- [ ] Testar formulário e CRM para evitar campos sensíveis.
- [ ] Formalizar compartilhamento com instituições.
- [ ] Criar plano de resposta a incidentes.
- [ ] Treinar equipe e realizar teste com dados fictícios.

## 11. Decisões em aberto

| Tema | Estado |
|---|---|
| Plataforma de CRM | A definir após requisitos, custo, exportação e segurança |
| Controlador/operador em cada fluxo | Pendente de análise |
| Base legal por finalidade | Pendente de validação |
| Aviso de privacidade | Pendente |
| Canal de direitos dos titulares | Pendente |
| Retenção e descarte | Pendente |
| Fornecedores e integrações | Pendente de avaliação |
| Acordos de compartilhamento | Pendente |
| Responsável por incidentes | Pendente de designação |

---
**Critério de liberação:** não iniciar coleta ou compartilhamento real até que os itens críticos aplicáveis estejam definidos, aprovados e implementados.
