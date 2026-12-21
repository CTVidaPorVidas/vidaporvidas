# Proposta visual v1 — identidade e interface Vida por Vidas

**Data:** 21/12/2026  
**Status:** proposta para avaliação; não é identidade aprovada nem autorização de publicação.  
**Base:** briefing de identidade, arquitetura estratégica, wireframe e auditoria visual do site.

## 1. Direção proposta

Adotar a linguagem da Rota A do briefing de interface — confiança humana contemporânea — como hipótese de sistema visual para o site. A escolha da Rota B no desenvolvimento do símbolo (quatro faixas integradas) é uma decisão distinta e não determina automaticamente a paleta do site.

A experiência deve ser institucional, acolhedora e clara, sem parecer clínica, call center, campanha religiosa ou plataforma hospitalar. A página deve deixar evidente que Vida por Vidas é uma central independente e que instituições e profissionais executam seus próprios serviços.

## 2. Paleta preliminar e contraste

| Token | HEX | Uso recomendado | Contraste em branco |
|---|---|---|---:|
| brand-900 | #163B46 | Cabeçalho, títulos fortes, fundos institucionais | 12,01:1 |
| brand-700 | #245B66 | Botões primários, links, elementos de navegação | 7,60:1 |
| support-600 | #4F8A83 | Ícones, linhas, grandes elementos e apoio | 3,97:1 |
| accent-500 | #D6A451 | Pequenos detalhes decorativos, nunca texto pequeno | 2,26:1 |
| surface-50 | #F7F8F5 | Fundo geral | — |
| surface-0 | #FFFFFF | Cartões e áreas de leitura | — |
| text-900 | #263238 | Texto principal | 13,16:1 |
| text-600 | #5D6B70 | Texto secundário | 5,52:1 |
| border-200 | #D9E1DF | Bordas e divisórias | — |
| success-700 | #28634F | Mensagens de sucesso | 7,03:1 |
| warning-800 | #8A5A16 | Avisos | 5,91:1 |
| error-700 | #A33A3A | Erros | 6,51:1 |

Os contrastes foram calculados para texto sobre branco; a validação final deve cobrir todos os pares reais de cores e estados de componentes. Texto comum deve atingir pelo menos 4,5:1; texto grande e elementos gráficos relevantes, pelo menos 3:1.

**Regras:** texto principal em #263238; texto auxiliar em #5D6B70; botões com #245B66 e texto branco; #4F8A83 somente em usos compatíveis com seu contraste; âmbar como acento decorativo, não como texto em fundo claro.

## 3. Tipografia proposta

**Família principal:** Inter, em pesos 400, 500, 600 e 700.  
**Fallback:** system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif.

Usar uma família para manter consistência e reduzir carregamento. Se a fonte externa não estiver disponível, o sistema usa a fonte nativa. Não incorporar fontes sem verificar licença, carregamento e política de privacidade.

| Elemento | Desktop | Mobile | Peso |
|---|---:|---:|---:|
| H1 | clamp(2.5rem, 5vw, 4rem) | 2.25rem | 700 |
| H2 | 2rem–2.5rem | 1.75rem | 650 |
| H3 | 1.25rem–1.5rem | 1.2rem | 600 |
| Corpo | 1.0625rem | 1rem | 400 |
| Auxiliar | 0.875rem–0.9375rem | 0.875rem | 400 |
| Navegação/botão | 0.9375rem–1rem | 1rem | 600 |

Altura de linha de corpo entre 1,55 e 1,7; largura de leitura de 60–75 caracteres; evitar blocos longos em caixa alta.

## 4. Linguagem de componentes

- **Botão primário:** fundo brand-700, texto branco, raio moderado, foco visível.
- **Botão secundário:** fundo transparente, contorno brand-700, texto brand-900.
- **Cartões:** branco, borda discreta, sem sombra forte, títulos e descrições curtas.
- **Seções:** alternância entre branco e surface-50, com áreas brand-900 reservadas para mensagens institucionais.
- **Ícones:** lineares e simples, sempre acompanhados de texto.
- **Fotografia:** somente imagens licenciadas/autorizadas; não usar fotos que sugiram equipe, clínica, unidades ou serviços próprios.
- **Marca no protótipo:** wordmark textual provisório. Não usar como final o SVG cuja geometria ainda precisa ser comparada e aprovada.

## 5. Aplicações e arquitetura

A proposta prevê:
1. Cabeçalho simples com navegação clara.
2. Hero com posicionamento e duas rotas principais.
3. Quatro núcleos de atuação, apresentados como frentes distintas.
4. Etapas da conexão com responsabilidades explícitas.
5. Bloco de transparência sobre quem executa cada serviço.
6. Conteúdos informativos.
7. Perguntas frequentes.
8. Contato sem canal inventado ou formulário que recolha dados antes da revisão de privacidade.

## 6. Decisões que continuam pendentes

- Aprovação da paleta final.
- Aprovação da tipografia final.
- Aprovação da assinatura verbal.
- Aprovação da arte-final do símbolo e do lettering.
- Confirmação do canal de contato, titularidade e rotina de atendimento.
- Dados legais do responsável pelo site.
- Política de privacidade, aviso de coleta e fluxo de autorização.
- Validação do estado real de cada núcleo e das ofertas que poderão ser divulgadas.

## 7. Critérios para a próxima revisão

- Revisar o HTML em desktop, tablet e mobile.
- Verificar contraste em todos os estados de interação.
- Testar zoom de 200%, teclado, foco e leitor de tela.
- Confirmar que a central não é confundida com operadora de clínica, tratamento, remoção ou unidades.
- Conferir que nenhum canal, preço, disponibilidade, credencial, parceiro ou resultado foi presumido.
- Somente depois da aprovação visual e institucional iniciar implementação no construtor do site.

**Arquivo de protótipo:** [PROTOTIPO-HOME-VIDA-POR-VIDAS-V1.html](PROTOTIPO-HOME-VIDA-POR-VIDAS-V1.html).  
**Observação:** o protótipo é uma peça de avaliação, não está conectado a serviços, CRM, formulários ou canais de atendimento e não deve ser publicado.
