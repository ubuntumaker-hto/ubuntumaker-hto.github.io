# Monitoramento UbuntuMaker HTO

Registro técnico — 10/12/2026. IFSP – Câmpus Hortolândia / NuRIA.

## Objetivo e arquitetura

Medir audiência das aplicações educacionais e extensionistas, subsidiando gestão e relatórios institucionais. GitHub Pages hospeda aplicações estáticas HTML/CSS/JavaScript; cada aplicação utiliza seu módulo analytics.js, com Consent Mode básico, enviando visualizações para uma propriedade GA4 compartilhada. O conector nativo Google Analytics do Data Studio (Looker Studio) alimenta o relatório gerencial. Não há servidor próprio, banco de dados adicional ou serviço pago previsto.

| Configuração | Valor |
|---|---|
| Conta (nome informado na configuração) | UbuntuMaker |
| Propriedade | UbuntuMaker HTO |
| Fluxo web | UbuntuMaker Web |
| ID de medição público | G-M36REG812P |
| Fuso informado | São Paulo (UTC−03) |
| Custo mensal previsto | R$ 0,00 (planos gratuitos, sujeitos aos limites e termos dos fornecedores) |

## Inventário

| Repositório | URL oficial | Nome no relatório |
|---|---|---|
| ubuntumaker-hto.github.io | https://ubuntumaker-hto.github.io/ | Portal principal |
| site-corte-a-laser | https://ubuntumaker-hto.github.io/site-corte-a-laser/ | Portal de corte a laser |
| site-impressao-3d | https://ubuntumaker-hto.github.io/site-impressao-3d/ | Portal de impressão 3D |
| agregador-svgs | https://ubuntumaker-hto.github.io/agregador-svgs/ | Agregador SVG |
| agregador-impressao-3d | https://ubuntumaker-hto.github.io/agregador-impressao-3d/ | Agregador de designs 3D |
| calibracao-laser-vs6040 | https://ubuntumaker-hto.github.io/calibracao-laser-vs6040/ | Calibração de corte a laser |
| chaveiros-futebol | https://ubuntumaker-hto.github.io/chaveiros-futebol/ | Chaveiros de futebol |
| conversor_chaveiro_corte_laser | https://ubuntumaker-hto.github.io/conversor_chaveiro_corte_laser/ | Conversor de chaveiros |
| gerador-3d-parametrico | https://ubuntumaker-hto.github.io/gerador-3d-parametrico/ | Gerador paramétrico 3D |
| gerador-chaveiro-3d | https://ubuntumaker-hto.github.io/gerador-chaveiro-3d/ | Gerador de chaveiros 3D |
| keychain-emoji-generator | https://ubuntumaker-hto.github.io/keychain-emoji-generator/ | Chaveiros de emojis |
| keychain-generator | https://ubuntumaker-hto.github.io/keychain-generator/ | Chaveiros personalizados |
| keychain-personagens | https://ubuntumaker-hto.github.io/keychain-personagens/ | Chaveiros de personagens |

## Consentimento e privacidade

A tag só deve ser carregada após Aceitar, em modo production, na origem e caminho oficiais autorizados e sem parâmetros de consulta. Recusar impede a coleta. Preferências de cookies permite revogar, bloquear eventos futuros e remover cookies próprios de estatísticas. A preferência é armazenada localmente; nas implementações documentadas, cada aplicação mantém sua preferência e prefixo de cookies. Não enviar formulários, identificadores de contas, arquivos ou conteúdo de projetos. Os recursos de publicidade são negados no código. O módulo usa URL e título canônicos; o portal principal omite a referência de origem. GA4 pode utilizar identificadores de navegador após consentimento.

**Configuração administrativa:** o responsável informou Google Signals e personalização de anúncios desativados, retenção de eventos de 14 meses, de usuários de 2 meses e renovação por atividade desativada; consentimento automático não permitido. Essas informações vêm da sessão de configuração, não de auditoria administrativa independente. Confirmar também coleta de dados fornecidos pelo usuário, integrações publicitárias e localização/dispositivo granular. Não declarar conformidade LGPD sem avaliação institucional.

**Divergência importante:** os READMEs exigem Medição otimizada desativada, mas durante a configuração inicial foram mantidas visualizações, rolagens, cliques externos e downloads automáticos. Verificar e alinhar a configuração do fluxo, preferencialmente desativando a Medição otimizada para limitar a coleta ao evento manual previsto no código. A documentação não comprova a configuração efetiva. Não interpretar visualizações como visitantes únicos nem afirmar que somente o evento manual foi recebido antes dessa verificação.

## Integração de novas ferramentas

1. Inspecionar o código e README existentes; criar branch experimental a partir de main atualizado, preservando alterações.
2. Reutilizar o mecanismo validado no portal principal; adaptar URL canônica, caminhos elegíveis, título, chave de preferência e prefixo de cookies. Usar o mesmo ID de medição.
3. Preservar acessibilidade, interface e funcionalidades. Manter environment: "test" durante o desenvolvimento; não carregar a tag em localhost, prévias ou caminhos não autorizados.
4. Testar consentimento, recusa, persistência, revogação, armazenamento bloqueado e regressões. Interceptar a origem oficial e os endpoints do Google em testes automatizados; não enviar eventos reais.
5. Atualizar README e CHANGELOG. Após aprovação, ativar production, revisar o diff, abrir PR e respeitar verificações e proteção de main. Confirmar deploy do Pages.
6. Validar a URL oficial com consentimento e consultar GA4 em tempo real; adicionar o caminho e nome amigável ao campo calculado do painel.

## Validação e diagnóstico

Os 13 sites foram publicados e o responsável confirmou o aviso de consentimento e 13 caminhos distintos no GA4 em tempo real durante testes de dezembro de 2026. Essa evidência é a validação operacional relatada, não uma nova execução dos testes nesta revisão. Os acessos de teste em produção entram nas estatísticas. O relatório agregado ainda estava recebendo dados parciais ao ser construído.

- Em ambiente local, verificar no painel Rede a ausência de requisições ao Google mesmo após aceitar.
- Em produção, confirmar URL canônica, consentimento, versão publicada e requisições; consultar Relatórios > Tempo real > Páginas.
- Bloqueadores como uBlock e proteções do navegador podem impedir a coleta. Para diagnóstico, desativar temporariamente apenas no site testado e restaurar depois; não contornar o bloqueio no código.
- O tempo real e relatórios agregados não são equivalentes. Dados recentes podem levar até 24–48 horas para processamento completo e o conector pode usar cache. Incluir hoje no período, atualizar dados e verificar filtros e limites antes de diagnosticar falha.
- O relatório mede apenas a audiência observável; não representa todos os visitantes. Usuários podem ser identificadores distintos entre ferramentas e não equivalem necessariamente a pessoas únicas. Não somar usuários distintos das linhas como total global.

## Painel Data Studio

Relatório UbuntuMaker HTO — Relatório de acessos, conforme configuração relatada. Conectar a propriedade UbuntuMaker HTO pelo conector nativo gratuito Google Analytics. Configurar período móvel de últimos 30 dias incluindo hoje, quando desejado. Layout personalizado 1600 × 700 px, navegação por guias, ajustar à largura, identidade IFSP; preservar legibilidade e evitar cortes. A configuração real do relatório não foi inspecionada por esta auditoria.

| Página | Componentes / dimensão | Métricas |
|---|---|---|
| Visão geral | Cartões; série temporal por Data; ranking por Site ou ferramenta | Visualizações, Total de usuários, Sessões; ranking por Visualizações |
| Sites e ferramentas | Tabela por Site ou ferramenta; lista suspensa pelo mesmo campo; série temporal por Data com detalhamento Site ou ferramenta | Visualizações, Total de usuários; série por Visualizações |
| Alcance e público | Mapa por País; tabela País/Região/Cidade; rosca por Categoria do dispositivo; barras por Grupo de canais padrão da sessão | Total de usuários (mapa, tabela e rosca); Sessões (canais) |

Dados de localização são aproximados; valores (not set) podem decorrer de privacidade ou disponibilidade. A origem de tráfego pode ser incompleta, inclusive pela omissão de referência no código. Configurações dos gráficos são o registro da construção relatada, não uma inspeção direta do painel final.

### Campo calculado

Na fonte de dados, o responsável renomeou Caminho da página para CaminhoPagina e criou Site ou ferramenta:

```sql
CASE
  WHEN CaminhoPagina = "/" THEN "Portal principal"
  WHEN CaminhoPagina = "/site-corte-a-laser/" THEN "Portal de corte a laser"
  WHEN CaminhoPagina = "/site-impressao-3d/" THEN "Portal de impressão 3D"
  WHEN CaminhoPagina = "/agregador-svgs/" THEN "Agregador SVG"
  WHEN CaminhoPagina = "/agregador-impressao-3d/" THEN "Agregador de designs 3D"
  WHEN CaminhoPagina = "/calibracao-laser-vs6040/" THEN "Calibração de corte a laser"
  WHEN CaminhoPagina = "/chaveiros-futebol/" THEN "Chaveiros de futebol"
  WHEN CaminhoPagina = "/conversor_chaveiro_corte_laser/" THEN "Conversor de chaveiros"
  WHEN CaminhoPagina = "/gerador-3d-parametrico/" THEN "Gerador paramétrico 3D"
  WHEN CaminhoPagina = "/gerador-chaveiro-3d/" THEN "Gerador de chaveiros 3D"
  WHEN CaminhoPagina = "/keychain-emoji-generator/" THEN "Chaveiros de emojis"
  WHEN CaminhoPagina = "/keychain-generator/" THEN "Chaveiros personalizados"
  WHEN CaminhoPagina = "/keychain-personagens/" THEN "Chaveiros de personagens"
  ELSE CaminhoPagina
END
```

Aplicar o campo ao ranking, tabela, filtro e detalhamento da série. Atualizar a fórmula ao adicionar ferramentas.

### Compartilhamento e manutenção

No relatório, Compartilhar > acesso geral Restrito; conceder Leitor aos integrantes autorizados e edição somente aos mantenedores. Verificar também permissões da fonte de dados e do GA4. Não publicar link com acesso aberto nem credenciais. A concessão efetiva de permissões não foi verificada. Registrar o endereço do relatório em ambiente interno autorizado, não neste repositório público. Revisar periodicamente acessos da equipe, integridade do painel e limites gratuitos. Para histórico institucional, considerar exportação periódica de agregados sem dados pessoais (proposta).

## Pendências

- Validação institucional de privacidade e LGPD, incluindo informação ao visitante e governança de acesso.
- Conferência administrativa da Medição otimizada e demais opções de coleta, conforme divergência acima.
- Conferência dos dados agregados das 13 aplicações após processamento e dos mapeamentos do painel.
- Eventos personalizados de geração/exportação SVG, DXF e STL: futuros, não implementados nem validados.
- Acesso administrativo GA4/Data Studio e diretório local ~/Dev não disponíveis para esta auditoria remota.
