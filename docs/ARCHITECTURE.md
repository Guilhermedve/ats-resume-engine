# Arquitetura e Contratos — ATS Resume Engine

## 1. Visão Geral dos Módulos

```text
ats-resume-engine/
├── apps/
│   ├── api/                 # Node.js + TypeScript: upload, rate-limit, filas BullMQ, SSE/polling
│   ├── analyzer-py/         # Python + FastAPI: parser linear de PDF e cálculo determinístico do ATS Index
│   ├── latex-worker/        # Worker isolado p/ compilação segura de .tex -> .pdf (1 página)
│   └── web/                 # React + TypeScript: comparador "Visão do Robô", score e preview PDF
├── packages/
│   └── templates/           # Templates LaTeX padrão ATS (10pt/11pt/12pt)
└── infra/                   # Dockerfiles, políticas de sandbox e workflows CI/CD
```

## 2. Regras de Segurança na Compilação LaTeX
Compilar código `.tex` exige isolamento rigoroso contra leitura arbitrária de arquivos (`\input{/etc/passwd}`) e execução remota (`\write18`):
- Execução com `--no-shell-escape` obrigatório;
- Container efêmero com `--network none`, `--read-only` rootfs (exceto `/work` em `tmpfs`), `--cpus="0.5"`, `--memory="256m"` e `--pids-limit=64`;
- Sanitização e escape obrigatório de caracteres especiais LaTeX (`%`, `&`, `$`, `#`, `_`, `{`, `}`, `~`, `^`, `\`) antes da interpolação no template;
- Timeout máximo de compilação de 15 segundos por job.

## 3. Contrato do ATS Index (Determinístico)
Toda análise deve retornar um JSON auditável explicando exatamente o porquê de cada ponto ganho ou perdido:
- `total_score`: `0..100`
- `breakdown`:
  - `keyword_match` (`0..40`): `matched_keywords[]`, `missing_required[]`, `missing_nice_to_have[]`
  - `structural_ats` (`0..25`): `page_count`, `reading_order_warnings[]`, `missing_standard_dates[]`, `broken_placeholders[]`
  - `xyz_impact` (`0..20`): `passive_verbs_found[]`, `quantified_bullets_ratio`, `action_verbs_score`
  - `role_fit` (`0..15`): `sections_order_ok`, `language_requirements_met`
