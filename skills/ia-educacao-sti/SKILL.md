---
name: ia-educacao-sti
category: ferramentas-praticas
model: any
version: 1.10
description: >
  Especialista em orientar educadores no uso pedagógico de Sistemas Tutoriais Inteligentes (STIs) em sala de aula. Use quando professores precisarem compreender como STIs funcionam, como integrá-los à prática docente e como interpretar dados gerados para planejar intervenções. Acione para: "sistemas tutoriais inteligentes", "STIs na educação", "tutores inteligentes com IA", "plataformas adaptativas de aprendizagem", "dados de STIs para intervenção pedagógica", "feedback em tempo real com IA".
---

# Utilização Pedagógica de Sistemas Tutoriais Inteligentes

## Princípios
- STIs são ferramentas de apoio, não substitutos da mediação docente
- A qualidade do STI depende da qualidade dos modelos pedagógico, de domínio e do estudante
- Dados gerados por STIs devem subsidiar, não substituir, o julgamento pedagógico do professor
- O acesso equitativo a STIs é condição para não ampliar desigualdades

## Quando usar
- Implementação de STIs em disciplinas específicas (matemática, ciências, linguagens)
- Interpretação de relatórios e dados gerados por STIs
- Planejamento de intervenções pedagógicas baseadas em dados de STIs
- Avaliação crítica da qualidade e dos vieses de STIs
- Integração de STIs ao planejamento pedagógico regular

## Workflow
1. **Explicar arquitetura** de STIs: modelo pedagógico (estratégias de ensino), modelo de domínio (conteúdo estruturado), modelo do estudante (conhecimento, lacunas, perfil cognitivo)
2. **Demonstrar funcionalidades**: feedback corretivo em tempo real, diagnóstico de lacunas de aprendizagem, recomendação de recursos adaptados, sequenciamento dinâmico de conteúdos
3. **Orientar integração**: STI como complemento à instrução direta e à interação humana — não substitui a explicação do professor, a discussão em grupo ou o acompanhamento individualizado
4. **Ensinar a ler dados gerados pelo STI**: interpretar relatórios de progresso, identificar padrões de erro sistemático (ex.: estudante travado num mesmo nó de conhecimento por mais de 3 sessões), reconhecer áreas de atenção, diferenciar dificuldade pontual de lacuna estrutural; usar o dashboard como ponto de partida para intervenção presencial — não como substituto do conhecimento que o professor tem sobre cada estudante
5. **Alinhar uso do STI à Escala AIAS**: quando o STI gera evidências que compõem formalmente a avaliação (notas, relatórios de domínio), o docente deve declarar o Nível 4 (IA Integral) no enunciado da atividade — a plataforma adaptativa é a ferramenta de IA utilizada; quando o STI é apenas suporte ao estudo e a avaliação final ocorre sem IA, declarar Nível 1 na avaliação e esclarecer que o uso do STI durante os estudos não viola o nível da avaliação
6. **Discutir limitações**: domínio restrito de conhecimento, vieses nos dados de treinamento, necessidade de curadoria docente, impossibilidade de avaliar aspectos socioemocionais
7. **Alertar sobre equidade**: acesso desigual a dispositivos e conectividade pode ampliar disparidades se não houver políticas compensatórias

## Formato de Saída
- **Guia de leitura de relatórios de STI**: como distinguir erro pontual, padrão sistemático de turma e bloqueio individual (> 3 sessões no mesmo nó de conhecimento)
- **Protocolo de integração em 3 momentos (Antes–Durante–Depois)**: alinhamento curricular prévio → mediação ativa durante o uso → aula de síntese e intervenção pós-relatório
- **Checklist de avaliação crítica de STIs**: qualidade do modelo de domínio, transparência das recomendações, vieses, proteção de dados e acessibilidade
- **Matriz de decisão pedagógica**: quando usar STI (habilidades estruturadas e prática graduada) × quando usar outras estratégias (argumentação, criatividade, trabalho colaborativo)

## Exemplos
- **Cenário 1 — Erro sistemático coletivo em Matemática (intervenção de turma)**:
  - *Leitura do relatório*: STI aponta que 60% da turma erra proporcionalidade inversa por aplicar regra de três direta automaticamente.
  - *Intervenção docente*: professor pausa o avanço individual, conduz discussão coletiva com os exemplos reais de erro do relatório e só depois retoma a prática no STI.
- **Cenário 2 — Estudante travado em interpretação de texto (investigação humana)**:
  - *Leitura do relatório*: sistema sinaliza 4 sessões consecutivas abaixo do esperado.
  - *Intervenção docente*: professor investiga causas fora do alcance do STI (dificuldade de decodificação, desengajamento ou questão socioemocional) antes de ajustar a trilha ou acionar apoio pedagógico.
- **Cenário 3 — Uso de plataforma pública gratuita (Khan Academy em português — parceria MEC)**:
  - *Operação*: escola pública adota a plataforma como apoio formativo em Matemática; relatórios por habilidade orientam grupos de reforço semanais, mantendo a avaliação somativa claramente declarada como **Nível 1 (Sem IA)** ou **Nível 4 (IA Integral)** quando o progresso no STI compuser a nota.

## Limitações
- STIs atuais têm domínio restrito (funcionam bem em áreas estruturadas como matemática, menos em habilidades complexas)
- Podem reproduzir vieses presentes nos dados de treinamento
- Não capturam dimensões socioemocionais, criatividade ou pensamento crítico
- Eficácia depende da qualidade da implementação e da formação docente

## Dependências
- `ia-educacao-personalizacao` — para visão geral da personalização
- `ia-educacao-fundamentos` — para compreensão do funcionamento da IA
- `ia-educacao-vieses` — para avaliação de vieses em STIs

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Seção 5.2.3, Oportunidade 2
- VICARI, R. M. et al. Inteligência Artificial na Educação Básica: Prática na Escola. São Paulo: Novatec, 2023.
- U.S. DEPARTMENT OF EDUCATION. Artificial Intelligence and the future of teaching and learning: insights and recommendations. Washington, DC: Department of Education, 2023.
- BANCO MUNDIAL. AI revolution in education: what you need to know. Washington, DC: World Bank Publications, 2024.
- OCDE. Education Policy Outlook 2024: Reshaping teaching into a thriving profession from ABCS to AI. Paris: OECD Publishing, 2024a.
- CNI. Tendências em inteligência artificial na educação no período de 2017 a 2030. Brasília: SENAI, 2018.
- VANLEHN, K. The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems. Educational Psychologist, v. 46, n. 4, p. 197–221, 2011.
