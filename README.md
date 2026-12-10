# UbuntuMaker HTO — Portal principal

Portal de ferramentas e recursos do laboratório de fabricação digital UbuntuMaker do IFSP – Câmpus Hortolândia. O NuRIA apoia a organização do espaço.

Versão preparada para produção: **0.2.0**.

## Executar no Ubuntu

Na raiz da branch experimental `ubuntumaker-teste`, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra <http://127.0.0.1:8000/>. O portal usa HTML, CSS, JavaScript e SVG locais. Não há etapa de build nem dependências além do Python 3 para servir os arquivos no teste local.

## Cartões e navegação

Para acrescentar uma ferramenta, inclua um `article.cartao` em `section.grade` com o SVG local, o título e o indicador correspondente. A grade passa de uma para duas, três e quatro colunas a partir de 480, 800 e 1100 px. A última linha fica centralizada com cartões da mesma largura das demais.

Corte a laser e Impressão 3D abrem na mesma aba. Os demais cartões exibem seu estado. Os três itens do menu institucional aguardam páginas correspondentes.

## Identidade visual

- O arquivo original `assets/img/logo-ubuntumaker.png` foi copiado de [site-corte-a-laser](https://github.com/ubuntumaker-hto/site-corte-a-laser) na implementação inicial.
- O símbolo do IFSP foi recuperado de `assets/img/simbolo-ifsp.png` no commit `83f5e3d` e aparece ao lado da identificação do câmpus. O ambiente de desenvolvimento bloqueou o download da [assinatura horizontal do acervo do IFSP](https://imagens.ifsp.edu.br/wp-content/uploads/photo-gallery/Campus_HTO/thumb/Marca_IFSP_2015_Hto_H_1.png?bwg=1724331302), que era carregada remotamente na referência experimental.

## Validação da interface experimental

A branch local `ubuntumaker-teste` parte do commit `0f6bbfa` de `teste/interface-ifsp`. O GitHub não anunciava uma branch com o nome `ubuntumaker-teste` durante a implementação.

Playwright com Chromium verificou a página e as imagens locais, os estados dos cartões e do menu, o atalho de conteúdo e o foco por teclado. A grade teve dimensões equivalentes, última linha centralizada e ausência de rolagem horizontal em 12 larguras de 320 a 1671 px. Os destinos foram simulados para conferir as URLs e a abertura na mesma aba. O GitHub da organização respondeu com HTTP 200. O acesso direto aos dois portais temáticos foi bloqueado pela rede do ambiente de desenvolvimento.

## Estatísticas de visitas

Consulte a [documentação centralizada de monitoramento](docs/MONITORAMENTO.md), incluindo o painel Data Studio e as pendências administrativas.

O módulo `analytics.js` usa JavaScript nativo e Google Consent Mode básico com a propriedade `G-M36REG812P`. A tag do Google é solicitada apenas depois de **Aceitar**. **Recusar** mantém a coleta desativada. O botão **Preferências de cookies** no rodapé permite voltar ao aviso e revogar a autorização. A revogação bloqueia eventos futuros e remove os cookies de estatísticas do portal. A escolha fica no armazenamento local do navegador. Se o armazenamento estiver bloqueado, vale até sair da página.

O portal registra uma visualização da página inicial por ativação da coleta na página. O módulo usa título e endereço canônicos, omite o endereço de referência e não lê formulários, parâmetros de URL, identificadores de contas ou conteúdo dos projetos. Com a autorização, o GA4 pode usar um identificador aleatório do navegador nos cookies de estatísticas. Os sinais do Google, a personalização de anúncios e os três tipos de consentimento publicitário ficam desativados no código.

A versão 0.2.0 usa `environment: "production"` no `index.html`. Além dessa configuração e do consentimento, o módulo exige a origem HTTPS e o caminho exato da página inicial oficial, `https://ubuntumaker-hto.github.io/`, sem parâmetros de consulta. Testes locais, endereços de prévia e subdiretórios não carregam a tag. Use `environment: "test"` se precisar simular a interface com a coleta desligada na própria URL oficial.

Antes de ativar a versão de produção, confirme no fluxo web do GA4 que a **Medição otimizada** está desativada e que os sinais do Google, a personalização de anúncios, a coleta de dados fornecidos pelo usuário e as integrações publicitárias estão desativados na propriedade. Essas configurações administrativas ficam fora do portal.

Para validar localmente, sirva a página conforme as instruções acima e confirme, na aba Rede do navegador, a ausência de requisições ao Google ao aceitar, recusar e revogar. Para exercitar a coleta em testes automatizados, intercepte a origem oficial, sirva o HTML da versão candidata nessa origem interceptada e substitua a tag e os endpoints do Google por respostas locais.
