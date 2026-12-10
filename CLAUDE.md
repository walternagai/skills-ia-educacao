# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Sobre o repositório

Este repositório é um **acervo documental e de skills** para orientar a integração responsável de Inteligência Artificial na Educação, alinhado ao Referencial do MEC (2026).

Não há aplicação de software, mas há verificação automatizada e compilação documental:

- **Manual AvalIA** (`manual/`) — manual em LaTeX (`main.tex`, capítulos `capN-*.tex`, `referencias.bib` e PDF compilado `manual/main.pdf`, build via `make -C manual` ou `manual/compilar.sh`)
- **Skills** (`skills/*/SKILL.md`) — skills temáticas em formato YAML+Markdown para uso em CLIs de IA (a contagem cresce; confira com `ls skills | wc -l`, não confie em números fixos neste documento)
- **Agentes** (`agents/*.md` e cópia sincronizada em `.opencode/agents/*.md`) — 6 subagentes especializados para OpenCode que compõem fluxos a partir de múltiplas skills (ex.: `construtor-de-avaliacoes.md`, `planejador-pedagogico.md`, `artesao-de-skills.md`)
- **Auditoria e gates** (`audit.sh` e `.kata/config.yaml`) — `./audit.sh` valida integridade do acervo; `.kata/config.yaml` define os gates reais do ciclo kata (`lint`, `test` do manual e `coverage: 100%` de skills catalogadas em `manual/*.tex`)
- **Scripts de instalação e diagnóstico** (`install-skills.sh`, `uninstall-skills.sh`, `doctor-skills.sh`, `info-skills.sh` e equivalentes Windows `*.bat`)
- **PDFs normativos** (`raw-pdfs/`, no `.gitignore`) — Referencial MEC para IA na Educação, artigos acadêmicos sobre AIAS

## Arquitetura dos documentos

### Skills (`skills/*/SKILL.md`)

Cada skill tem frontmatter YAML (`name`, `category`, `model`, `version`, `description`) seguido de seções Markdown fixas:
- **Princípios** — posicionamento ético-pedagógico
- **Quando usar** — gatilhos de acionamento
- **Workflow** — passos numerados de raciocínio
- **Formato de Saída** — tipos de artefatos que a skill produz
- **Exemplos** — cenários concretos
- **Limitações** — o que a skill não cobre
- **Dependências** — referências a outras skills por slug (ex: `ia-educacao-etica`)
- **Referências** — bibliografias em formato ABNT

### Categorias de skills

| Categoria | Skills |
|-----------|--------|
| `niveis-ensino` | infantil, basica, ensino-medio, profissional-tecnologica, superior |
| `formacao-docente` | fundamentos, formacao-inicial-docente, planejamento-didatico, planejamento-reverso, aprendizagem-ativa, pensamento-critico, bloom, metacognicao, pbl, sala-invertida, simulacao, estudo-de-caso, peer-instruction, tbl, aprendizagem-servico, debate, facilitacao, interdisciplinaridade |
| `etica-governanca` | etica, governanca-dados, supervisao-humana, transparencia-explicabilidade, vieses, impacto-algoritmico, seguranca-digital, integridade-academica |
| `inclusao-equidade` | acessibilidade-inclusao, dua, equidade-digital, letramento-dados, permanencia |
| `ferramentas-praticas` | avaliacao, avaliacao-competencia, avaliacao-diagnostica, avaliacao-grupo, avaliacao-oral, avaliacao-projeto, autoavaliacao, banco-questoes, mcq, portfolio, rubrica, feedback, rascunho, verificacao, personalizacao, sti, ia-desplugada, sandbox, gestao, ecossistema-inovacao, contratacao, design-problema, pesquisa, escrita, visualizacao-dados (+ `aias-consultant`, ver exceção de nomenclatura abaixo) |

A tabela de categorias acima pode ficar desatualizada conforme skills são adicionadas — para a contagem real, use os comandos de auditoria abaixo.

## Uso das skills no Claude Code e em outros CLIs

As skills deste repositório são multiplataforma e podem ser instaladas pelos scripts oficiais (Linux/macOS `*.sh` ou Windows `*.bat`):

```bash
# Instalar no Claude Code (ou use --all para todos os CLIs suportados)
./install-skills.sh --claude

# Simular sem copiar (sempre informe um destino)
./install-skills.sh --all --dry-run

# Verificar pré-requisitos e estado da instalação
./doctor-skills.sh --all
./info-skills.sh
```

Alternativamente, no Claude Code também é possível instalar uma skill avulsa com `npx skills add ./skills/<slug>`. Para listar as skills instaladas: `/skills` dentro do Claude Code.  
Cada skill é invocada pelo usuário com `/ia-educacao-<sufixo>` (ex: `/ia-educacao-avaliacao`), com uma exceção: a skill `aias-consultant` é invocada como `/aias-consultant` (sem o prefixo `ia-educacao-`). Ela pertence à categoria `ferramentas-praticas` mas aparece destacada por ser a única do repositório fora do padrão de nomenclatura.

O campo `name` no frontmatter da skill é o identificador canônico — é esse valor que deve ser usado em `Dependências` de outras skills.

## Verificação de integridade

Rode `./audit.sh` após qualquer mudança em skills, agentes ou `README.md` (cobre frontmatter, 8 seções na ordem canônica, `model: any`, dependências internas, órfãs, quebradas, nomes canônicos AIAS, cobertura AIAS, `README.md` completo e sincronia `agents/` ↔ `.opencode/agents/`):

```bash
./audit.sh          # relatório completo
./audit.sh --quiet  # apenas falhas e exit code 0/1
```

Comandos complementares (não cobertos diretamente pelo `audit.sh`):

```bash
# Distribuição real de categorias
grep -r "^category:" skills/*/SKILL.md | sed 's|.*category: ||' | sort | uniq -c | sort -rn

# Skills mais referenciadas (hubs do grafo)
awk '/^## Dependências/{flag=1; next} /^## /{flag=0} flag' skills/*/SKILL.md | grep "^\- \`" | grep -oP "(?<=\`)[^\`]+(?=\`)" | sort | uniq -c | sort -rn | head -15
```

Consulte `.kata/config.yaml` para os três gates completos de verificação (`lint`, compilação do `manual/` e cobertura 100% das skills em `manual/*.tex`).

## A Escala AIAS e seus 5 níveis

A escala **AIAS (AI Assessment Scale)** — baseada no trabalho de Perkins, Furze, Roe e MacVaugh (2024, 2025) — classifica o nível de uso de IA em avaliações acadêmicas. A escala é **não hierárquica** (nenhum nível é superior a outro) e **cumulativa** (níveis superiores permitem usos dos inferiores, salvo indicação contrária):

| Nível | Nome canônico | IA permitida | Produto final |
|-------|---------------|-------------|---------------|
| 1 | Sem IA | Nenhuma | Totalmente do estudante |
| 2 | Planejamento Assistido por IA | Ideação e estruturação | Do estudante; IA apenas no processo |
| 3 | Colaboração com IA | Elaboração e refinamento | Do estudante com auxílio de IA |
| 4 | IA Integral | Uso estratégico e abrangente | Dirigido pelo estudante com IA |
| 5 | Exploração de IA | Co-criação e inovação | Co-criação dirigida pelo estudante; responsabilidade pelo resultado permanece humana |

Qualquer referência a esses níveis no repositório usa exatamente esses nomes e números — inclusive nos campos `Workflow` e `Formato de Saída` das skills.

**Nota sobre "co-criação"**: no Nível 5, o termo descreve o processo pedagógico de explorar fronteiras com a IA — não confere autoria ou coautoria à ferramenta. As normas institucionais (ex.: Guia de referência para uso de IAG da UNIFEI) vedam indicar a ferramenta como autora ou coautora de trabalhos acadêmicos; a contribuição intelectual e a responsabilidade final são humanas.

## Convenções de edição

- Idioma: **Português do Brasil** em todos os documentos
- Referências bibliográficas: formato **ABNT**
- A escala AIAS tem 5 níveis fixos com os nomes canônicos da tabela acima; não adicionar, remover ou renomear níveis sem revisar todas as skills que os referenciam
- Skills novas devem seguir a estrutura de frontmatter e seções das existentes; o slug em `Dependências` deve corresponder exatamente ao campo `name` da skill referenciada
- A seção `Dependências` de cada skill deve referenciar **somente skills existentes dentro de `skills/`** deste repositório — nunca skills instaladas localmente no ambiente do usuário (ex: `bloom-taxonomy-educator`, `backward-design-stem`, `dua-educator`)
- O campo `name` (slug) das skills deve estar em **Português do Brasil**, ser curto e significativo (ex: `ia-educacao-rascunho`, não `ia-educacao-chain-of-draft`); a descrição no frontmatter e todo o conteúdo interno da skill também devem estar em **Português do Brasil**
- Ao editar uma skill existente, incremente o campo `version` no frontmatter (ex: `1.2` → `1.3`)
- O diretório `raw-pdfs/` está no `.gitignore` — os PDFs normativos não são versionados e precisam ser obtidos diretamente das fontes institucionais
- Ao editar um subagente em `agents/`, espelhe a alteração em `.opencode/agents/` (`audit.sh` exige identidade entre ambos)
- Ao adicionar uma nova skill, catalogá-la no `README.md` e em `manual/*.tex` (gate `coverage: 100%` em `.kata/config.yaml`)
- `CHANGELOG.md` (formato Keep a Changelog) deve ser atualizado a cada mudança relevante em skills, agentes ou estrutura do repositório
- Ao criar uma skill nova, siga o template e o checklist de `CONTRIBUTING.md`
