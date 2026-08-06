# WeArbor — Documento de Requisitos

**Versão:** 1.0
**Status:** Vivo — atualizado a cada sprint conforme decisões evoluem
**Última revisão:** Sprint 1 (2026-07)
**Fontes:** Questionário TCC (Q1–Q30), C4 Modelo (Níveis 1–3), DER, ADRs 0001–0007

| **Como usar este documento** Este é o guia de referência para todo o desenvolvimento do WeArbor. Toda decisão de implementação deve poder ser rastreada até um requisito aqui. Os itens marcados com 🔶 têm risco real de mudança e merecem atenção redobrada antes de serem "travados" no código — trate-os como hipóteses de trabalho, não como contratos fechados. |
|---|

---

## 1. Visão geral e escopo

O WeArbor é um sistema web de apoio à decisão que integra um módulo de visão computacional (classificação de espécies nativas por foto) e um motor de recomendação de espécies (scoring ponderado por critério), com interface georreferenciada, voltado a gestores municipais e cidadãos. Cidade-piloto técnica: Sorocaba/SP (ADR-0006).

**Fora de escopo nesta entrega** (Q4 revisada): Realidade Aumentada Web, IA generativa para projeção de crescimento, simulação preditiva de benefícios térmicos em tempo real, integração com sistemas municipais legados. São trabalhos futuros, não déficits — não devem ser prometidos em nenhuma frase do TCC nem cobrados como pendência de sprint.

## 2. Atores

| Ator | Autenticação | Papel |
|---|---|---|
| **Gestor municipal** | Obrigatória (JWT) | Cadastra árvores, acessa dashboard analítico, consulta inventário completo |
| **Cidadão** | Opcional | Identifica espécies por foto, consulta recomendações e mapa público, sem necessidade de login |

---

## 3. Requisitos Funcionais

| ID | Descrição | Ator(es) | Critério de aceite | Rastreabilidade | Risco |
|---|---|---|---|---|---|
| **RF01** | Classificar espécie a partir de upload de foto (nome científico, popular e confiança) | Ambos | Resposta em < 5s (exceto cold start); acurácia conforme RNF02 | F01 · C4 N3 · Seq. F01 | — |
| **RF02** | Fallback para PlantNet API quando a espécie está fora das 20–30 classes treinadas | Ambos | Classificação retornada mesmo fora do conjunto de treino local | F01 · ADR-0003 · Seq. F01 | 🔶 **Alto** |
| **RF03** | Motor de recomendação: ranking de espécies por localização, com score explicável por critério | Ambos | Ranking com ≥ 3 espécies, cada uma com score e justificativa por critério | F02 · Seq. F02 | 🔶 **Moderado** |
| **RF04** | Excluir automaticamente espécies invasoras ou incompatíveis com o bioma do ranking | Ambos | Nenhuma espécie invasora aparece no resultado, em nenhum cenário de teste | F02 · Gate 1 | — |
| **RF05** | Cadastro georreferenciado de árvore (foto + localização no mapa + espécie + estado fitossanitário) | Gestor | Registro salvo com geometria válida (PostGIS) e vínculo ao perfil do gestor | F04 · DER (ARVORES) | — |
| **RF06** | Visualização do inventário em mapa interativo, com filtro por bairro e espécie | Ambos | Mapa renderiza ≥ 30 pontos de inventário; filtro funcional | F03+F04 · Gate 1 | — |
| **RF07** | Dashboard analítico do gestor (total de árvores, espécies dominantes, mapa de calor, déficit por bairro) | Gestor | Painel reflete dados reais do inventário cadastrado | F03 | — |
| **RF08** | Interface pública de conscientização (ficha de espécie, benefícios ecossistêmicos) sem necessidade de login | Cidadão | Acesso completo à ficha técnica sem autenticação | F05 · F07 | — |
| **RF09** | Autenticação e controle de acesso por perfil (gestor vs. cidadão) via JWT + RLS | Ambos | Cidadão que tenta acessar rota de gestor recebe 403; testável via Postman | F06 · ADR-0002 · ADR-0004 · Gate 1 | — |
| **RF10** | Ficha técnica de espécie com atributos rastreáveis à fonte primária (Embrapa/JBRJ) | Ambos | Cada atributo exibido cita a fonte primária de origem | F07 · Curadoria Sprint 1 | 🔶 **Baixo–moderado** |

---

## 4. Requisitos Não-Funcionais

| ID | Categoria | Descrição | Meta | Rastreabilidade | Risco |
|---|---|---|---|---|---|
| **RNF01** | Performance | Latência do módulo de VC | < 5s (exceto cold start) | Gate 1 · ADR-0001 | 🔶 **Moderado** |
| **RNF02** | Qualidade do modelo | Acurácia do classificador de espécies | Top-1 accuracy ≥ 70% · F1-macro ≥ 0,65 | OE3 · ADR-0007 · Gate 3 | 🔶 **Alto** |
| **RNF03** | Usabilidade | Avaliação SUS com usuários reais | SUS ≥ 68 (3–5 usuários, ≥ 1 perfil gestor) | OE5 · Gate 3 | 🔶 **Baixo–moderado** |
| **RNF04** | Segurança | Isolamento de acesso entre perfis | RLS ativo impede acesso cruzado; JWT com expiração + refresh | ADR-0002 · ADR-0004 | — |
| **RNF05** | Documentação/auditabilidade | Evidência técnica pública e auditável | Swagger UI público, README, Postman Collection exportada | Gate 3 | — |
| **RNF06** | Portabilidade/custo | Empacotamento e deploy sem custo | Container único, deployável em HF Spaces (free tier) | ADR-0001 · Q23 | 🔶 **Baixo** |

---

## 5. Matriz de rastreabilidade — visão consolidada

```
RF01, RF02          → F01 (VC)              → C4 N3 (VC)       → Seq. F01 → ADR-0001, ADR-0003
RF03, RF04           → F02 (Recomendação)    → C4 N3 (Rec)      → Seq. F02 → ADR-0001, ADR-0005
RF05, RF06           → F03+F04 (Mapa)        → DER (ARVORES)
RF07                 → F03 (Dashboard)
RF08, RF10           → F05+F07 (Ficha)       → DER (ESPECIES, PLANOS_MUNICIPAIS)
RF09                 → F06 (Auth)            → C4 N2             → ADR-0002, ADR-0004
```

---

## 6. Requisitos sob observação — atenção especial antes de travar no código

Esta seção existe para que nenhum desses pontos vire uma decisão implícita só porque "já está no código". Cada um tem uma condição de gatilho explícita para revisão.

### 🔶 RF02 — Limiar de confiança do fallback PlantNet (Alto)
**Situação:** o valor do limiar (ex.: confiança < 0,X aciona a PlantNet API) ainda não existe.
**Por que é provisório:** só é possível calibrar com dados reais de distribuição de confiança nas predições corretas vs. incorretas do modelo treinado.
**Gatilho de revisão:** após os primeiros treinos da Sprint 4. Não travar esse número antes disso.

### 🔶 RF03 / RNF motor de recomendação — Pesos dos 5 critérios (Moderado)
**Situação:** pesos aprovados nesta sessão (urbana 0,30 / hídrica-climática 0,20 / plano municipal 0,25 / GBIF 0,15 / valor ecológico 0,10).
**Por que é provisório:** ainda não foram testados contra o resultado real de concordância com o Plano Municipal (Gate 2, meta ≥ 60%). Se a concordância ficar abaixo da meta, os pesos — não a arquitetura — são o primeiro lugar a ajustar.
**Gatilho de revisão:** primeira rodada de teste de concordância, prevista para o Mês 3 (motor de recomendação + integração backend).

### 🔶 RNF01 — Latência < 5s (Moderado)
**Situação:** meta confortável no caminho feliz (modelo local, ~10ms de inferência), mas o caminho de fallback (RF02) depende de uma API externa de terceiros com latência fora do seu controle.
**Por que é provisório:** se a PlantNet API tiver instabilidade ou latência alta em produção, o RNF01 pode ser violado especificamente nesse caminho, mesmo com a arquitetura correta.
**Gatilho de revisão:** testes de carga/latência na Sprint 3–4, com métricas separadas para caminho local vs. caminho de fallback.

### 🔶 RNF02 — Métricas do modelo de VC (Alto — já sinalizado como sprint de maior risco)
**Situação:** metas de 70% / 0,65 definidas, mas dependem diretamente do volume de imagens por classe (mínimo 150) ser efetivamente atingido na curadoria.
**Por que é provisório:** é o requisito com maior incerteza de todo o projeto — a Sprint 4 já foi identificada como a de maior risco por depender de resultado empírico de treinamento, não de esforço de engenharia previsível.
**Gatilho de revisão:** primeira rodada de treino na Sprint 4. Se as metas não forem atingidas, as opções de mitigação (mais épocas, data augmentation, redução do número de classes) devem ser discutidas antes de qualquer flexibilização da meta.

### 🔶 RNF03 — SUS ≥ 68 com amostra pequena (Baixo–moderado)
**Situação:** protocolo válido para um TCC individual, mas estatisticamente frágil com apenas 3–5 usuários.
**Por que é provisório:** não é um risco de implementação, é uma limitação metodológica a ser reconhecida explicitamente na análise crítica dos resultados do TCC, não escondida.
**Gatilho de revisão:** ao redigir o capítulo de resultados — garantir que a limitação amostral esteja explícita no texto.

### 🔶 RF10 — Ficha técnica dependente de curadoria em andamento (Baixo–moderado)
**Situação:** a Sprint 1 está curando `docs/curadoria_especies_sprint1.csv` a partir de três fontes (UFSCar, Plano Municipal, iNaturalist). O conteúdo exato da ficha técnica depende do resultado dessa curadoria.
**Gatilho de revisão:** conclusão da Sprint 1, Semana 1.

### 🔶 RNF06 — Dependência de free tiers (Baixo)
**Situação:** Vercel, Hugging Face Spaces e Supabase free tier sustentam toda a infraestrutura.
**Por que é provisório:** limites de free tier podem mudar unilateralmente por parte dos provedores, ou o uso pode crescer além do previsto durante testes com usuários reais.
**Gatilho de revisão:** monitorar antes dos testes de usabilidade (Gate 3) — é quando o tráfego real, ainda que pequeno, começa a existir.

---

## 7. Fora de escopo — explicitamente, para não reabrir a discussão

| Item | Motivo da exclusão |
|---|---|
| Realidade Aumentada Web | Fora do stack e do prazo definidos na Q23 |
| IA Generativa (projeção de crescimento) | Sem stack definido; não é a pergunta-problema do TCC |
| Simulação preditiva de benefícios térmicos em tempo real | Exigiria dados e modelagem fora do escopo do motor de recomendação atual |
| Integração com sistemas municipais legados | Não há acesso a esses sistemas nem necessidade para o MVP |

Essas exclusões são registradas no Capítulo de Conclusão como trabalhos futuros — não como pendências do projeto atual.

---

## 8. Histórico de revisão

| Versão | Data | Mudança |
|---|---|---|
| 1.0 | Sprint 1 (2026-07) | Consolidação inicial a partir do questionário, C4 Modelo, DER e ADRs 0001–0007 |
