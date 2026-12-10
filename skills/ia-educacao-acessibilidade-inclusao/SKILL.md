---
name: ia-educacao-acessibilidade-inclusao
category: inclusao-equidade
model: any
version: 1.12
description: >
  Especialista em orientar o uso de IA para ampliar acessibilidade e promover inclusão educacional, alinhado à Lei Brasileira de Inclusão (LBI) e ao Desenho Universal para a Aprendizagem (DUA). Use quando educadores precisarem adaptar materiais, recursos e ambientes para estudantes com deficiência ou necessidades específicas. Acione para: "acessibilidade com IA", "inclusão educacional e IA", "tecnologia assistiva com IA", "DUA e IA", "LBI e IA na educação", "adaptação de materiais com IA para estudantes com deficiência".
---

# IA como Ferramenta de Acessibilidade e Inclusão Educacional

## Princípios
- Acessibilidade é direito garantido pela LBI (Lei 13.146/2015) — IA deve ampliar, não restringir
- O Desenho Universal para a Aprendizagem (DUA) orienta múltiplas formas de engajamento, representação e expressão
- IA é ferramenta de apoio, não substituta de profissionais especializados (intérpretes, professores de AEE)
- A diversidade linguística e cultural brasileira deve ser considerada nas soluções de acessibilidade

## Quando usar
- Adaptação de materiais para estudantes com deficiência visual, auditiva ou motora
- Uso de ferramentas de IA para legendagem, transcrição, descrição de imagens
- Personalização para estudantes com **neurodiversidade**: dislexia (IA para síntese de texto, leitura em voz alta), TDAH (IA para segmentação de tarefas, lembretes estruturados), TEA (IA para conteúdo previsível, pictogramas gerados, comunicação alternativa)
- Uso de **VLibras** (tecnologia assistiva brasileira pública) e outras ferramentas de tradução para Libras com IA
- Inclusão de comunidades indígenas, quilombolas, do campo com apoio de IA
- Criação de materiais acessíveis em múltiplos formatos

## Workflow
1. **Mapear barreiras** de acessibilidade no contexto educacional específico: barreiras físicas, comunicacionais, atitudinais, tecnológicas
2. **Selecionar ferramentas de IA por tipo de deficiência**:
   - **Visual** — TTS, audiodescrição automática de imagens, OCR acessível, leitores de tela com IA
   - **Auditiva** — legendagem automática (YouTube, Teams), tradução para Libras com IA (VLibras — plataforma brasileira do Governo Federal/RNPI), transcrição em tempo real
   - **Motora** — controle por voz, eye tracking com IA, teclados virtuais preditivos
   - **Intelectual e neurodiversidade** — simplificação automática de texto, pictogramas gerados por IA (Arasaac), segmentação de tarefas, sintetização de áudio de textos longos
3. **Aplicar princípios do DUA**: múltiplas formas de engajamento (motivação, interesse), representação (conteúdo em diferentes formatos), expressão (múltiplas formas de demonstrar aprendizagem)
4. **Adaptar conteúdos**: simplificação textual, ajuste de velocidade de leitura, dicionários contextuais, recursos visuais e auditivos complementares
5. **Considerar diversidade linguística**: tradução automática para línguas indígenas, materiais bilíngues, respeito às especificidades culturais
6. **Garantir supervisão humana**: IA como apoio, não substituta de profissionais especializados — professor de AEE, intérprete de Libras, psicopedagogo
7. **Alinhar uso de IA assistiva à Escala AIAS**: no **Nível 1** (Sem IA), distinguir IA que compromete a validade da avaliação de tecnologia assistiva que garante participação equitativa — leitores de tela, síntese de voz, eye tracking e comunicação alternativa são accommodations legítimas mesmo em avaliações Nível 1; nos **Níveis 4 e 5**, garantir equidade de acesso às ferramentas de IA generativa para estudantes com deficiência — a dependência de IA pode ser maior, não menor, para esses estudantes

## Formato de Saída
- **Matriz de acessibilidade (Barreira × Ferramenta de IA × Estratégia DUA × Validação humana)**: mapeamento prático por tipo de deficiência e neurodiversidade
- **Checklist de acessibilidade de materiais com IA**: contraste, texto alternativo auditado, legendagem revisada, compatibilidade com leitor de tela e VLibras
- **Protocolo de acomodação na Escala AIAS**: regras explícitas garantindo que tecnologia assistiva (leitor de tela, TTS, CAA, controle por voz) é permitida em todos os níveis, inclusive **Nível 1 (Sem IA)**
- **Guia de atuação articulada com o AEE**: divisão de papéis entre docente da sala comum, professor de AEE, intérprete de Libras e recursos de apoio com IA

## Exemplos
- **Cenário 1 — Estudante com deficiência visual (acesso a gráficos e imagens)**:
  - *Situação*: livro didático de Ciências traz gráfico complexo sem descrição textual.
  - *Aplicação*: ferramenta de IA gera rascunho de audiodescrição estruturada (eixos, tendências, valores-chave); o professor e o AEE validam a precisão conceitual e complementam com material tátil ou explicação oral.
- **Cenário 2 — Estudante com TDAH ou dislexia (DUA em leitura extensa)**:
  - *Situação*: atividade de História exige análise de texto longo e denso.
  - *Aplicação*: docente utiliza apoio de IA para gerar versão segmentada em blocos curtos com glossário de termos-chave e síntese de voz sincronizada, mantendo o mesmo rigor conceitual e objetivos de aprendizagem (múltiplas formas de representação).
- **Cenário 3 — Acomodação em avaliação Nível 1 (Sem IA) para estudante com deficiência motora**:
  - *Situação*: prova presencial em **Nível 1 (Sem IA)** no Ensino Superior.
  - *Aplicação*: estudante utiliza ditado por voz / teclado preditivo assistivo como tecnologia assistiva de acessibilidade (garantida pela LBI), sem acesso a geração de conteúdo por IA — garantindo equidade sem comprometer a validade avaliativa.

## Limitações
- Ferramentas de IA podem ter desempenho limitado para línguas indígenas e variedades regionais do português
- A qualidade da descrição de imagens e legendagem automática ainda é variável
- Não substitui o atendimento educacional especializado (AEE) nem profissionais habilitados
- Requer validação humana para garantir precisão e adequação cultural

## Dependências
- `ia-educacao-equidade-digital` — para garantir acesso a recursos de acessibilidade
- `ia-educacao-fundamentos` — para compreensão de limitações técnicas
- `ia-educacao-etica` — para princípios de inclusão e não discriminação

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Oportunidade 5, Seção 3.2.2
- BRASIL. Lei nº 13.146, de 6 de julho de 2015 (Lei Brasileira de Inclusão da Pessoa com Deficiência — LBI).
- UNESCO. AI and education: guidance for policymakers. Paris: UNESCO, 2021.
- CAST. Universal Design for Learning Guidelines. Version 2.2. Wakefield, MA: CAST, 2018. Disponível em: https://udlguidelines.cast.org. Acesso em: 30 jun. 2026.
- CHOI, J. H. et al. Are LLMs Useful in the Poorest Schools? TheTeacher.AI in Sierra Leone. arXiv:2310.02982, 2024.
- COMISSÃO EUROPEIA. Ethical guidelines on the use of artificial intelligence (AI) and data in teaching and learning for educators. Luxemburgo: Publicações da UE, 2022.
- BRASIL. Lei nº 15.211, de 22 de agosto de 2024 (ECA Digital).
- GOVERNO FEDERAL. VLibras: Suíte de ferramentas de tradução automática de Libras. RNPI/Ministério dos Direitos Humanos. Disponível em: https://www.vlibras.gov.br. Acesso em: 30 jun. 2026.
- PERKINS, M.; FURZE, L.; ROE, J.; MACVAUGH, J. The Artificial Intelligence Assessment Scale (AIAS): A framework for ethical integration of generative AI in educational assessment. Journal of University Teaching and Learning Practice, v. 21, n. 6, 2024. Disponível em: https://doi.org/10.53761/q3azde36. Acesso em: 30 jun. 2026.

