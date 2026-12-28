<p align="center">
  <a href="https://strix.ai/">
    <img src="https://github.com/usestrix/.github/raw/main/imgs/cover.png" alt="Strix Banner" width="100%">
  </a>
</p>

<div align="center">

# Strix

### A ferramenta open-source de pentesting com IA. Hackers de IA autônomos que encontram e corrigem as vulnerabilidades do seu aplicativo.

<br/>


<a href="https://docs.strix.ai"><img src="https://img.shields.io/badge/Docs-docs.strix.ai-2b9246?style=for-the-badge&logo=gitbook&logoColor=white" alt="Docs"></a>
<a href="https://strix.ai"><img src="https://img.shields.io/badge/Website-strix.ai-f0f0f0?style=for-the-badge&logoColor=000000" alt="Website"></a>
[![](https://dcbadge.limes.pink/api/server/strix-ai)](https://discord.gg/strix-ai)

<a href="https://app.strix.ai?utm_source=github&utm_medium=readme&utm_content=badge_cloud"><img src="https://img.shields.io/badge/Strix%20Cloud-app.strix.ai-2b9246?style=for-the-badge&logoColor=white" alt="Strix Cloud"></a>
<a href="https://strix.ai/demo?utm_source=github&utm_medium=readme&utm_content=badge_demo"><img src="https://img.shields.io/badge/Try%20Strix%20Enterprise-555555?style=for-the-badge&logoColor=white" alt="Try Strix Enterprise"></a>

<a href="https://github.com/usestrix/strix"><img src="https://img.shields.io/github/stars/usestrix/strix?style=flat-square" alt="GitHub Stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-3b82f6?style=flat-square" alt="License"></a>
<a href="https://pypi.org/project/strix-agent/"><img src="https://img.shields.io/pypi/v/strix-agent?style=flat-square" alt="PyPI Version"></a>


<a href="https://discord.gg/strix-ai"><img src="https://github.com/usestrix/.github/raw/main/imgs/Discord.png" height="40" alt="Join Discord"></a>
<a href="https://x.com/strix_ai"><img src="https://github.com/usestrix/.github/raw/main/imgs/X.png" height="40" alt="Follow on X"></a>


<a href="https://trendshift.io/repositories/15362?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-15362" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/15362/weekly" alt="usestrix%2Fstrix | Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/15362" target="_blank"><img src="https://trendshift.io/api/badge/repositories/15362" alt="usestrix/strix | Trendshift" width="250" height="55"/></a>

</div>


> [!TIP]
> **Novo!** O Strix se integra perfeitamente ao GitHub Actions e pipelines CI/CD. Escaneie vulnerabilidades automaticamente a cada pull request e bloqueie código inseguro antes que chegue à produção - [Comece sem configuração](https://app.strix.ai?utm_source=github&utm_medium=readme&utm_content=tip_ci).

---


## Visão geral do Strix

O Strix são agentes autônomos de pentesting com IA que agem como hackers reais: executam seu código dinamicamente, encontram vulnerabilidades e validam-nas com prova de conceito. Criado para desenvolvedores e equipes de segurança que precisam de testes rápidos e precisos, sem a carga de pentesting manual ou os falsos positivos de ferramentas de análise estática.

**Capacidades principais:**

- **Conjunto completo de pentesting** - reconnaissance, exploitation e validação prontos para uso
- **Orquestração multi-agente** - equipes de pentesters de IA que colaboram e escala
- **Validação real de exploits** - PoCs funcionais, não falsos positivos como scanners legados
- **CLI oriented a desenvolvedores** - findings acionáveis com orientação de correção
- **Auto-fix e reports** - gera patches e reports de pentest prontos para conformidade


<br>


<div align="center">
  <a href="https://strix.ai">
    <img src=".github/screenshot.png" alt="Strix Demo" width="1000" style="border-radius: 16px;">
  </a>
</div>


## Casos de uso

- **Testes de segurança de aplicativos** - Detecte e valide vulnerabilidades críticas nos seus aplicativos
- **Pentesting rápido** - Faça pentests em horas, não semanas, com reports de conformidade
- **Automação de bug bounty** - Automatize pesquisas e gere PoCs para reports mais rápidos
- **Integração CI/CD** - Execute testes no CI/CD para bloquear vulnerabilidades antes da produção

## 🚀 Início rápido

**Pré-requisitos:**
- Docker (em execução)
- Uma chave de API de LLM de qualquer [provedor compatível](https://docs.strix.ai/llm-providers/overview) (OpenAI, Anthropic, Google etc.)

### Instalação e primeiro scan

```bash
# Install Strix
curl -sSL https://strix.ai/install | bash

# Configure your AI provider
export STRIX_LLM="vercel_ai_gateway/zai/glm-5.3"   # Vercel AI Gateway
# export STRIX_LLM="openrouter/z-ai/glm-5.3"       # OpenRouter
export LLM_API_KEY="your-api-key"

# Run your first security assessment
strix --target ./app-directory
```

> [!NOTE]
> O primeiro uso baixa automaticamente a imagem Docker do sandbox. Os resultados são salvos em `strix_runs/<run-name>`

### Atualização

```bash
# Self-update the standalone binary to the latest release
strix --update

# ...or re-run the installer
curl -sSL https://strix.ai/install | bash
```

Instalado com pipx, uv ou pip? `strix --update` mostra o comando de atualização correspondente (`pipx upgrade strix-agent`, `uv tool upgrade strix-agent`, `pip install --upgrade strix-agent`). O Strix também mostra um aviso com o comando correto quando há uma nova versão.

---

## Formas de executar o Strix

- **Open Source** - gratuito, executa localmente com Docker e sua própria chave de LLM. [Início rápido](https://docs.strix.ai/quickstart)
- **Strix Cloud** - sem configuração, findings validados, auto-fix com um clique e revisão de PRs. [Executar pentest →](https://app.strix.ai?intent=pentest&utm_source=github&utm_medium=readme&utm_content=table_cloud)
- **Enterprise** - SSO, reports prontos para conformidade, VPC ou deployment auto-hospedado. [Experimentar Strix Enterprise →](https://strix.ai/demo?utm_source=github&utm_medium=readme&utm_content=table_demo)

---

## ☁️ Strix Cloud

Experimente a plataforma Strix full-stack de pentesting em **[app.strix.ai](https://app.strix.ai?utm_source=github&utm_medium=readme&utm_content=cloud_heading)** - cadastre-se grátis, conecte seus repositórios e domínios e inicie um pentest em minutos.

- **Findings validados com PoCs** - cada vulnerabilidade inclui exploit de prova de conceito funcional e passos de reprodução
- **Auto-fix com um clique** - patches de segurança gerados por IA como pull requests prontos para merge
- **Pentesting contínuo** - scan دائم de vulnerabilidades que acompanha seus deployments
- **Integrações DevSecOps** - GitHub, GitLab, Bitbucket, Slack, Jira, Linear e pipelines CI/CD
- **Aprendizado contínuo** - IA que usa findings anteriores, se adapta ao código e reduz falsos positivos

[**Executar pentest →**](https://app.strix.ai?intent=pentest&utm_source=github&utm_medium=readme&utm_content=cloud_cta)

## 🏢 Enterprise

Receba a mesma experiência Strix com controles enterprise: SSO (SAML/OIDC), reports personalizados de pentest prontos para conformidade (SOC 2, ISO 27001, PCI DSS), suporte dedicado e SLA, opções de deployment (VPC ou auto-hospedado), suporte BYOK e agents de pentesting com IA adaptados ao seu ambiente.

[**Experimentar Strix Enterprise →**](https://strix.ai/demo?utm_source=github&utm_medium=readme&utm_content=enterprise_cta)

---

## 🤖 Use o Strix do seu coding agent

O Strix está pronto para agents. Dê a Claude Code, Cursor, Codex ou qualquer agent [compatível com SKILL.md](https://agentskills.io) a capacidade de executar pentests, corrigir findings e configurar scans de CI:

```bash
npx skills add usestrix/strix
```

Isso instala nove skills para executar pentests, corrigir findings e fazer scans de CI em código, apps web, APIs e OWASP Top 10. Agents podem usar o CLI local ou a cloud gerenciada com o mesmo motor.

Veja [`AGENTS.md`](AGENTS.md) para referência rápida, [docs.strix.ai/llms.txt](https://docs.strix.ai/llms.txt) para o CLI e [docs.app.strix.ai](https://docs.app.strix.ai) para a API.

---

## ✨ Funcionalidades

### Tools de pentesting agentic

Os agents do Strix vêm com um conjunto abrangente de segurança ofensiva - as mesmas tools usadas por pentesters profissionais e hackers ethis:

- **HTTP Interception Proxy** - Manipulação e análise completas de request/response com Caido
- **Browser Exploitation** - Browser automatizado para testar XSS, CSRF, clickjacking e auth bypass
- **Shell & Command Execution** - Terminal interativo para desenvolvimento e post-exploitation de exploits
- **Custom Exploit Runtime** - Sandbox Python para escrever e validar exploits de prova de conceito
- **Reconnaissance & OSINT** - Mapeamento automatizado da superfície de ataque, enumeração de subdomínios e fingerprinting
- **Static & Dynamic Code Analysis** - SAST + DAST para testes abrangentes de segurança
- **Vulnerability Knowledge Base** - Findings estruturados com scoring CVSS e classificação OWASP

### Scanner abrangente de vulnerabilidades

O Strix identifica, valida e explora uma ampla gama de vulnerabilidades no OWASP Top 10 e além:

- **Broken Access Control** - IDOR, privilege escalation, auth bypass
- **Injection Attacks** - SQL injection, NoSQL injection, OS command injection, SSTI
- **Server-Side Vulnerabilities** - SSRF, XXE, deserialização insegura, RCE
- **Client-Side Attacks** - XSS (stored/reflected/DOM), prototype pollution, CSRF
- **Business Logic Flaws** - Race conditions, manipulação de pagamentos, workflow bypass
- **Authentication & Session** - JWT attacks, session fixation, credential stuffing
- **Infrastructure & Cloud** - Misconfigurações, serviços expostos, problemas de cloud
- **API Security** - Broken authentication, mass assignment, rate limiting bypass

### Grafo de agents (pentesting multi-agente)

Orquestração multi-agente avançada para pentesting automatizado abrangente:

- **Distributed Pentesting** - Agents de IA especializados para recon, exploitation e post-exploitation
- **Scalable Security Testing** - Executar em paralelo em múltiplos targets para cobertura rápida e abrangente
- **Dynamic Coordination** - Agents compartilham descobertas, encadeiam vulnerabilidades e colaboram como red team

---

## 🖥️ Local Web Viewer

Cada scan grava resultados em disco enquanto executa. Abra-os em um dashboard local com um comando:

```bash
# Open the most recent run
strix view

# ...or open a specific run by name
strix view my-run-name

# Expose the viewer on all IPv4 interfaces at a fixed port
strix view --host 0.0.0.0 --port 8080 --no-open
```

O dashboard mostra findings, mapa ao vivo do time de agents e execuções anteriores. Nada sai da sua máquina e a UI já vem compilada. `strix view` escuta em `127.0.0.1` e imprime um link com token que concede acesso à execução, então compartilhe com cuidado.

Veja a [documentação do viewer](https://docs.strix.ai/usage/viewer) para as opções e acesso de outra máquina.

---

## Exemplos de uso

### Uso básico

```bash
# Scan a local codebase
strix --target ./app-directory

# Security review of a GitHub repository
strix --target https://github.com/org/repo

# Black-box web application assessment
strix --target https://your-app.com
```

### API Testing (OpenAPI / Swagger / Postman)

Aponte o Strix a um contrato de API e ele testa todos os endpoints declarados, sem
precisar discover by crawling. Combine a spec com a base URL ao vivo para o
agent saber onde enviar tráfego:

```bash
# OpenAPI / Swagger file, Postman export, or a live collection by id
strix --target ./openapi.yaml --target https://api.your-app.com
strix --target postman://<collection-uuid> --target https://api.your-app.com
```


### Cenários avançados de teste

```bash
# Grey-box authenticated testing
strix --target https://your-app.com --instruction "Perform authenticated testing using credentials: user:pass"

# Multi-target testing (source code + deployed app)
strix -t https://github.com/org/app -t https://your-app.com

# Targets from a file, one target per non-empty, non-comment line
strix --target-list ./targets.txt
```

Veja a [referência CLI](https://docs.strix.ai/usage/cli) para todas as opções, incluindo scan modes, diff scope, instruction files e budgets.

### Modo headless

Execute o Strix programaticamente sem UI interativa com `-n/--non-interactive` - ideal para servidores e jobs automatizados. O CLI imprime findings em tempo real e o report final antes de sair. Sai com código não-zero quando há vulnerabilidades.

```bash
strix -n --target https://your-app.com
```

### CI/CD (GitHub Actions)

O Strix pode ser adicionado ao pipeline para executar um teste de segurança em pull requests com um workflow leve de GitHub Actions:

```yaml
name: strix-penetration-test

on:
  pull_request:

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0

      - name: Install Strix
        run: curl -sSL https://strix.ai/install | bash

      - name: Run Strix
        env:
          STRIX_LLM: ${{ secrets.STRIX_LLM }}
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}

        run: strix -n -t ./ --scan-mode quick
```

> [!TIP]
> Em runs de PR no CI, o Strix limita automaticamente quick reviews aos arquivos alterados; por isso o
> checkout acima busca todo o histórico. Veja a
> [documentação CI/CD](https://docs.strix.ai/integrations/github-actions) para detalhes.

### Configuration

```bash
export STRIX_LLM="vercel_ai_gateway/zai/glm-5.3"   # Vercel AI Gateway
# export STRIX_LLM="openrouter/z-ai/glm-5.3"       # OpenRouter
export LLM_API_KEY="your-api-key"

# Optional
export LLM_API_BASE="your-api-base-url"  # if using a local model, e.g. Ollama, LMStudio
```

> [!NOTE]
> O Strix salva automaticamente sua configuração em `~/.strix/cli-config.json`, então você não precisa reentrá-la a cada execução.
> Veja a [referência de configuração](https://docs.strix.ai/advanced/configuration) para cada variável de ambiente.

#### Entre com assinatura ChatGPT

Em vez de uma chave de APImetered, você pode executar o Strix na sua assinatura ChatGPT Plus/Pro:

```bash
strix auth login chatgpt             # sign in with your ChatGPT account
export STRIX_LLM="chatgpt/gpt-5.4"   # chatgpt/<model> runs on the subscription
strix auth status                    # show the active sign-in, or logout to forget it
```

#### Use a plataforma gerenciada: `strix cloud`

Execute scans em [app.strix.ai](https://app.strix.ai) pelo terminal, sem Docker ou chave de LLM:

```bash
strix cloud login                                  # browser sign-in, one credential per install
strix cloud scans start --source . --yes --wait    # scan local code, approving the upload
strix cloud scans start --engagement-type live_test --domain-ids <uuid> --wait
strix cloud vulns list --severity critical
```

Toda operação da [REST API](https://docs.app.strix.ai) tem um comando correspondente `strix cloud <resource> <verb>`. Execute `strix cloud` para listar resources e adicione `help` a um resource para listar verbos. A saída é JSON quando stdout não é terminal ou com `--json`. Downloads binários são exceção: redirecione os bytes brutos ou combine `--output FILE --json` para metadados.

Veja a [documentação cloud CLI](https://docs.strix.ai/cloud/cli) para scopes, workspaces, billing e opções de upload.

#### Conecte seus próprios servidores MCP

O Strix pode conectar aos servidores Model Context Protocol (MCP) que você lista e expor suas tools ao agent durante uma execução. Crie `~/.strix/mcp-servers.json` com uma lista JSON de servidores locais `stdio` ou remotos `http`:

```json
[
  {
    "name": "github",
    "transport": "http",
    "url": "https://api.githubcopilot.com/mcp/",
    "auth": { "kind": "bearer", "token": "your-token" },
    "allowed_tools": ["list_issues"]
  }
]
```

As tools de cada servidor são namespaced por `name`, por exemplo `github_list_issues`. Veja a [documentação MCP](https://docs.strix.ai/integrations/mcp) para schema completo, filtro de tools e servidores `stdio`.

**Modelos recomendados para melhores resultados:**

- [Z.ai GLM-5.3 on Vercel AI Gateway](https://vercel.com/ai-gateway/models/glm-5.3) - `vercel_ai_gateway/zai/glm-5.3` (recommended)
- [Z.ai GLM-5.3 on OpenRouter](https://openrouter.ai/z-ai/glm-5.3) - `openrouter/z-ai/glm-5.3` (recommended)
- [DeepSeek V4.1 Flash on OpenRouter](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017) - `openrouter/deepseek/deepseek-v4.1-flash-1017`
- [OpenAI GPT-6.1 Sol](https://openai.com/api/) - `openai/gpt-6.1-sol` (needs [Daybreak](https://openai.com/daybreak/) access)
- [Anthropic Claude Opus 5.5](https://claude.com/platform/api) - `anthropic/claude-opus-5-5` (needs [CVP](https://support.claude.com/en/articles/14604842-cyber-verification-program) access)
- [Google Gemini 4 Argon](https://cloud.google.com/vertex-ai) - `vertex_ai/gemini-4-argon` (needs [Fairwind](https://deepmind.google/fairwind-program/) access)
- [DeepSeek V4 Pro](https://platform.deepseek.com) - `deepseek/deepseek-v4-pro`
- [Moonshot Kimi K3.1 Pro](https://platform.kimi.ai) - `moonshot/kimi-k3.1-pro`

Veja a [documentação de LLM Providers](https://docs.strix.ai/llm-providers/overview) para todos os provedores, incluindo Vertex AI, Bedrock, Azure e modelos locais.

## Documentação

Documentação completa em **[docs.strix.ai](https://docs.strix.ai)** - incluindo guias detalhados de uso, integrações CI/CD, skills e configuração avançada.

## Contribuindo

Bem-vindos contributions de código, docs e novas skills - consulte nosso [Contributing Guide](https://docs.strix.ai/contributing) para começar ou abra um [pull request](https://github.com/usestrix/strix/pulls)/[issue](https://github.com/usestrix/strix/issues).

## Entre na nossa comunidade

Dúvidas? Encontrou bug? Quer contribuir? **[Entre no nosso Discord!](https://discord.gg/strix-ai)**

## Apoie o projeto

**Gosta do Strix?** Dê uma ⭐ no GitHub!

## Agradecimentos

O Strix se apoia no trabalho incrível de projetos open-source como [LiteLLM](https://github.com/BerriAI/litellm), [Caido](https://github.com/caido/caido), [Nuclei](https://github.com/projectdiscovery/nuclei), [Playwright](https://github.com/microsoft/playwright) e [Bubble Tea](https://github.com/charmbracelet/bubbletea). Muito obrigado aos maintainers!


> [!WARNING]
> **Somente uso autorizado.** O Strix testa ativamente os targets indicados; execute-o somente em sistemas que você possui ou tem **permissão explícita por escrito** para testar, dentro do escopo acordado. Testes não autorizados são ilegais na maioria das jurisdições.
> Você é responsável por obter autorização e cumprir a lei. O Strix é fornecido "as is", sem garantia ou responsabilidade por mau uso.

</div>
