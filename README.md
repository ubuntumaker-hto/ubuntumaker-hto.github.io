# UbuntuMaker HTO — Portal principal

Portal de ferramentas e recursos do laboratório de fabricação digital UbuntuMaker do IFSP – Câmpus Hortolândia. O NuRIA apoia a organização do espaço.

## Executar no Ubuntu

Na raiz da branch experimental `ubuntumaker-teste`, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra <http://127.0.0.1:8000/>. O portal usa HTML, CSS e SVG locais. Não há etapa de build nem dependências além do Python 3 para servir os arquivos no teste local.

## Cartões e navegação

Para acrescentar uma ferramenta, inclua um `article.cartao` em `section.grade` com o SVG local, o título e o indicador correspondente. A grade passa de uma para duas, três e quatro colunas a partir de 480, 800 e 1100 px. A última linha fica centralizada com cartões da mesma largura das demais.

Corte a laser e Impressão 3D abrem na mesma aba. Os demais cartões exibem seu estado. Os três itens do menu institucional aguardam páginas correspondentes.

## Identidade visual

- O arquivo original `assets/img/logo-ubuntumaker.png` foi copiado de [site-corte-a-laser](https://github.com/ubuntumaker-hto/site-corte-a-laser) na implementação inicial.
- O símbolo do IFSP foi recuperado de `assets/img/simbolo-ifsp.png` no commit `83f5e3d` e aparece ao lado da identificação do câmpus. O ambiente de desenvolvimento bloqueou o download da [assinatura horizontal do acervo do IFSP](https://imagens.ifsp.edu.br/wp-content/uploads/photo-gallery/Campus_HTO/thumb/Marca_IFSP_2015_Hto_H_1.png?bwg=1724331302), que era carregada remotamente na referência experimental.

## Validação da interface experimental

A branch local `ubuntumaker-teste` parte do commit `0f6bbfa` de `teste/interface-ifsp`. O GitHub não anunciava uma branch com o nome `ubuntumaker-teste` durante a implementação.

Playwright com Chromium verificou a página e as imagens locais, os estados dos cartões e do menu, o atalho de conteúdo e o foco por teclado. A grade teve dimensões equivalentes, última linha centralizada e ausência de rolagem horizontal em 12 larguras de 320 a 1671 px. Os destinos foram simulados para conferir as URLs e a abertura na mesma aba. O GitHub da organização respondeu com HTTP 200. O acesso direto aos dois portais temáticos foi bloqueado pela rede do ambiente de desenvolvimento.
