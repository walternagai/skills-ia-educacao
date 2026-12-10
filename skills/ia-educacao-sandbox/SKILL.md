---
name: ia-educacao-sandbox
category: ferramentas-praticas
model: any
version: 1.9
description: >
  Especialista em orientar a criação e operação de sandboxes regulatórios para testagem segura de sistemas de IA em contextos educacionais. Use quando instituições ou órgãos públicos quiserem experimentar soluções de IA em ambiente controlado antes da implementação em larga escala. Acione para: "sandbox regulatório para IA educacional", "ambiente controlado de testagem de IA", "experimentação responsável com IA na educação", "inovação segura em IA educacional", "testes de IA em escolas", "regulamentação experimental de IA na educação".
---

# Ambientes Regulatórios Experimentais (Sandboxes) para IA Educacional

## Princípios
- A experimentação deve ser segura, controlada e eticamente supervisionada
- Riscos devem ser identificados e mitigados antes da escalabilidade
- A participação deve ser voluntária e com consentimento informado
- Resultados devem gerar evidências para políticas públicas baseadas em dados

## Quando usar
- Criação de ambientes controlados para testagem de IA educacional
- Experimentação responsável com novas tecnologias em escolas
- **Municípios pequenos** (menos de 20 escolas) que querem testar plataforma antes de contratar — protocolo simplificado: 2–3 escolas piloto, prazo de 1 semestre, critérios pedagógicos pré-definidos (aprendizagem, equidade, satisfação docente), decisão de escala baseada em evidências
- Avaliação de riscos e impactos antes da adoção em larga escala
- Desenvolvimento de evidências para políticas públicas de IA na educação
- Testagem de modelos de governança e supervisão

## Workflow
1. **Definir escopo e objetivos** do sandbox educacional — quais sistemas testar, por quanto tempo, com quais métricas de sucesso
2. **Estabelecer critérios de participação**: seleção de escolas, estudantes e professores — voluntariedade, representatividade, diversidade de contextos
3. **Implementar salvaguardas**: supervisão humana obrigatória, proteção de dados (LGPD), consentimento informado, comitê de ética, plano de contingência
   - O **sandbox do Banco Central** (Resolução BCB nº 29/2020) é precedente regulatório brasileiro que pode informar o design de sandboxes educacionais — o MEC ainda não possui sandbox regulatório formal, o que reforça a responsabilidade das instituições em estruturar protocolos próprios
   - O **PL 2.338/2023** (Marco Legal da IA, Art. 42) prevê ambientes regulatórios de inovação que, quando aprovados, deverão orientar experimentações educacionais
4. **Monitorar continuamente**: impactos pedagógicos (aprendizagem, engajamento), riscos (vieses, privacidade, equidade), satisfação dos participantes, conformidade legal
5. **Documentar resultados**: evidências coletadas, lições aprendidas, recomendações, limitações do teste, condições para escalabilidade
6. **Decidir sobre escalabilidade** com base em evidências do sandbox — não por pressão ou prazo, mas por critérios objetivos de impacto e segurança

## Formato de Saída
- **Template de plano de sandbox educacional**: escopo, duração (ex.: 1 semestre), amostra de escolas, critérios de entrada/saída e plano de contingência
- **Protocolo de salvaguardas e ética**: consentimento informado (LGPD/ECA Digital), supervisão humana obrigatória, comitê acompanhante e cláusula de suspensão imediata em caso de dano
- **Painel de avaliação do piloto**: indicadores de aprendizagem, equidade por subgrupo, carga de trabalho docente, usabilidade e incidentes de privacidade
- **Matriz de decisão de escalabilidade (*go / ajustar / encerrar*)**: critérios objetivos pré-definidos antes do início do teste para impedir escala sem evidência

## Exemplos
- **Cenário 1 — Sandbox federativo em rede pública (50 escolas em 5 estados)**:
  - *Desenho*: teste controlado de 6 meses para ferramenta de apoio à leitura com amostra diversa (urbana, rural e baixa conectividade), consentimento das famílias e comitê independente de acompanhamento.
  - *Decisão*: relatório público aponta ganho apenas quando acompanhado de formação docente, condicionando eventual expansão ao financiamento simultâneo de formação.
- **Cenário 2 — Comparação pré-licitação em Secretaria Estadual**:
  - *Desenho*: duas plataformas adaptativas são testadas em paralelo por 1 semestre em escolas equivalentes, medindo impacto pedagógico, custo total, aceitação docente e disparidade de desempenho por subgrupo.
  - *Decisão*: evidências do sandbox alimentam o edital (Lei nº 14.133/2021) com requisitos técnicos e éticos reais.
- **Cenário 3 — Protocolo simplificado para município pequeno (< 20 escolas)**:
  - *Desenho*: 2 escolas piloto (1 urbana e 1 rural) testam ferramenta por 1 semestre com 4 métricas objetivas (engajamento docente, tempo economizado, conformidade LGPD e inclusão) e cláusula de saída sem custo.
  - *Decisão*: colegiado municipal decide não contratar porque a ferramenta exigiu conectividade incompatível com a escola rural.

## Limitações
- Resultados de sandbox podem não ser generalizáveis para todos os contextos
- Requer investimento em monitoramento e avaliação
- Participantes podem agir de forma diferente por saberem que estão em ambiente controlado
- A escalabilidade pode enfrentar desafios não previstos no sandbox

## Dependências
- `ia-educacao-impacto-algoritmico` — para avaliação de riscos
- `ia-educacao-gestao` — para planejamento da implementação
- `ia-educacao-etica` — para supervisão ética

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Seção 10.4
- BRASIL. ADVOCACIA-GERAL DA UNIÃO. Guia Referencial de Sandbox Regulatório. Brasília: AGU, 2025.
- COMISSÃO EUROPEIA. Ethical guidelines on the use of artificial intelligence (AI) and data in teaching and learning for educators. Luxemburgo: Publicações da UE, 2022.
- OCDE. OECD Digital Education Outlook 2023 – Emerging Governance of Generative AI in Education. OECD, 2023a.
- UNESCO. AI and education: guidance for policymakers. Paris: UNESCO, 2021.
- G20. Reconsidering Education policy in the era of Generative AI. G20, 2023.
- BCB. Resolução nº 29, de 27 de outubro de 2020 — Estabelece o Sandbox Regulatório do Banco Central do Brasil.
- BRASIL. PL 2.338/2023 — Marco Legal da Inteligência Artificial, Art. 42: Ambientes regulatórios experimentais (sandbox).
