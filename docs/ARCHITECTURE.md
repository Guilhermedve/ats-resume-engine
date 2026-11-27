# Arquitetura Técnica — ATS Resume Engine (Windows Desktop)

## 1. Estrutura do Repositório

```text
ats-resume-engine/
├── src/                     # Frontend React + TypeScript (UI no WebView2)
├── src-tauri/               # Shell nativo Tauri v2 (IPC, Vault FS, Windows Credential Manager, Sidecars)
│   └── binaries/            # Binários sidecar empacotados no build (analyzer-py.exe, tectonic.exe)
├── engine-py/               # Motor Python CLI sob demanda (0 MB de RAM quando ocioso)
│   ├── parser/              # Extração linear bruta de PDF e detecção de quebras estruturais
│   ├── scorer/              # Cálculo determinístico e offline do ATS Index (0-100)
│   ├── github_enricher/     # Coleta pública via GitHub REST API (README, árvores, stacks reais)
│   └── ai/                  # Interface AIProvider (Gemini, OpenAI-compatible, futuro Cloud Gateway)
├── packages/
│   └── templates/           # Templates LaTeX padrão ATS (10pt / 11pt / 12pt)
└── docs/                    # Especificações de arquitetura e contratos
```

## 2. Estrutura do Vault Local do Usuário (Estilo Obsidian)

O usuário seleciona qualquer pasta local (ex.: `Documentos/MeusCurriculos/`, sincronizável com Git ou Google Drive). **Nenhuma chave de API é salva nesta pasta.**

```text
MeusCurriculos/
├── profile.json                         # Perfil Mestre (contato, resumo base, experiências, projetos, stacks, cursos, idiomas)
└── vagas/
    └── 2026-11-empresa-analista-infra/
        ├── job.md                       # Descrição original da vaga colada pelo usuário
        ├── analysis.json                # Resultado determinístico do ATS Index + alertas + sugestões aceitas
        ├── resume_tailored.json         # Snapshot isolado do currículo adaptado para esta vaga
        ├── curriculo.tex                # Código LaTeX limpo (compatível com Overleaf)
        └── curriculo.pdf                # PDF final compilado localmente em exata 1 página A4
```

## 3. Segurança Local e Credenciais

1. **Proteção de API Keys (BYOK):**
   - Chaves da Gemini API, OpenAI, Groq ou OpenRouter são gravadas exclusivamente no **Windows Credential Manager** (via crate `keyring` no Tauri Core) e passadas ao processo efêmero Python apenas em memória/variável de processo durante a chamada.
2. **Isolamento na Compilação LaTeX (`tectonic.exe`):**
   - Todo texto vindo do JSON passa por sanitizador estrito de caracteres especiais LaTeX (`%`, `&`, `$`, `#`, `_`, `{`, `}`, `~`, `^`, `\`).
   - O `tectonic.exe` é invocado em modo seguro (`-Z shell-escape=false` / `--untrusted`) restrito ao diretório da vaga.
3. **Abstração `AIProvider` (Preparação para Futuro Plano Pago):**
   - `GeminiProvider` (API direta Google AI Studio)
   - `OpenAICompatibleProvider` (`base_url` + `api_key` + `model` — atende OpenAI, Groq, OpenRouter e Ollama `http://localhost:11434/v1`)
   - `GatewayProvider` (reservado para futura assinatura SaaS sem refatorar fluxos de UI ou domínio)
