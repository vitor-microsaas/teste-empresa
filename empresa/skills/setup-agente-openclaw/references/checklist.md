# Checklist — Setup de agente OpenClaw

## Checklist rápido

- Repo `nexo-labs-second-brain` clonado no workspace
- Arquivos canônicos em `agentes/<agente>/`
- Symlinks do workspace apontando para `nexo-labs-second-brain/agentes/<agente>/`
- `.env.example` criado
- `.env` ignorado por `.gitignore`
- `env.txt` removido
- `sync-github.md` revisado
- `git remote` sem token embutido na URL

## Para o agente Atlas

Caminho canônico:

```bash
/root/.openclaw/workspace/nexo-labs-second-brain/agentes/atlas/
```

Symlinks esperados no workspace:

```bash
AGENTS.md
HEARTBEAT.md
IDENTITY.md
MEMORY.md
SOUL.md
TOOLS.md
USER.md
memory/
```

Todos apontando para `nexo-labs-second-brain/agentes/atlas/...`
