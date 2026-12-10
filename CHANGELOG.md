# Histórico de alterações

## Não publicado

- Atualiza o README do portal para refletir a configuração de produção e a conferência pendente da Medição otimizada. Base `ae03740`. Alteração em `README.md` e `CHANGELOG.md`.

## Documentação — 10/12/2026

- Registro centralizado do monitoramento GA4 e painel Data Studio em `docs/MONITORAMENTO.md`; sem alteração funcional ou de versão.

## v0.2.0 (preparada para produção)

- Integração opcional com GA4 em `analytics.js`, com Consent Mode básico, escolha persistente e revogação pelo rodapé. O modo de produção permite a coleta apenas na página inicial oficial e com autorização. Ambientes locais e experimentais continuam bloqueados.
- Preparação da versão a partir de `34fe269` (`ubuntumaker-teste`), com atualização da versão no rodapé, do modo do GA4 em `index.html` e da documentação.
- Referência da integração: `a030212` (`ubuntumaker-teste`). A integração altera também `index.html`, `style.css` e `README.md` para incluir os controles e documentar a configuração de produção.
- Playwright com Chromium validou consentimento, revogação, bloqueio fora de produção e regressões de navegação e layout. As requisições do Google foram simuladas localmente. O teste visual local da integração foi aprovado.
- Redesign experimental do portal com cabeçalho institucional, apresentação central e sete cartões de acesso ou situação.
- Grade responsiva de uma a quatro colunas com cartões de dimensões equivalentes e última linha centralizada.
- SVGs locais, foco de teclado visível e rodapé compacto com crédito ao NuRIA, identificação do IFSP e versão do portal.
- Referência de partida: `0f6bbfa` (`teste/interface-ifsp`). A implementação altera `index.html`, `style.css`, os ícones em `assets/img/` e o `README.md`.
- Playwright com Chromium validou 12 larguras, recursos locais, teclado e navegação na mesma aba com destinos simulados.

## v0.1.0

- Página inicial responsiva com quatro áreas do laboratório.
- Links para os catálogos de corte a laser e impressão 3D e para a organização UbuntuMaker no GitHub.
- Uso da marca colorida oficial do IFSP — Campus Hortolândia no cabeçalho e no rodapé, sem texto institucional duplicado.
- Correção do nome do NuRIA para Núcleo de Robótica e Inteligência Artificial.
- Ilustrações SVG locais e estrutura estática compatível com GitHub Pages.
