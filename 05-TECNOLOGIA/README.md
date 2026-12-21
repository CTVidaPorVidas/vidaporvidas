# Tecnologia e desenvolvimento

## Ponto de partida
Site informado: https://vidaporvidastratamentos.lovable.app/. Fazer auditoria antes de decidir entre evoluir, reconstruir ou substituir. Não há auditoria registrada neste repositório.

## Escopo
- Site institucional central.
- Páginas por unidade e região.
- Landing pages específicas.
- Formulários de contato com coleta mínima.
- Integração com CRM e canais de atendimento.
- Analytics, Search Console e dashboards.
- SEO técnico, acessibilidade, desempenho e segurança.
- Gestão de conteúdo e manutenção.

## Requisitos
- Mobile-first, acessível, rápido e claro.
- Conteúdo verificável e atualizado.
- Separação de dados por unidade e controle de acesso.
- Minimização de dados pessoais.
- Consentimento e avisos adequados quando aplicáveis.
- Não coletar diagnóstico ou histórico clínico em formulários de marketing.
- Não enviar dados sensíveis a pixels, analytics ou plataformas de anúncios.

## Ferramentas
Lovable foi citado como tecnologia do site atual. Outras ferramentas gratuitas/de baixo custo podem ser avaliadas conforme necessidade, custo, propriedade dos dados e possibilidade de exportação. Não assumir dependência tecnológica antes de auditoria.

## Arquitetura de sistemas — separação estratégica

O projeto prevê duas frentes tecnológicas distintas, com fronteiras funcionais e de dados explícitas:

### A. Sistema próprio das clínicas
Será desenvolvido um sistema próprio para administrar as operações das clínicas, incluindo CRM e os demais processos operacionais. O escopo funcional detalhado, módulos, perfis, dados, integrações, segurança, auditoria, implantação e suporte deverá ser levantado em trilha específica. Este sistema não está sendo substituído pela avaliação de CRM comercial.

### B. Plataforma comercial Vida por Vidas
Abrange site, formulários, canais de relacionamento, central independente de encaminhamento e operação comercial da rede profissional B2B/B2C. O eventual CRM externo em avaliação destina-se somente a essas jornadas comerciais.

### Regras de fronteira
- Não duplicar no CRM comercial as rotinas internas que serão atendidas pelo sistema próprio das clínicas.
- Não armazenar no CRM comercial prontuários, diagnósticos, prescrições, evolução terapêutica, dados de internação ou outros registros clínicos.
- Não presumir integração entre as plataformas. Qualquer integração futura exige desenho técnico, finalidade, base legal, controle de acesso, segurança e autorização próprios.
- Avaliar custo total e necessidade real antes de contratar ferramenta comercial externa; se a plataforma própria da Vida por Vidas atender às jornadas comerciais, a ferramenta externa poderá ser desnecessária.

## Infraestrutura para clínicas como linha de produtos e serviços

Além da plataforma comercial da central e do sistema próprio das clínicas, a Vida por Vidas pretende comercializar às unidades uma oferta de produtos e serviços para estruturar e apoiar a infraestrutura necessária ao funcionamento de uma clínica.

A oferta poderá ser integral ou modular. O catálogo ainda deverá especificar quais componentes serão produtos, ferramentas, sistemas, implantação, suporte, treinamento ou operação continuada; não presumir disponibilidade ou preços já definidos.

Haverá dois caminhos possíveis para cada unidade:
1. Contratar soluções fornecidas ou coordenadas pela Vida por Vidas, inclusive o sistema próprio das clínicas quando estiver desenvolvido e apto à oferta.
2. Manter os sistemas que já utiliza e contratar treinamento/capacitação da equipe ou operação assistida/terceirizada desses sistemas, conforme escopo e contrato.

A oferta não se limita à venda do sistema próprio. Cada serviço deverá definir entregáveis, responsáveis, acessos, limites, suporte, tratamento de dados, segurança, preço e condições de encerramento. A unidade mantém suas responsabilidades institucionais e clínicas; contratos de tecnologia/operação não transferem decisões clínicas à Vida por Vidas.

O detalhamento comercial está em [Portfólio de infraestrutura para clínicas](../01-ESTRATEGIA/PORTFOLIO-INFRAESTRUTURA-CLINICAS-V1.md).