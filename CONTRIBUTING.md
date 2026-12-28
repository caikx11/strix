# Contribuindo para o Strix

Obrigado pelo interesse em contribuir para o Strix! Este guia ajudará você a começar com desenvolvimento e contribuções.

## 🚀 Development Setup

### Pré-requisitos

- Python 3.12+
- Último patch Go 1.24.x (somente para desenvolvimento Bubble Tea TUI e artefatos de release)
- Docker (em execução)
- [uv](https://docs.astral.sh/uv/) (para dependency management)
- Git

### Local Development

1. **Clone o repositório**
   ```bash
   git clone https://github.com/usestrix/strix.git
   cd strix
   ```

2. **Instale development dependencies**
   ```bash
   make setup-dev

   # ou manualmente:
   uv sync
   uv run pre-commit install
   ```

3. **Configure seu LLM provider**
   ```bash
   export STRIX_LLM="openrouter/z-ai/glm-5.3"   # ou vercel_ai_gateway/zai/glm-5.3
   export LLM_API_KEY="your-api-key"
   ```

4. **Execute o Strix em development mode**
   ```bash
   uv run strix --target https://example.com
   ```

## 📚 Contributing Skills

Skills são specialized knowledge packages que enhance agent capabilities. Veja [strix/skills/README.md](strix/skills/README.md) para detailed guidelines.

### Quick Guide

1. **Choose the right category** (`/vulnerabilities`, `/frameworks`, `/technologies` etc.)
2. **Crie um** `.md` file com seu skill content
3. **Include practical examples** - Working payloads, commands ou test cases
4. **Provide validation methods** - How to confirm findings e avoid false positives
5. **Submit via PR** com clear description

## 🔧 Contributing Code

### Pull Request Process

1. **Crie uma issue primeiro** - Descreva problem ou feature
2. **Fork e branch** - Work from `main` branch
3. **Faça suas mudanças** - Follow existing code style
4. **Escreva/atualize testes** - Ensure coverage para new features
5. **Execute quality checks** - `make check-all` should pass
6. **Envie PR** - Link to issue e provide context

### PR Guidelines

- **Clear description** - Explain what e why
- **Small, focused changes** - One feature/fix per PR
- **Include examples** - Show before/after behavior
- **Update documentation** - Se adding features
- **Pass all checks** - Tests, linting, type checking

### Code Style

- Follow PEP 8 com 100-character line limit
- Use type hints para all functions
- Write docstrings para public methods
- Keep functions focused e small
- Use meaningful variable names

## 🐛 Reporting Issues

Quando reporting bugs, please include:

- Python version e OS
- Strix version
- LLMs being used
- Traceback completo do erro
- Passos para reproduzir
- Comportamento esperado vs real

## 💡 Feature Requests

We welcome feature ideas! Please:

- Verifique os issues existentes primeiro
- Descreva o caso de uso claramente
- Explique por que beneficiaria os usuários
- Considere a abordagem de implementação
- Esteja aberto a discussão

## 🖥️ Local viewer SPA

`strix view` serves prebuilt web UI whose source lives in
`strix/interface/viewer/frontend/` (a Vite + React project) e whose built output is
committed em `strix/interface/viewer/static/` e shipped no package. End users never
run JS build. Se você mudar algo em `strix/interface/viewer/frontend/`, rebuild
e commit output:

```bash
make viewer   # ou: cd strix/interface/viewer/frontend && npm ci && npm run build
```

Commit both source change e regenerated `strix/interface/viewer/static/`.

## Package builds

Instalações editáveis não precisam de Go; elas executam a TUI da fonte (`go run`).

Wheels sempre incluem sidecar Go correspondente e são específicos da plataforma:

```bash
make wheel
```

O build hook (`scripts/tui_sidecar_hook.py`) compila o sidecar, incorpora como
`strix/bin/strix-tui` e atribui a tag da plataforma atual. Requer Go
1.24.x ou newer e falha em vez de produzir wheel sem sidecar.
`scripts/build.sh` e `strix.spec` são igualmente estritos para releases frozen do PyInstaller.

## 🤝 Community

- **Discord**: [Join our community](https://discord.gg/strix-ai)
- **Issues**: [GitHub Issues](https://github.com/usestrix/strix/issues)

## ✨ Recognition

Valorizamos todas as contribuições! Os contribuidores serão:
- Listados nas notas de release
- Agradecidos no nosso Discord
- Adicionados à lista de contribuidores (em breve)

---

**Dúvidas?** Fale no [Discord](https://discord.gg/strix-ai) ou crie um issue. Estamos aqui para ajudar!
