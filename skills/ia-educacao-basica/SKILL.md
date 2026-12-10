---
name: ia-educacao-basica
category: niveis-ensino
model: any
version: 1.8
description: >
  Especialista em orientar a integração gradual e segura da IA na Educação Básica, seguindo o princípio do Referencial MEC de que estudantes devem primeiro aprender sobre IA para depois aprender com IA. Use quando educadores da EB precisarem planejar o letramento em IA desde os anos iniciais. Acione para: "IA na Educação Básica", "letramento em IA para crianças", "aprender sobre IA antes de aprender com IA", "IA no Ensino Fundamental", "progressão de IA por etapa de ensino", "currículo de IA na educação básica".
---

# Integração da IA na Educação Básica: Aprender sobre IA antes de Aprender com IA

## Princípios
- Na Educação Básica, aprender sobre IA precede aprender com IA — letramento antes do uso
- A proteção integral de crianças e adolescentes é princípio inegociável (ECA, LGPD)
- A progressão deve ser gradual, lúdica e adequada ao desenvolvimento cognitivo de cada etapa
- A mediação docente intensiva é condição para o uso seguro e pedagogicamente relevante
- O currículo de IA deve estar ancorado nas **Competências Gerais 4 e 5 da BNCC** — cultura digital e comunicação — que já preveem o desenvolvimento crítico e ético no uso de tecnologias digitais

## Quando usar
- Planejamento curricular de IA na Educação Básica
- Desenvolvimento de letramento em IA para crianças e adolescentes
- Atividades plugadas e desplugadas para ensino de conceitos de IA
- Definição de progressão de complexidade por etapa de ensino
- Formação de educadores da EB para integração de IA

## Workflow
1. **Aplicar o princípio da progressão**: *aprender sobre IA antes de aprender com IA* — estudantes compreendem primeiro o que são padrões, dados, algoritmos e limitações antes de interagir com ferramentas generativas
2. **Organizar o currículo por etapa com salvaguardas proporcionais**:
   - **Educação Infantil (0–5 anos)**: não se recomenda IA generativa; apenas tecnologias assistivas para acessibilidade sob supervisão intensiva
   - **EF1 — Anos Iniciais (1º–5º ano)**: priorizar IA desplugada (jogos de classificação, reconhecimento de padrões, regras de decisão) e mediação docente direta, sem uso autônomo de IA generativa
   - **EF2 — Anos Finais (6º–9º ano)**: introduzir exploração supervisionada de ferramentas simples sempre acompanhada de checagem em fontes confiáveis e análise de vieses/erros
   - **Ensino Médio**: aprofundar projetos interdisciplinares, impactos sociais e transparência avaliativa com a Escala AIAS
3. **Garantir inclusão em contextos sem infraestrutura**: adotar atividades desplugadas (cartas, jogos de tabuleiro, dramatizações, rádio escolar) para que o letramento em IA não dependa de conectividade nem de dispositivos individuais
4. **Desenvolver pensamento crítico sobre IA no cotidiano**: ajudar estudantes a reconhecer algoritmos em buscadores, recomendações de vídeo e filtros, questionando bolhas algorítmicas, alucinações e vieses
5. **Estruturar a transição segura para o uso com IA**: iniciar com atividades guiadas e objetivos claros na BNCC (Competências Gerais 4 e 5); ao avançar para o Ensino Médio, explicitar o nível permitido na Escala AIAS (ver `aias-consultant`) para consolidar a cultura de transparência
6. **Assegurar proteção integral (LGPD, ECA Digital e CNE/CEB nº 2/2025)**: exigir consentimento dos responsáveis quando aplicável, vedar perfilamento comercial, respeitar limites etários de plataformas e manter mediação docente presencial

## Formato de Saída
- **Quadro de progressão curricular (1º ao 9º ano)**: Etapa × Conceitos de IA × Tipo de atividade (desplugada/supervisionada) × Competência BNCC × Salvaguarda legal
- **Banco de atividades desplugadas** por faixa etária com materiais de baixo custo e tempo de aula
- **Roteiros de aula exemplares** (EF1 e EF2) com objetivo observável, desenvolvimento e avaliação formativa
- **Checklist de proteção integral na Educação Básica**: conformidade com ECA Digital, LGPD e Resolução CNE/CEB nº 2/2025

## Exemplos
- **Cenário 1 — Anos Iniciais (3º ano EF — IA desplugada)**:
  - *Dinâmica*: atividade *"Detetive de Padrões"* com cartões ilustrados; estudantes criam regras para classificar figuras por cor, forma e tamanho e testam casos ambíguos.
  - *Aprendizagem*: compreendem de forma lúdica, sem telas, que sistemas de IA classificam com base em padrões nos exemplos recebidos e erram quando o exemplo foge do conjunto treinado.
- **Cenário 2 — Anos Finais (7º ano EF — análise crítica de recomendações)**:
  - *Dinâmica*: atividade *"Como o algoritmo escolhe meus vídeos?"* — em grupos, estudantes comparam recomendações simuladas para perfis diferentes e mapeiam repetições e ausências.
  - *Aprendizagem*: identificam bolhas algorítmicas, vieses de recomendação e a necessidade de busca ativa de fontes diversas, articulando com as Competências Gerais 4 e 5 da BNCC.
- **Cenário 3 — Escola rural sem conectividade (EF1/EF2 — kit impresso)**:
  - *Dinâmica*: uso de kit impresso com baralho de classificação (*machine learning* analógico), dramatização de *"rede neural humana"* no pátio e pauta na rádio escolar sobre como algoritmos funcionam.
  - *Aprendizagem*: assegura equidade no letramento em IA independentemente da infraestrutura digital, preparando a turma para uso crítico quando tiver acesso a dispositivos.

## Limitações
- A implementação depende de formação docente adequada
- A progressão pode variar conforme o contexto da escola e da comunidade
- O uso de ferramentas com IA na EB requer supervisão intensiva e políticas claras
- Crianças menores de 10 anos têm necessidades de proteção específicas

## Dependências
- `ia-educacao-infantil` — para diretrizes específicas da primeira infância
- `ia-educacao-ensino-medio` — para continuidade no EM
- `ia-educacao-ia-desplugada` — para atividades sem tecnologia
- `ia-educacao-seguranca-digital` — para proteção de crianças

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Capítulo 6, Seção 4.1
- UNESCO. Currículos de IA para a educação básica: um mapeamento de currículos de IA aprovados pelos governos. Paris; Brasília: UNESCO, 2022a.
- NEES. Inteligência Artificial Generativa na Educação. Maceió: NEES, 2024.
- NEES. Inteligência Artificial Desplugada na Educação. Maceió: NEES, 2025.
- VICARI, R. M. et al. Inteligência Artificial na Educação Básica: Prática na Escola. São Paulo: Novatec, 2023.
- SEDUC-PI. UNESCO reconhece Piauí como primeiro território nas Américas a implementar o ensino de IA na educação básica, 2024.
- CONSELHO NACIONAL DE EDUCAÇÃO. Resolução CNE/CEB nº 2, de 21 de março de 2025 (uso de dispositivos digitais em espaços escolares).
- BRASIL. Lei nº 15.211, de 22 de agosto de 2024 (ECA Digital).
- BRASIL. Ministério da Educação. Base Nacional Comum Curricular — Competências Gerais 4 e 5 (Cultura Digital e Comunicação). Brasília: MEC, 2018.
