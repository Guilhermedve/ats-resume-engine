# ATS Resume Engine (Windows Local-First Desktop)

Aplicativo nativo leve para **Windows** (**Tauri v2 + Python CLI sob demanda + Tectonic LaTeX**) para análise determinística de currículos contra sistemas **ATS**, gestão local de carreira em arquivos abertos (**estilo Obsidian**) e geração instantânea de currículos PDF de **1 página** com **BYOK (Bring Your Own Key)**.

> **Zero custo de nuvem, zero lock-in e 100% privacidade local:** seus currículos, histórico de vagas e PDFs nunca saem da sua máquina. O cálculo do **ATS Index** roda 100% offline, e sua chave de API de IA (opcional) fica protegida no **Cofre de Credenciais nativo do Windows**.

---

## Arquitetura Local-First (Baixo Consumo de Recursos)

```mermaid
flowchart LR
    UI["Tauri v2 UI (React/TS no WebView2 ~60MB RAM)"] <-->|Comandos IPC| CORE["Tauri Core (Rust)"]
    CORE <-->|Leitura/Escrita Aberta| VAULT[("Pasta Local do Usuário (JSON + Markdown)")]
    CORE <-->|DPAPI / CredMan| CRED["Windows Credential Manager (API Keys)"]
    CORE -->|Execução Sob Demanda (0 MB ocioso)| PY["Engine Python CLI (Parser PDF + ATS Index + GitHub API)"]
    PY <-->|Opcional BYOK / Futuro Gateway| LLM["AIProvider (Gemini / OpenAI / Groq / Ollama)"]
    CORE -->|Compilação Sob Demanda| TEC["Tectonic.exe Embutido (.tex -> .pdf 1 Página)"]
```

---

## Principais Funcionalidades

1. **Vault Local Estilo Obsidian (Backup Fácil via Git/Drive):**
   - O usuário escolhe uma pasta local onde fica seu **Perfil Mestre (`profile.json`)** e subpastas isoladas por candidatura (`vagas/2026-11-empresa-cargo/` com descrição da vaga, diagnóstico ATS, `.tex` e `.pdf`).
2. **Importação Inteligente de Perfil Mestre (PDF + GitHub Público):**
   - Importe seu currículo antigo e/ou PDF do LinkedIn + informe opcionalmente seu usuário do GitHub para extrair arquitetura real dos seus repositórios públicos, sempre passando por uma **tela de revisão/diff** antes de gravar no perfil.
3. **Simulador "Visão Real do Robô ATS" + Index Offline (0–100):**
   - Funciona **mesmo sem chave de API**: extrai o fluxo linear bruto do PDF (evidenciando quebras de colunas/tabelas) e calcula uma nota determinística dividida em:
     - **40%** — Match técnico com a vaga (keywords exatas + similaridade TF-IDF);
     - **25%** — Legibilidade estrutural ATS (coluna única, datas `Mês/AAAA`, placeholders e 1 página);
     - **20%** — Autonomia e impacto **XYZ** (verbos de ação vs. passivos + presença de métricas);
     - **15%** — Aderência de escopo, certificações e idiomas.
4. **BYOK Flexível + Preparado para Gateway Futuro:**
   - Suporte nativo à **Google Gemini API** (com *free tier*), qualquer endpoint **compatível com OpenAI** (`OpenAI`, `Groq`, `OpenRouter`, **`Ollama` local**) e arquitetura `AIProvider` desacoplada pronta para futuro plano Cloud/Pro.
5. **Compilação LaTeX Nativa sem Instalar MiKTeX (`tectonic.exe`):**
   - Gera o `.pdf` real em **1 página A4** direto no Windows (com ajuste tipográfico automático caso passe por poucas linhas) e também exporta o `.tex` limpo para o **Overleaf**.
6. **Distribuição e Auto-Update Grátis:**
   - Instalador leve gerado no **GitHub Actions (`windows-latest`)** e distribuído com atualização automática via **GitHub Releases**.

---

## Stack Tecnológica

- **Shell Nativo Windows:** Tauri v2 (WebView2 nativo + acesso seguro ao Windows Credential Manager).
- **Interface:** React, TypeScript, Vite, Tailwind CSS.
- **Motor ATS & Enriquecimento:** Python 3.12+ (empacotado como sidecar CLI sob demanda via PyInstaller), `pypdf` / `pdfminer.six`, Scikit-Learn, Pytest.
- **Motor Tipográfico:** LaTeX via `tectonic.exe` portátil embutido (`--untrusted` / sem shell-escape).
- **CI/CD & Releases:** GitHub Actions (`windows-latest`) + Tauri Updater (`latest.json` no GitHub Releases).

---

## Roadmap por Etapas

Veja os detalhes técnicos e critérios de aceite nas [**Issues**](../../issues) e [**Milestones**](../../milestones):

- **Etapa 1:** Fundação Tauri v2 + Sidecar Python sob Demanda + Vault Local (JSON/Markdown)
- **Etapa 2:** Motor Python Offline (Parser Linear PDF + ATS Index Determinístico + GitHub Enricher)
- **Etapa 3:** Cofre de Credenciais do Windows + Integração IA (BYOK) + Fluxo de Revisão/Diff XYZ
- **Etapa 4:** Compilador LaTeX Portátil (`tectonic.exe`) + Garantia Automática de 1 Página A4
- **Etapa 5:** Interface Desktop Completa + Pipeline GitHub Releases & Auto-Updater
