# diario-de-bordo-agente-local
Diário de Bordo técnico e divulgação com IA local, SQLite3, Pandas e JSON Mode.
# Diário de Bordo de um Agente Local na Auditoria de Foguetes

Projeto desenvolvido para o laboratório **Como Vencer na Era das IAs Generativas** , explorando como produzir um conteúdo técnico claro, direto e com linguagem natural a partir de estudos reais de IA generativa local, persistência em banco de dados e calibração em malha fechada.

---

## Descrição

Este projeto apresenta o **Diário de Bordo da IA**, um relato técnico em linguagem natural sobre o monitoramento de gerações de foguetes neuroevolutivos em Python e a atuação de um agente local (`especialista-ia` / `qwen2.5:1.5b`) na análise de telemetria e sugestão de novos hiperparâmetros.

A proposta do laboratório é mostrar que um conteúdo "natural" e confiável na era das IAs generativas não nasce de prompts vagos ou textos enfeitados, mas de **contexto real**, **regras bem definidas**, **validação técnica** e **revisão humana**.

---

## Tecnologias Utilizadas

* **IA Generativa Local:** Ollama (`qwen2.5:1.5b` e modelo customizado `especialista-ia` compilado via `Modelfile`), com requisição HTTP em Python usando `urllib.request` e `json`.
* **Dados, Persistência e Simulação:** Python, `SQLite3` (transações em lote, `rollback` e armazenamento `BLOB`), `NumPy` (`io.BytesIO`, `np.save` / `np.load`) e `Pandas` (`pd.read_sql_query`, `.agg()`, `.tail()`).
* **Organização de Estudos e Redação:** Notebooks de estudo no Gemini e revisão textual para manter clareza e naturalidade.

---

## Processo de Criação

Para construir este conteúdo sem soar genérico ou com "cara de robô", estruturei o processo em quatro etapas conectadas aos meus estudos práticos:

1. **Definição de persona e regras no `Modelfile`:**
   Nos estudos com `Ollama`, observei que um modelo responde com muito mais consistência quando tem diretrizes objetivas no bloco `SYSTEM`, exemplos de entrada e saída (`MESSAGE`) e baixa temperatura (como `0.1` ou `0.2`). Apliquei essa mesma lógica na escrita: definir foco técnico, linguagem direta em português e critérios claros evita introduções vazias e clichês automáticos.

2. **Ancoragem em dados reais com RAG e `Pandas`:**
   Um texto ganha naturalidade quando parte de evidências concretas. No fluxo com `SQLite3` e `Pandas`, os registros de `geracoes_treino` são consultados com `pd.read_sql_query`, resumidos com `.agg(['max', 'mean', 'std'])` e recortados com `.tail(5)` para formar o contexto enviado à IA. Usei essa mesma base para ancorar o relato em métricas reais de desempenho, estagnação e ajuste de parâmetros.

3. **Estruturação e saída em malha fechada (`JSON Mode`):**
   Nos experimentos com agentes em malha fechada (`"format": "json"` no endpoint local do Ollama, com decodificação protegida por `try/except json.JSONDecodeError`), a resposta exige campos precisos (`diagnostico`, `status_risco`, `nova_taxa_mutacao`, `nova_gravidade`) para alimentar a próxima decisão. Mesmo na escrita em linguagem natural, organizar a narrativa em *contexto real -> evidência nos dados -> decisão/conclusão* torna a leitura mais objetiva.

4. **Revisão humana para eliminar o "tom robótico":**
   Após gerar o rascunho, fiz uma revisão manual para cortar excessos, repetições e construções artificiais, deixando o texto com o ritmo de anotações técnicas reais.

---

## Resultados

O projeto resultou em um **relatório técnico em linguagem natural** (*Diário de Bordo da IA*) apoiado por um fluxo de dados e decisão estruturada:

* **Texto técnico direto e natural:** Relato claro sobre a evolução dos foguetes e a calibração de mutação e gravidade, sem frases genéricas de preenchimento.
* **Auditoria analítica com RAG (`SQLite3` + `Pandas`):** Consolidação do histórico de gerações com `.agg(['max', 'mean', 'std'])` (incluindo recorde de fitness de `115.8` e identificação de estagnação/quedas) e recorte das últimas 5 gerações via `.tail(5)`.
* **Persistência binária de pesos (`NumPy` + `io.BytesIO`):** Serialização e restauração de matrizes de pesos neurais em `BLOB` no `SQLite3`, mantendo rastreabilidade entre os campeões e os ajustes propostos.
* **Decisão estruturada em `JSON Mode`:** Resposta padronizada do agente local em JSON (`diagnostico`, `status_risco`, `nova_taxa_mutacao`, `nova_gravidade`) pronta para persistência na tabela `calibracao_autonoma`.

> **Resumo da Missão (Geração #04):** Com o melhor campeão atingindo fitness `115.8` e sinais de estagnação nas últimas gerações, a leitura combinada de telemetria (`Pandas` + `SQLite3`) e saída estruturada (`JSON Mode`) permitiu diagnosticar o cenário com precisão e definir ajustes controlados em vez de chutes manuais.

---

## Reflexão

Unir IA generativa local e engenharia de dados mostrou que a naturalidade técnica vem da precisão: quando o modelo trabalha com contexto real, parâmetros controlados e validação, o resultado fica útil, verificável e próximo da forma como um engenheiro documenta um sistema na prática.
