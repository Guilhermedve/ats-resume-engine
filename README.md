# ATS Resume Engine

Motor de análise determinística de currículos para sistemas **ATS (Applicant Tracking Systems)** e compilação automatizada de PDF em **LaTeX** de página única em ambiente isolado (sandbox).

> **Objetivo do projeto:** ir além de "wrappers genéricos de LLM", combinando **extração real de texto como um robô ATS lê**, **cálculo auditável de índice de aderência à vaga**, **reescrita orientada à fórmula XYZ** e **geração segura de PDF em 1 página via containers efêmeros**.

---

## Arquitetura do Sistema

```mermaid
flowchart LR
    U["Cliente Web (React/TS)"] -->|Upload PDF + Vaga| API["API Core (Node.js / TypeScript)"]
    API -->|Enfileira Jobs| Q[("Redis + BullMQ")]
    Q -->|Job: Parse & Score| PY["ATS Analyzer Service (Python)"]
    PY -->|Texto Cru + ATS Index + Gaps| API
    Q -->|Job: Compile .tex| SBX["LaTeX Sandbox Worker (Docker --network none)"]
    SBX -->|PDF 1 Página Validado| STG[("Storage Temporário c/ TTL")]
    STG -->|Signed URL| U
```

---

## Diferenciais de Engenharia

1. **Simulador de Leitura Bruta ATS (Python):** Extrai o fluxo linear real de texto do PDF (sem OCR corretivo inicial) para demonstrar visualmente quebras causadas por layouts de múltiplas colunas, caixas de texto, tabelas e ícones.
2. **ATS Index Determinístico e Auditável (0–100):**
   - **40% — Match Técnico com a Vaga:** Cruzamento exato e semântico de hard skills, ferramentas e requisitos obrigatórios vs. desejáveis.
   - **25% — Legibilidade Estrutural ATS:** Validação de coluna única, ausência de artefatos quebrados, padronização de datas (`Mês/AAAA`), links válidos e limite estrito de **1 página**.
   - **20% — Impacto e Autonomia (Padrão XYZ):** Detecção de verbos passivos (*"apoiei"*, *"auxiliei"*) vs. verbos de *ownership* e presença de métricas quantificáveis (`%`, tempo, volume).
   - **15% — Aderência de Escopo e Idiomas:** Compatibilidade de senioridade, certificações e proficiência exigida.
3. **Reescrita Assistida sem Alucinação:** Sugestões pontuais por bullet point aplicando a fórmula **XYZ** (*Fez [X], medido por [Y], através de [Z]*) estritamente ancoradas nos fatos do currículo original.
4. **Compilação LaTeX em Sandbox Seguro:** Geração automatizada do PDF final a partir de template ATS em container Docker isolado (`--network none`, `--no-shell-escape`, limites estritos de CPU/RAM e timeout) com verificação automática de `page_count == 1`.
5. **Privacidade by Design (LGPD):** Armazenamento efêmero com expiração automática (TTL) de currículos enviados e PDFs gerados.

---

## Stack Planejada

- **ATS Parser & Scoring Engine:** Python 3.12+, FastAPI, `pypdf` / `pdfminer.six`, Scikit-Learn (TF-IDF / similaridade), Pytest.
- **API Core & Orquestração de Filas:** TypeScript, Node.js (NestJS), BullMQ, Redis.
- **Compilação Documental & Infra:** LaTeX (`tectonic` / `pdflatex`), Docker (containers isolados sem rede), GitHub Actions (CI/CD).
- **Frontend:** React, TypeScript, Vite, Tailwind CSS.

---

## Roadmap de Desenvolvimento

Acompanhe o progresso detalhado na aba [**Issues**](../../issues) e [**Milestones**](../../milestones):

- **Fase 1:** Fundação do Monorepo, Docker Compose e Contratos de Dados
- **Fase 2:** Motor Python de Extração Bruta ("Visão do Robô") e Cálculo Determinístico do ATS Index
- **Fase 3:** API Core em TypeScript, Filas Assíncronas (BullMQ/Redis) e Sugestões XYZ Estruturadas
- **Fase 4:** Worker de Compilação LaTeX em Container Isolado (Sandbox) + Validador de 1 Página
- **Fase 5:** Interface Web Interativa, Privacidade (TTL), CI/CD, Observabilidade e Deploy Cloud
