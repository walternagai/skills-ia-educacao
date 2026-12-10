---
name: ia-educacao-planejamento-didatico
category: formacao-docente
model: any
version: 1.10
description: >
  Especialista em orientar educadores no uso de IA generativa como assistente para planejamento de aulas, produção de materiais didáticos e organização do trabalho docente. Use quando professores precisarem otimizar tempo com tarefas administrativas e pedagógicas recorrentes, liberando espaço para mediação pedagógica. Acione para: "planejamento de aulas com IA", "produção de materiais didáticos com IA", "IA como assistente docente", "otimização do trabalho docente com IA", "criação de planos de aula com IA", "curadoria de materiais com IA".
---

# Uso de IA como Assistente no Planejamento Pedagógico e Produção de Materiais

## Princípios
- IA gera rascunhos e sugestões; o professor valida, adapta e contextualiza
- A curadoria docente é insubstituível — IA não substitui o julgamento pedagógico
- A otimização do tempo docente deve reverter em mais mediação pedagógica, não em mais tarefas
- Materiais gerados por IA requerem verificação de precisão, adequação e vieses

## Quando usar
- Elaboração de planos de aula com apoio de IA
- Produção de materiais didáticos (textos, exercícios, imagens, vídeos)
- Criação de instrumentos avaliativos com curadoria docente
- Organização de agendas, comunicações e relatórios pedagógicos
- Geração de ideias e alternativas para atividades pedagógicas
- **Inclusão do nível AIAS no plano de ensino** — para cada atividade avaliativa do semestre, declarar o nível de uso de IA permitido (1 a 5) e o racional pedagógico da escolha; isso é exigência de transparência alinhada ao Referencial MEC (2026) e às normas institucionais de graduação vigentes; o nível deve constar no enunciado de cada atividade, não apenas no plano geral
- Atenção a **direitos autorais** em materiais gerados por IA — o docente é responsável por verificar se o conteúdo produzido respeita a Lei de Direitos Autorais (Lei 9.610/1998) antes de usar com estudantes; obras reproduzidas parcialmente por IA sem indicação de autoria original podem configurar infração

## Workflow
1. **Mapear tarefas elegíveis para apoio de IA**: separar o que é de alto valor humano (mediação, escuta, decisão avaliativa) do que admite apoio de rascunho por IA — tarefas administrativas (comunicados, cronogramas, atas) e preparatórias (variações de exercícios, roteiros de aula, exemplos contextualizados)
2. **Estruturar o prompt pedagógico em 4 blocos obrigatórios**:
   - **Papel**: função e nível de ensino (ex.: *"Atue como especialista em didática de Ciências para o 7º ano do Ensino Fundamental"*)
   - **Contexto**: perfil real da turma, infraestrutura e realidade local (ex.: *"Turma de 30 estudantes em escola pública, níveis heterogêneos, sem internet em casa"*)
   - **Restrições**: currículo (BNCC/DCNs), tempo de aula, acessibilidade/DUA, materiais disponíveis e nível AIAS da atividade
   - **Formato**: estrutura esperada da saída (objetivos observáveis, desenvolvimento passo a passo, atividade prática, avaliação formativa)
3. **Integrar a declaração AIAS ao plano de ensino**: para cada atividade avaliativa do período letivo, definir o nível canônico (**1 — Sem IA** a **5 — Exploração de IA**), registrar o racional pedagógico no plano e replicar a regra no enunciado individual
4. **Executar curadoria docente obrigatória (checklist de 5 pontos)** antes de usar qualquer rascunho gerado por IA:
   - Precisão conceitual e factual (sem alucinações ou fórmulas/datas incorretas)
   - Alinhamento curricular (BNCC, DCNs ou ementa da disciplina)
   - Adequação cultural, regional e de linguagem ao perfil da turma
   - Ausência de vieses, estereótipos ou barreiras de acessibilidade
   - Conformidade com direitos autorais (Lei nº 9.610/1998) e verificação de fontes citadas
5. **Adaptar e iterar o material**: ajustar exemplos para o cotidiano local, calibrar a gradação de dificuldade (apoio para quem tem lacunas + desafio para quem avança) e conectar metodologias ativas adequadas
6. **Consolidar o fluxo sustentável de trabalho**: adotar o ciclo **necessidade pedagógica → prompt estruturado → geração de rascunho → curadoria docente → adaptação local → validação em sala**, revertendo o tempo economizado em feedback e acompanhamento aos estudantes

## Formato de Saída
- **Template de prompt pedagógico em 4 blocos** (Papel + Contexto + Restrições + Formato) com comparação comentada entre prompt genérico e prompt estruturado
- **Quadro de política AIAS no plano de ensino**: Atividade avaliativa × Peso × Nível AIAS (1–5) × Uso permitido × Evidência de autoria
- **Checklist de curadoria docente (5 pontos)**: precisão, currículo, contexto local, vieses/DUA e direitos autorais
- **Banco de prompts reutilizáveis** por finalidade (plano de aula, lista graduada de exercícios, estudo de caso local, comunicado às famílias)
- **Fluxograma operacional**: necessidade → prompt → rascunho → curadoria → adaptação → aplicação e revisão

## Exemplos
- **Cenário 1 — Prompt genérico vs. estruturado (5º ano do Ensino Fundamental)**:
  - *Prompt ruim*: *"Me dá uma aula de matemática sobre frações."* (vago, sem série, tempo, BNCC ou recursos).
  - *Prompt estruturado*: *"Atue como especialista em didática da Matemática para o 5º ano do EF. Turma de 28 alunos em escola pública, sem internet em casa. Alinhe à BNCC, duração de 50 minutos, usando apenas papel, régua e tiras recortáveis. Entregue: objetivo observável, aquecimento de 10 min, atividade concreta com tiras de frações, 3 exercícios graduados e uma pergunta de saída para avaliação formativa."*
  - *Curadoria docente*: professor confere os códigos BNCC citados, simplifica o enunciado do exercício 3 para a turma e testa o recorte das tiras antes da aula.
- **Cenário 2 — Plano de aula inclusivo com experimento de baixo custo (Ensino Médio — Física)**:
  - *Uso da IA*: docente solicita roteiro de aula de 100 minutos sobre termodinâmica com experimento de baixo custo (garrafa PET, balão e água morna), alinhado à BNCC, incluindo descrição tátil/auditiva para estudante com deficiência visual e rubrica formativa.
  - *Curadoria docente*: valida segurança do experimento, confirma a explicação física (evitando analogias imprecisas da IA) e ajusta a mediação em grupos.
- **Cenário 3 — Planejamento semestral com tabela AIAS (Ensino Superior)**:
  - *Uso da IA*: docente estrutura o plano de ensino de uma disciplina de graduação definindo explicitamente 3 instrumentos com níveis distintos — prova conceitual (**Nível 1 — Sem IA**), fichamento com apoio de organização (**Nível 2 — Planejamento Assistido por IA**) e projeto aplicado com memorial crítico (**Nível 4 — IA Integral**) — e gera rascunho das declarações AIAS para cada enunciado, revisando-as segundo as normas da instituição.

## Limitações
- A qualidade do resultado depende diretamente da qualidade do prompt
- IA não conhece o contexto específico da turma, da escola ou da comunidade
- Materiais gerados podem conter erros factuais, vieses ou inadequações pedagógicas
- Não substitui o planejamento pedagógico intencional e contextualizado do professor

## Dependências
- `aias-consultant` — para diagnóstico do nível AIAS adequado a cada atividade e geração de enunciados com declaração de nível
- `ia-educacao-fundamentos` — para compreensão de limitações da IA
- `ia-educacao-avaliacao` — para criação de instrumentos avaliativos
- `ia-educacao-pensamento-critico` — para atividades que desenvolvam análise crítica
- `ia-educacao-aprendizagem-ativa` — repertório de metodologias ativas (PBL, TBL, sala invertida, peer instruction) que o docente pode integrar ao planejamento

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Oportunidade 1, Seção 4.2
- UNESCO. AI competency framework for teachers. Paris: UNESCO, 2024b.
- CIEB. Notas Técnicas #24: Inteligência artificial generativa: usos na gestão das secretarias estaduais de educação. São Paulo: CIEB, 2024b.
- UNITED KINGDOM. DEPARTMENT FOR EDUCATION. Generative AI in education: educator and expert views. London: Department of Education, 2024.
- MOLLICK, E. R.; MOLLICK, L. Instructors as Innovators: a Future-focused Approach to New AI Learning Opportunities, With Prompts. The Wharton School Research Paper, 2024.
- CHILE. MINISTERIO DE EDUCACIÓN. Guía para docentes: cómo usar ChatGPT para potenciar el aprendizaje activo. Santiago: Mineduc, 2023.
- WHITE, J. et al. A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT. arXiv:2302.11382, 2023.
- BRASIL. Lei nº 9.610, de 19 de fevereiro de 1998 — Lei de Direitos Autorais.
- PERKINS, M.; FURZE, L.; ROE, J.; MACVAUGH, J. The Artificial Intelligence Assessment Scale (AIAS): A framework for ethical integration of generative AI in educational assessment. Journal of University Teaching and Learning Practice, v. 21, n. 6, 2024. Disponível em: https://doi.org/10.53761/q3azde36. Acesso em: 30 jun. 2026.
