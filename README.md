# UbuntuMaker — Portal principal

Portal de ferramentas digitais e recursos educacionais do laboratório UbuntuMaker, vinculado ao NuRIA (Núcleo de Robótica e Inteligência Artificial) do IFSP (Instituto Federal de Educação, Ciência e Tecnologia de São Paulo) – Câmpus Hortolândia.

O portal reúne os catálogos de corte a laser e impressão 3D. Eletrônica e Área da equipe aparecem como áreas em preparação.

## Executar localmente

Na raiz do repositório, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Acesse <http://127.0.0.1:8000/>. O portal usa HTML e CSS nativos, com imagens locais. O GitHub Pages pode servir os arquivos diretamente, sem etapa de build.

## Identidade visual

- O logotipo UbuntuMaker foi copiado de [site-corte-a-laser](https://github.com/ubuntumaker-hto/site-corte-a-laser), no caminho `assets/img/logo-ubuntumaker.png`.
- As ilustrações SVG foram criadas para este portal. A grade tem uma coluna abaixo de 600 px, duas entre 600 e 1099 px e quatro a partir de 1100 px.
- O cabeçalho e o rodapé usam o [símbolo do Instituto Federal](https://github.com/mmatias2405/clone-portal-IFSP/blob/HEAD/Imagens/ifsp.png) acompanhado da identificação do IFSP – Câmpus Hortolândia. Para esta prévia foi usada uma cópia pública do símbolo. O NuRIA é identificado por seu nome no rodapé.

## Validação da v0.1.0

A referência de partida foi `main` no commit `973d1f5`. A validação local usa Playwright com Chromium para conferir a página inicial, os recursos locais, os links, a navegação por teclado e os pontos de quebra da grade.

Foram verificadas oito larguras de 320 a 1366 px, incluindo os limites da grade, sem rolagem horizontal. Também foram verificados os recursos locais, o foco visível, a abertura dos três links na mesma aba com respostas simuladas e a ausência de erros no console local. A organização no GitHub respondeu com HTTP 200. A rede do ambiente bloqueou a consulta direta aos dois portais no GitHub Pages.
