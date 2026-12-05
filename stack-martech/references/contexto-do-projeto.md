# Contexto do projeto — campos usados por `stack-martech`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Não grave credencial aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.segmento`, `mercado.modelo` | o que a categoria precisa fazer (B2B pede CRM e roteamento; varejo pede e-commerce e CDP leve) | SaaS B2B | recomendado |
| `mercado.moeda` | moeda do custo estimado | EUR | recomendado |
| `mercado.jurisdicao_privacidade` | exigência de contrato, localização de dado e transferência internacional do fornecedor | GDPR | recomendado |
| `canais.cms`, `canais.esp`, `canais.crm` | o que já existe (passo 2 da ordem de recomendação) | WordPress; Brevo; HubSpot | sim |
| `dados.analytics`, `dados.tag_manager` | camada de dados já instalada | GA4; GTM | sim |
| `operacao.automacao` | ferramenta de integração já em uso | n8n, Make, Zapier | recomendado |
| `stack.camadas` | desenho atual do stack, por camada, com quem opera | tabela abaixo | **sim** |
| `stack.lacunas_conhecidas` | o que falta (CRM, envio de e-mail, dashboard, autenticação de domínio) | "captura existe; envio não" | recomendado |
| `stack.orcamento_mensal` | teto de custo de ferramentas, para o veredito | 500 EUR/mês | recomendado |
| `stack.base_de_vendors` | caminho e colunas da base própria de fornecedores (censo/landscape), se houver | `dados/vendors.csv` | opcional |
| `stack.relatorios_de_mercado` | relatórios já coletados para sustentar afirmação de mercado, com ano | "State of Martech 2024" | opcional |
| `stack.templates_de_automacao` | acervo de templates de automação disponível (contagem por ferramenta) | "n8n: 1.800 templates" | opcional |

## Sem o campo

- Sem `stack.camadas`: monte a tabela abaixo **com o usuário, em perguntas curtas**, antes de recomendar; recomendar sem saber o que já existe é o erro nº 2 da ordem de recomendação.
- Sem `stack.orcamento_mensal`: o veredito sai com custo estimado, sem comparar com teto.
- Sem `stack.base_de_vendors`: use fontes públicas e datadas (landscape anual de martech, relatórios de analistas, páginas oficiais de preço), citando o ano.
- Sem `mercado.jurisdicao_privacidade`: pergunte onde estão os titulares antes de avaliar contrato e localização de dado.

## O stack real (preencha)

| Camada | Ferramenta | Quem opera | Observação (plano, vencimento, ativa/inativa) |
| --- | --- | --- | --- |
| Site / CMS | | | |
| Captura de lead (formulários, pop-ups) | | | |
| E-mail e automação de relacionamento | | | |
| CRM | | | |
| Dados (analytics, tag manager, warehouse, BI) | | | |
| Automação / integração | | | |
| Mídia paga | | | |
| Conteúdo e design | | | |
| Base de conhecimento e colaboração | | | |

Inclua os itens **instalados e inativos** (plugin pago parado é custo e superfície de ataque). Anote as lacunas conhecidas do próprio stack: ausência de CRM, captura sem envio, domínio sem autenticação de e-mail (SPF/DKIM/DMARC, ver `infra-web`), camada de dados sem painel servindo decisão semanal. Antes de sugerir ferramenta nova, considere se a lacuna é de ferramenta ou de operação.

## A base própria de vendors (se existir)

Uma base de fornecedores raspada de um landscape é **um censo, não um ranking**: número de avaliações mede popularidade e idade, não adequação. Ela responde "quem existe nessa categoria" e "a categoria é fragmentada ou consolidada". Antes de consultar:

1. **Confira quais colunas estão preenchidas e quais estão trocadas.** É comum a coluna "categoria" guardar país e a categoria real estar na "subcategoria"; é comum campos de popularidade ou receita virem vazios em uma das versões do arquivo. Ordenar por campo vazio produz ranking falso.
2. **Conte nomes únicos, não linhas**: bases raspadas repetem fornecedores.
3. Consulte por subcategoria exata e por script; não abra o arquivo inteiro na conversa:

```bash
VENDORS_CSV=caminho/vendors.csv python3 - <<'PY'
import csv, os
rows = list(csv.DictReader(open(os.environ['VENDORS_CSV'], encoding='utf-8', errors='replace')))
alvo = 'CRM'                                     # subcategoria exata (ajuste os nomes das colunas ao seu arquivo)
num = lambda v: int(v) if v.strip().isdigit() else 0
sel = [r for r in rows if r['Subcategoria'] == alvo]
sel.sort(key=lambda r: num(r['Avaliações']), reverse=True)
print(len(sel), 'fornecedores ·', sum(1 for r in sel if num(r['Avaliações'])), 'com avaliação')
for r in sel[:15]:
    print(r['Avaliações'], r['Nome'], r['Link'])
print('subcategorias:', sorted({r['Subcategoria'] for r in rows}))
PY
```

## Relatórios que sustentam afirmação de mercado

Cite com ano; dado de mais de um ano, confirme antes de publicar. Tipos úteis: tamanho e evolução do ecossistema (relatórios anuais de martech), para onde o martech vai (visões de analistas), maturidade de operações (pesquisas de Marketing Ops e RevOps), analytics no seu mercado (panoramas locais), habilidades exigidas do profissional, adoção e abandono de recurso, reorganização de times de marketing. Um mapa público anual de categorias do ecossistema de martech serve de referência de panorama.

## Templates de automação

Se o projeto tem acervo de templates de automação (por exemplo de n8n), a contagem por ferramenta (hubspot, pipedrive, mailchimp, wordpress etc.) mostra onde há integração pronta; ferramenta sem nó nativo pede conector HTTP e entra no custo de integração. Confira antes de recomendar.

## Guard-rails

Pesquisar, comparar e recomendar: livre. **Contratar, assinar, instalar plugin ou conectar credencial de produção: pergunte uma vez antes** (`operacao.regras_do_projeto`). Não envie dado do acervo para ferramenta em avaliação.
