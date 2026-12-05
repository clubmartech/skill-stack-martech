---
name: stack-martech
description: >-
  Fundamentos de MarTech: categorias e verticais, arquitetura de stack, escolha e troca de
  ferramenta na ordem que evita erro (job → o que já existe → categoria → integração → quem opera
  → custo de saída → marca), avaliação de vendor com fonte datada, sobreposição e custo de stack,
  o lugar de CDP, CRM, CMS, automação e BI. Usa base de vendors. Use para "que ferramenta
  usar para", "vale trocar o X", "monta o stack", "landscape", "avaliar fornecedor", "build
  vs buy", "duas ferramentas para a mesma coisa", "quanto custa esse stack". NÃO use para operar
  ferramenta já escolhida (`site-wordpress`, `automacoes-integracoes`), RFP e contrato
  (`vendor-evaluation`) nem o artigo (`redacao-editorial`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.segmento`, `mercado.modelo`, `mercado.moeda`, `mercado.jurisdicao_privacidade`, `canais.cms`, `canais.esp`, `canais.crm`, `dados.analytics`, `dados.tag_manager`, `operacao.automacao`, `stack.camadas`, `stack.lacunas_conhecidas`, `stack.orcamento_mensal`, `stack.base_de_vendors`, `stack.relatorios_de_mercado`, `stack.templates_de_automacao`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Stack MarTech — decidir com contexto, não por catálogo

Ferramenta não resolve problema de sistema: quem escolhe stack sem entender categoria, integração e operação compra sobreposição e dívida. A recomendação sai de **base própria e relatório datado** — o mercado muda de nome e de dono a cada trimestre.

## A base de vendors: censo, não ranking

Uma base grande de fornecedores por subcategoria responde "quem existe nessa categoria" e "a categoria é fragmentada ou consolidada" — nunca "qual é a melhor". Número de avaliações mede popularidade e idade, não adequação. Consulte por subcategoria exata com script; não abra o arquivo inteiro. Antes, confira (em `stack.base_de_vendors` e na referência de contexto) qual arquivo da base tem os campos preenchidos e quais colunas estão trocadas ou vazias: ordenar por um campo vazio produz um ranking falso.

## Como recomendar — a ordem que evita erro

1. **Nomeie o job, não a ferramenta.** "Precisamos de um CDP" quase sempre significa "não conseguimos unir dado de duas fontes".
2. **Cheque o que já existe no stack.** A ferramenta que resolve muitas vezes já está paga. Sobreposição é o custo invisível mais comum.
3. **Categoria antes de marca.** Fragmentada → escolha por integração e custo de saída; consolidada → por adequação de recurso.
4. **Integração é requisito, não bônus.** API documentada? webhook? conector nativo? template de automação (n8n, Make, Zapier) já existente? Ferramenta sem saída de dados é dívida.
5. **Quem opera.** Sem resposta clara para "quem mexe nisso toda semana", a recomendação é não comprar.
6. **Custo de saída.** Exportação, portabilidade, contrato. O barato de entrar costuma ser o caro de sair. Inclui mudança de dono do fornecedor (seção abaixo).
7. **Só então compare marcas** — com fonte datada.

Entregável: ferramenta · categoria · resolve qual job · integra com · custo estimado · quem opera · custo de saída · veredito. Termine sempre com **a opção de não comprar nada** avaliada explicitamente. Antes de sugerir ferramenta nova, pergunte se a lacuna é de ferramenta ou de operação.

## Risco de fornecedor: mudança de dono

Custo de saída também se mede quando o fornecedor muda de controle. Caso de referência público: uma gestora de aplicativos anunciou a compra de uma plataforma de e-mail marketing consolidada por bilhões de dólares em valor de empresa, com fechamento condicionado a aprovações regulatórias ([comunicado na SEC](https://www.sec.gov/Archives/edgar/data/0002004711/000200471126000026/bsp_ex99-1.htm)). O comunicado descreve o método pós-compra da compradora (reorganizar equipes, reformular tecnologia, redesenhar interfaces, reforçar monetização) e não fala de plano, preço nem dados.

Ao recomendar ou manter ferramenta, acrescente à linha do entregável:

- **Controle:** quem é o dono hoje, se há aquisição anunciada e o histórico do comprador com produtos comprados (preço, plano gratuito, interface, API).
- **Saída testada, não suposta:** exportar contatos, segmentos e histórico em formato aberto (CSV) e listar automações, formulários, integrações e domínios de envio que dependem da ferramenta.
- **Contrato e privacidade:** guardar plano e condições atuais; mudança de entidade contratada ou de termos de tratamento de dados reabre a análise (o controlador continua responsável pela base, pela lei de privacidade do mercado: ver [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md)).
- **Plano B estimado**, sem migrar antes de mudança concreta. Aquisição anunciada não é motivo para sair; é motivo para ter a saída pronta.

## Relatórios de mercado

Cite com ano; dado de mais de um ano se confirma antes de publicar. Tamanho e evolução do ecossistema, maturidade de operações, habilidades exigidas, adoção e abandono de recurso, reorganização de time — a lista do projeto está em `stack.relatorios_de_mercado`; se não houver, use os relatórios anuais públicos de landscape e de maturidade de operações e cite o ano.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| como consultar a base de vendors (script), os campos do contexto, o stack real a preencher e as lacunas conhecidas | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Documentar o processo que a ferramenta suporta | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) |
| Ligar duas ferramentas | [`automacoes-integracoes`](../automacoes-integracoes/SKILL.md) |
| Avaliar o dado que sai da ferramenta | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| Risco de acesso, contrato e dado pessoal | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |
| Rubrica de avaliação de fornecedor | skill externa de avaliação de vendor |
| Concorrência e categoria como mercado | [`pesquisa-de-mercado`](../pesquisa-de-mercado/SKILL.md) |
| Ferramenta de IA e escolha de modelo | [`ia-aplicada`](../ia-aplicada/SKILL.md) |
| A opção de não comprar | [`pensamento-critico`](../pensamento-critico/SKILL.md) |

## Guard-rails

Pesquisar, comparar e recomendar: livre. Contratar, assinar, instalar plugin ou conectar credencial de produção: pergunte uma vez antes. Não envie dado do acervo para ferramenta em avaliação.
