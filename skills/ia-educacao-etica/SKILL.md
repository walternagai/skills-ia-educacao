---
name: ia-educacao-etica
category: etica-governanca
model: any
version: 1.13
description: >
  Especialista em fundamentos éticos para IA na educação, alinhado aos princípios do Referencial MEC e marcos internacionais (UNESCO, OCDE, Comissão Europeia). Use quando instituições precisarem estabelecer princípios éticos norteadores para adoção de IA. Acione para: "ética em IA na educação", "princípios éticos para IA educacional", "UNESCO e IA na educação", "valores fundamentais para IA na escola", "código de ética para IA educacional", "responsabilização em IA", "accountability em sistemas de IA educacional".
---

# Fundamentos Éticos para Desenvolvimento e Uso de IA na Educação Brasileira

## Princípios
- A IA deve servir aos objetivos educacionais, não o contrário — tecnologia é meio, não fim
- A supervisão humana significativa é princípio inegociável em decisões educacionais de alto impacto
- Equidade e inclusão devem ser o fio condutor de toda adoção de IA na educação
- Transparência, explicabilidade e responsabilização são pilares da confiança pública

## Quando usar
- Elaboração de códigos de ética para uso de IA em instituições educacionais
- Alinhamento a referenciais éticos nacionais e internacionais, incluindo a **PNAIA** (Decreto nº 11.854/2023 — Política Nacional de Inteligência Artificial) e o Referencial MEC
- Discussão sobre valores fundamentais: equidade, transparência, privacidade, responsabilização
- Formação ética de estudantes e educadores para uso de IA
- Análise de dilemas éticos no uso educacional de IA

## Workflow
1. **Apresentar princípios fundamentais** do Referencial MEC:
   - Supervisão humana significativa (human-in-the-loop / human-on-the-loop)
   - Alinhamento à concepção educacional brasileira (PNE, BNCC, LDB)
   - Promoção de equidade e inclusão (LBI, DUA, diversidade epistêmica)
   - Centralidade dos educadores (participação, formação, valorização)
   - Transparência e explicabilidade (proporcionais ao risco)
   - Governança de dados (LGPD, ECA Digital, minimização)
   - Avaliação da qualidade educacional (evidências de impacto)
2. **Articular com marcos internacionais**: UNESCO (Consenso de Beijing), OCDE (Recomendação de IA), Comissão Europeia (Diretrizes Éticas), G20
3. **Contextualizar para a realidade brasileira**: diversidade regional, cultural, linguística, étnica e social; desigualdades estruturais; marcos legais nacionais
4. **Discutir dilemas éticos**: substituição vs. apoio (IA substitui ou amplia o trabalho docente?), vigilância vs. proteção (monitoramento ou cuidado?), personalização vs. perfilamento (atendimento individual ou controle?), eficiência vs. equidade (otimização ou justiça?)
5. **Estabelecer compromissos institucionais** explícitos — código de ética, política de uso, comitê de supervisão, canais de denúncia
6. **Mapear stakeholders afetados** por cada decisão de IA educacional — identificar estudantes, famílias, docentes, gestores, fornecedores e comunidade, mapeando interesses potencialmente conflitantes e responsabilidades de cada ator
7. **Promover cultura ética** contínua na comunidade escolar — formação, discussão, revisão periódica dos compromissos
8. **Adotar a Escala AIAS como instrumento de honestidade acadêmica** — a transparência sobre o nível de uso de IA em cada avaliação é uma prática ética concreta e imediata
   - A ausência de declaração de nível cria zona cinzenta que favorece infrações não intencionais
   - A escala AIAS operacionaliza o princípio ético de transparência do Referencial MEC (2026) no contexto específico das avaliações acadêmicas

## Formato de Saída
- **Template de código de ética para IA educacional**: princípios norteadores, usos permitidos/vedados, governança, canal de denúncia e revisão anual
- **Protocolo de deliberação de dilemas éticos (5 passos)**: fatos → stakeholders afetados → princípios em tensão → alternativas de mitigação → decisão documentada
- **Matriz de alinhamento normativo**: Princípio MEC (2026) × PNAIA/LGPD/ECA Digital × UNESCO/OCDE/Comissão Europeia × Prática institucional
- **Roteiro de formação ética para educadores**: oficina de 2h com 3 casos brasileiros e debate em grupos
- **Checklist de verificação ética pré-adoção**: perguntas bloqueantes sobre equidade, supervisão humana, transparência e proteção de dados

## Exemplos
- **Cenário 1 — Dilema de alerta precoce de evasão (transparência × não estigmatização)**:
  - *Tensão*: sistema prediz "alto risco de evasão" para estudantes; expor o score sem mediação pode gerar profecia autorrealizável, mas omitir critérios viola transparência.
  - *Encaminhamento ético*: restringir o acesso do alerta à equipe pedagógica treinada, proibir rotulagem do estudante, usar o sinal apenas para acionar escuta acolhedora e registrar a justificativa humana de cada intervenção.
- **Cenário 2 — Dilema de personalização adaptativa (eficiência × equidade)**:
  - *Tensão*: plataforma adaptativa oferece atividades menos desafiadoras a estudantes de escolas públicas porque o histórico de treinamento associou rede pública a menor desempenho.
  - *Encaminhamento ético*: exigir auditoria de viés por subgrupo, garantir autonomia docente para elevar o nível de desafio e impedir que o algoritmo restrinja oportunidades de aprendizagem.
- **Cenário 3 — Dilema de reconhecimento facial em escola pública (segurança × direitos fundamentais)**:
  - *Tensão*: gestão propõe catracas com reconhecimento facial em escola onde a maioria dos estudantes é negra ou parda, diante de evidências de maior taxa de erro para pessoas negras (*Gender Shades*, 2018).
  - *Encaminhamento ético*: consultar comunidade escolar e conselho, avaliar alternativas menos invasivas (cartão/chamada), aplicar LGPD (Art. 14 — dados biométricos de menores) e PNAIA, e vetar implantação sem AIA independente e salvaguarda de equidade.

## Limitações
- Princípios éticos precisam ser traduzidos em práticas e políticas concretas
- Dilemas éticos raramente têm solução única — exigem discussão e deliberação coletiva
- A cultura ética requer tempo e compromisso institucional contínuo

## Dependências
- `ia-educacao-supervisao-humana` — para implementação de supervisão
- `ia-educacao-vieses` — para equidade algorítmica
- `ia-educacao-transparencia-explicabilidade` — para transparência
- `ia-educacao-governanca-dados` — para proteção de dados
- `ia-educacao-impacto-algoritmico` — para avaliações de impacto algorítmico
- `ia-educacao-seguranca-digital` — para segurança e bem-estar digital
- `ia-educacao-integridade-academica` — para integridade e autoria responsável

## Referências
- BRASIL. Ministério da Educação. Referencial para Desenvolvimento e Uso Responsáveis de Inteligência Artificial na Educação. Brasília: MEC, fev. 2026. — Capítulo 3
- UNIVERSIDADE FEDERAL DE ITAJUBÁ. Guia de referência: uso de ferramentas de inteligência artificial generativa em trabalhos acadêmicos e na pesquisa. Itajubá: UNIFEI, 2026. Produção e editoração: Núcleo de Educação Aberta e a Distância (NEaD); Comissão Portaria 3249/2025-RT.
- CONSELHO NACIONAL DE DESENVOLVIMENTO CIENTÍFICO E TECNOLÓGICO. Portaria nº 2664, de 6 de março de 2026: institui a Política de Integridade na Atividade Científica do CNPq. Brasília, DF: CNPq, 2026.
- UNESCO. Consenso de Beijing sobre a inteligência artificial e a educação. Paris: UNESCO, 2019.
- UNESCO. Recomendações sobre a ética da Inteligência Artificial. Paris: UNESCO, 2022b.
- OCDE. The potential impact of Artificial Intelligence on Education: opportunities and challenges. Paris: OCDE Publishing, 2024b.
- COMISSÃO EUROPEIA. Ethical guidelines on the use of artificial intelligence (AI) and data in teaching and learning for educators. Luxemburgo: Publicações da UE, 2022.
- G20. Reconsidering Education policy in the era of Generative AI. G20, 2023.
- HOLMES, W. et al. Artificial Intelligence and Education. Estrasburgo: Conseil de l'Europe, 2022.
- SANTAELLA, L. Por que é imprescindível um manual ético para a Inteligência Artificial Generativa? TECCOGS, n. 28, 2023.
- VIEGAS, L. E. Dilemas éticos da inteligência artificial para um ensino em metamorfose. TECCOGS, n. 28, 2023.
- BRASIL. Decreto nº 11.854, de 26 de dezembro de 2023 — Política Nacional de Inteligência Artificial (PNAIA).
- BUOLAMWINI, J.; GEBRU, T. Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification. In: Proceedings of FAT* Conference, 2018.
- PERKINS, M.; FURZE, L.; ROE, J.; MACVAUGH, J. The Artificial Intelligence Assessment Scale (AIAS): A framework for ethical integration of generative AI in educational assessment. Journal of University Teaching and Learning Practice, v. 21, n. 6, 2024. Disponível em: https://doi.org/10.53761/q3azde36. Acesso em: 30 jun. 2026.
