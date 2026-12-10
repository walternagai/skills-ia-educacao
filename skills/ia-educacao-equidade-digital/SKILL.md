---
name: ia-educacao-equidade-digital
category: inclusao-equidade
model: any
version: 1.12
description: >
  Especialista em orientar políticas e práticas para enfrentar as desigualdades digitais que condicionam o acesso e uso de IA na educação brasileira. Use quando gestores públicos e educadores precisarem garantir que a adoção de IA não amplie assimetrias existentes. Acione para: "desigualdade digital e IA", "inclusão digital na educação", "exclusão digital e IA", "equidade no acesso à IA educacional", "infraestrutura para IA nas escolas", "IA desplugada para equidade", "disparidades regionais e IA na educação".
---

# Enfrentamento das Desigualdades de Acesso, Infraestrutura e Uso de IA

## Princípios
- A adoção de IA não pode ampliar desigualdades educacionais existentes
- O acesso equitativo à infraestrutura digital é condição prévia para a integração de IA
- A exclusão digital é multidimensional: conectividade, dispositivos, letramento, suporte
- Políticas de IA devem priorizar grupos em situação de maior vulnerabilidade

## Quando usar
- Planejamento de políticas de inclusão digital para IA educacional
- Diagnóstico de desigualdades de acesso em redes de ensino
- Estratégias para contextos com infraestrutura limitada
- Garantia de equidade na distribuição de benefícios da IA
- Avaliação de impacto de políticas de IA sobre desigualdades

## Workflow
1. **Diagnosticar desigualdades** multidimensionais: conectividade (qualidade, velocidade, estabilidade), dispositivos (quantidade por aluno, manutenção), letramento digital (competências de estudantes e educadores), suporte institucional (técnico e pedagógico)
2. **Mapear disparidades regionais**: urbano/rural, Norte/Nordeste/Centro-Oeste/Sudeste/Sul, classes socioeconômicas, redes pública/privada, comunidades tradicionais
3. **Planejar intervenções articuladas**: ampliação de conectividade (Estratégia Nacional de Escolas Conectadas), provisão de dispositivos, formação de educadores, suporte técnico contínuo
4. **Adotar IA desplugada** para contextos sem infraestrutura digital — atividades analógicas que ensinam conceitos de IA sem necessidade de tecnologia
5. **Considerar equidade de acesso por nível AIAS**: os Níveis 4 (IA Integral) e 5 (Exploração de IA) da escala AIAS pressupõem acesso a ferramentas de IA generativa
   - Quando uma avaliação exige uso de IA, a instituição deve garantir acesso igualitário (licenças institucionais, laboratórios, modelos de código aberto)
   - Avaliar alternativas que permaneçam válidas independentemente do nível de acesso a modelos premium
   - Recomenda-se que o docente forneça acesso institucional sempre que possível ao adotar o Nível 4
6. **Priorizar grupos vulnerabilizados** na distribuição de benefícios — escolas rurais, comunidades indígenas e quilombolas, periferias, estudantes com deficiência
   - Para comunidades indígenas e quilombolas, considerar especificidades de língua (materiais em línguas maternas), territorialidade e risco de **colonialismo epistêmico digital** (imposição de visões de mundo estrangeiras via conteúdo de IA)
   - Articular com políticas de Educação Escolar Indígena (Resolução CNE/CEB nº 3/1999) e Educação Escolar Quilombola (Resolução CNE/CEB nº 8/2012)
7. **Monitorar equidade**: indicadores de acesso, uso e impacto desagregados por grupo — verificar se a IA está reduzindo ou ampliando desigualdades

## Formato de Saída
- **Matriz de diagnóstico multidimensional de exclusão digital**: Conectividade × Dispositivos × Letramento docente/discente × Suporte técnico × Prioridade de intervenção
- **Painel de indicadores de equidade desagregados**: acesso, frequência de uso e impacto pedagógico por região, zona (urbana/rural), renda e deficiência
- **Protocolo de equidade para avaliações nos Níveis 4 (IA Integral) e 5 (Exploração de IA) da Escala AIAS**: requisitos de acesso institucional (laboratórios, licenças, modelos abertos) e alternativas pedagógicas equivalentes
- **Plano escalonado de inclusão digital**: ações imediatas (IA desplugada + formação) articuladas a metas estruturais (conectividade + dispositivos)

## Exemplos
- **Cenário 1 — Rede municipal com 40% das escolas sem conectividade estável**:
  - *Diagnóstico*: disparidade forte entre sede urbana e escolas rurais.
  - *Plano em fases*: (a) priorizar escolas rurais na Estratégia Nacional de Escolas Conectadas; (b) implantar imediatamente cadernos de IA desplugada nas unidades sem internet; (c) formar docentes nas duas modalidades para evitar exclusão curricular.
- **Cenário 2 — Educação Escolar Indígena com internet limitada e risco de apagamento linguístico**:
  - *Diagnóstico*: ferramentas comerciais operam quase exclusivamente em português/inglês e reproduzem referências urbanas.
  - *Plano*: co-construir atividades de IA desplugada com lideranças e professores indígenas na língua materna (Resolução CNE/CEB nº 3/1999) e avaliar criticamente qualquer ferramenta online quanto a colonialismo epistêmico.
- **Cenário 3 — Equidade em disciplina universitária com avaliação em Nível 4 (IA Integral)**:
  - *Diagnóstico*: parte da turma possui assinatura de modelos pagos enquanto outros dependem apenas de planos gratuitos limitados ou celular.
  - *Solução*: instituição disponibiliza laboratório/acesso comum ou modelos abertos equivalentes, e o docente desenha a rubrica focada em validação crítica e justificativa metodológica (não na sofisticação bruta do modelo pago).

## Limitações
- A superação das desigualdades digitais é processo de longo prazo que transcende a política de IA
- A infraestrutura depende de investimentos federativos articulados
- O letramento digital requer formação continuada e não se resolve com cursos pontuais

## Dependências
- `ia-educacao-ia-desplugada` — para alternativa sem infraestrutura
- `ia-educacao-basica` — para integração na EB considerando desigualdades
- `ia-educacao-gestao` — para planejamento de políticas
- `ia-educacao-vieses` — para evitar que a IA amplie desigualdades

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Desafio 7, Seção 5.2.1
- CGI.BR. TIC Educação 2023: Pesquisa sobre o uso das tecnologias de informação e comunicação nas escolas brasileiras. São Paulo: NIC.br, 2024.
- CGI.BR. TIC Domicílios 2024: Pesquisa sobre o uso das tecnologias de informação e comunicação nos domicílios brasileiros. São Paulo: NIC.br, 2025.
- ALMEIDA, A. P. et al. Carta de Recomendação para o Uso da Inteligência Artificial na Educação: Desafios e Potencialidades. São Paulo: Nelpa, 2025.
- BRASIL. Ministério da Educação. Estratégia Nacional de Escolas Conectadas. Brasília: MEC, 2023.
- BRASIL. Lei nº 15.211, de 22 de agosto de 2024 (ECA Digital).
- CNE. Resolução CNE/CEB nº 3, de 10 de novembro de 1999 — Educação Escolar Indígena.
- CNE. Resolução CNE/CEB nº 8, de 20 de novembro de 2012 — Educação Escolar Quilombola.
- CHOI, J. H. et al. Are LLMs Useful in the Poorest Schools? TheTeacher.AI in Sierra Leone. arXiv:2310.02982, 2024.
- NEES. Inteligência Artificial Desplugada na Educação. Maceió: NEES, 2025.
- UNESCO. Global education monitoring report 2023: technology in education: a tool on whose terms? Paris: UNESCO, 2023.
- PERKINS, M.; FURZE, L.; ROE, J.; MACVAUGH, J. The Artificial Intelligence Assessment Scale (AIAS): A framework for ethical integration of generative AI in educational assessment. Journal of University Teaching and Learning Practice, v. 21, n. 6, 2024. Disponível em: https://doi.org/10.53761/q3azde36. Acesso em: 30 jun. 2026.
