# stack-martech

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Dados e operação**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Fundamentos de MarTech: categorias e verticais, arquitetura de stack, escolha e troca de ferramenta na ordem que evita erro (job → o que já existe → categoria → integração → quem opera → custo de saída → marca), avaliação de vendor com fonte datada, sobreposição e custo de stack, o lugar de CDP, CRM, CMS, automação e BI. Usa base de vendors.

**Quando usar.** Use para "que ferramenta usar para", "vale trocar o X", "monta o stack", "landscape", "avaliar fornecedor", "build vs buy", "duas ferramentas para a mesma coisa", "quanto custa esse stack".

**Quando não usar.** NÃO use para operar ferramenta já escolhida (`site-wordpress`, `automacoes-integracoes`), RFP e contrato (`vendor-evaluation`) nem o artigo (`redacao-editorial`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Liste as ferramentas que você já usa, o que cada uma custa e quem as opera.
2. Peça a avaliação de uma troca ou de uma lacuna, informando o trabalho a resolver.
3. Siga a ordem da skill: trabalho, o que já existe, categoria, integração, dono; decida só no fim.

## Exemplo

**Pedido ao agente:**

> Um SaaS B2B em Bogotá quer comprar uma plataforma de automação de marketing, mas já paga CRM e e-mail.

**O que você recebe:**

Mapa da stack por camada, verificação de que o CRM atual já cobre o job, categoria necessária se não cobrir, critérios de integração e custo total (licença, implantação, operador), e uma recomendação de manter, ativar recurso existente ou trocar, com o que falta saber.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.tag_manager` | ex.: Google Tag Manager, server-side |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `stack.camadas` | ver `references/contexto-do-projeto.md` da skill |
| `stack.lacunas_conhecidas` | ver `references/contexto-do-projeto.md` da skill |
| `stack.orcamento_mensal` | ver `references/contexto-do-projeto.md` da skill |
| `stack.base_de_vendors` | ver `references/contexto-do-projeto.md` da skill |
| `stack.relatorios_de_mercado` | ver `references/contexto-do-projeto.md` da skill |
| `stack.templates_de_automacao` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `VENDORS_CSV` | não | não | CSV da base de fornecedores (exemplo no script de consulta do contexto) | só se o projeto tiver base própria Ex.: `dados/vendors.csv`. |

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-stack-martech
cd skill-stack-martech
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `stack-martech` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`ia-aplicada`](https://github.com/clubmartech/skill-ia-aplicada)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
