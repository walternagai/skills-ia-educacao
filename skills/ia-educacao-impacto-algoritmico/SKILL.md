---
name: ia-educacao-impacto-algoritmico
category: etica-governanca
model: any
version: 1.11
description: >
  Especialista em conduzir Avaliações de Impacto Algorítmico (AIA) para sistemas de IA aplicados à educação. Use quando instituições precisarem identificar, analisar e mitigar riscos associados ao uso de sistemas algorítmicos em contextos educacionais. Acione para: "avaliação de impacto algorítmico", "AIA na educação", "auditoria de algoritmos educacionais", "riscos de IA na educação", "mitigação de riscos algorítmicos", "documentação de sistemas de IA educacional".
---

# Avaliação de Impacto Algorítmico em Sistemas Educacionais

## Princípios
- Toda implementação de IA na educação deve ser precedida de avaliação de impacto
- Riscos devem ser identificados, analisados e mitigados antes da operação
- A avaliação deve considerar impactos sobre direitos fundamentais de estudantes e educadores
- O processo deve ser documentado, transparente e auditável

## Quando usar
- Avaliação prévia de sistemas de IA antes da implementação
- Identificação de riscos de discriminação, vieses e violação de direitos
- Auditoria de algoritmos em plataformas educacionais
- Documentação de processos de desenvolvimento e uso de IA
- Reavaliação periódica de sistemas em operação
- **AIA de ferramentas de IA generativa usadas em avaliações (Níveis 3–5 AIAS)** — quando uma avaliação exige que estudantes usem ferramentas de IA generativa (de propósito geral ou institucionais), a instituição deve realizar AIA prévia da ferramenta: mapear dados processados, riscos de privacidade (LGPD), vieses dos modelos, impacto sobre equidade de acesso e definir salvaguardas antes de incluí-la no plano de ensino

## Workflow
1. **Delimitar escopo e inventariar o sistema de IA** em uso ou previsto no contexto educacional: finalidade pedagógica ou administrativa, tipo de modelo (preditivo ou generativo), origem dos dados, nível de autonomia da decisão e grupos direta ou indiretamente afetados
2. **Mapear riscos por dimensão**: vieses algorítmicos e discriminação, privacidade e proteção de dados (LGPD, especialmente crianças e adolescentes), transparência e explicabilidade, equidade de acesso, segurança informacional e responsabilização institucional
3. **Avaliar severidade e impacto sobre direitos fundamentais**: classificar cada risco por probabilidade × gravidade (baixo, médio, alto, crítico) considerando impactos sobre acesso à educação, não discriminação, privacidade, autonomia discente e desenvolvimento integral
4. **Definir medidas de mitigação proporcionais ao risco**:
   - **Técnicas**: auditoria de subgrupos, anonimização/minimização de dados, limitação de escopo do modelo
   - **Processuais**: supervisão humana obrigatória antes de decisões de alto impacto, canal acessível de contestação/revisão, alternativas sem IA quando houver risco de exclusão
   - **Contratuais**: cláusulas de conformidade com a LGPD, proibição de uso de dados estudantis para retreinamento comercial e obrigação de transparência do fornecedor
5. **Documentar a AIA de forma auditável**: consolidar metodologia, evidências coletadas, matriz de riscos, decisão institucional (aprovar, aprovar com condicionantes ou rejeitar) e responsáveis nomeados
6. **Estabelecer monitoramento contínuo e gatilhos de reavaliação**: definir indicadores periódicos de desempenho/equidade e regras objetivas de reavaliação — obrigatória sempre que houver atualização relevante do modelo, novos dados de entrada, mudança de finalidade, expansão para novos públicos ou incidente reportado

## Formato de Saída
- **Template de relatório de AIA educacional** com 7 campos obrigatórios: (1) descrição do sistema e finalidade educacional; (2) dados utilizados e origem (próprios, terceiros, abertos); (3) decisões ou recomendações automatizadas e sua periodicidade; (4) grupos de estudantes afetados (faixa etária, raça/cor, renda, região, deficiência); (5) riscos identificados por grupo com probabilidade e severidade; (6) mitigações técnicas, processuais e contratuais com responsáveis e prazos; (7) plano de monitoramento contínuo com indicadores e gatilhos de reavaliação
- **Matriz de riscos**: Dimensão × Risco específico × Grupo afetado × Probabilidade × Severidade × Mitigação × Status
- **Checklist de conformidade pré-implantação**: critérios bloqueantes (*go/no-go*) para aprovação institucional
- **Protocolo de auditoria de algoritmos educacionais**: escopo técnico-pedagógico, testes por subgrupo, evidências exigidas do fornecedor e trilha auditável
- **Protocolo de reavaliação e resposta a incidentes**: frequência mínima de revisão, gatilhos extraordinários e critérios de suspensão preventiva

## Exemplos
- **Cenário 1 — Sistema de recomendação de percursos formativos no Ensino Médio**:
  - *Risco mapeado*: severidade **alta** — o algoritmo correlaciona histórico escolar e localização da escola, direcionando estudantes de baixa renda para trilhas menos desafiadoras.
  - *Mitigação e decisão*: aprovação **condicionada** a (a) remoção de variáveis proxy socioeconômicas; (b) revisão humana obrigatória pela orientação educacional; (c) explicação transparente das sugestões ao estudante e à família; (d) reauditoria semestral por subgrupo.
- **Cenário 2 — Plataforma de correção automática de redações**:
  - *Risco mapeado*: severidade **média-alta** — menor precisão e penalização sistemática de variedades linguísticas regionais, além de opacidade nos critérios de pontuação.
  - *Mitigação e decisão*: restringir a ferramenta ao papel de **feedback formativo preliminar** (vedado uso para nota somativa isolada), exigir calibração com banca regional diversa e garantir revisão docente em caso de contestação.
- **Cenário 3 — Adoção institucional de ferramenta de IA generativa para avaliações em Níveis 3–5 AIAS (Ensino Superior)**:
  - *Risco mapeado*: severidade **alta** — envio de dados pessoais/inéditos de pesquisa a servidores externos, potencial uso dos prompts para retreinamento do fornecedor e desigualdade de acesso entre planos gratuitos e pagos.
  - *Mitigação e decisão*: contratar ou disponibilizar acesso institucional equitativo com cláusula de não retreinamento (LGPD), proibir inserção de dados pessoais/sensíveis no enunciado das atividades e oferecer alternativa pedagógica equivalente em caso de indisponibilidade.

## Limitações
- Não substitui auditoria técnica especializada em algoritmos
- A qualidade da AIA depende da transparência do fornecedor sobre o funcionamento do sistema
- Riscos podem emergir após a implementação — monitoramento contínuo é essencial

## Dependências
- `ia-educacao-transparencia-explicabilidade` — para requisitos de documentação
- `ia-educacao-vieses` — para identificação de vieses
- `ia-educacao-governanca-dados` — para proteção de dados

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Seção 10.2, 3.2.2
- COMISSÃO EUROPEIA. Ethical guidelines on the use of artificial intelligence (AI) and data in teaching and learning for educators. Luxemburgo: Publicações da UE, 2022.
- UNESCO. Recomendações sobre a ética da Inteligência Artificial. Paris: UNESCO, 2022b.
- OCDE. The potential impact of Artificial Intelligence on Education: opportunities and challenges. Paris: OCDE Publishing, 2024b.
- BRASIL. ADVOCACIA-GERAL DA UNIÃO. Guia Referencial de Sandbox Regulatório. Brasília: AGU, 2025.
- SILVA, T. Racismo algorítmico: inteligência artificial e discriminação nas redes digitais. São Paulo: Edições Sesc SP, 2022.
- ANPD. Guia de Boas Práticas — Uso de Dados Pessoais e Inteligência Artificial. Brasília: ANPD, 2023.
