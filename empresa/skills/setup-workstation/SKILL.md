---
name: setup-workstation
description: >
  Configura a estação de trabalho LOCAL de uma pessoa — o layout `~/nexo-labs/` com os repos
  de cérebro (time / diretoria / pessoal) lado a lado + symlinks de skills
  (`sync-empresa`, `cerebro`, etc.) em `~/nexo-labs/.claude/skills/` pra virarem
  slash commands no Claude Code. Interativa, faz perguntas, não clona nada sem confirmar.
  Use quando: novo membro/diretor acabou de clonar o primeiro repo e está na máquina
  dele sem o layout montado; quando a pessoa trocou de máquina; ou quando
  `~/nexo-labs/.claude/skills/` não existe.
  Palavras-chave: estação de trabalho, workstation, layout local, primeira máquina,
  máquina nova, ~/brains, symlinks, slash commands.
---

# setup-workstation — Layout local `~/nexo-labs/`

> **Não confundir** com `setup-estacao-pessoal` (essa cria `inbox/{slug}/` dentro de um cérebro coletivo — é atômica, escopo repo). `setup-workstation` é um nível acima: configura a **máquina local** — clona os cérebros certos, organiza em `~/nexo-labs/`, e habilita as slash commands do Claude Code.

## O que faz (resumo)

1. Detecta papel da pessoa (membro do time / sócio-diretor).
2. Garante `~/nexo-labs/` com os repos certos lado a lado.
3. Cria `~/nexo-labs/.claude/skills/` com symlinks pras skills (`sync-empresa`, `cerebro`, etc.) pra virarem slash commands.
4. Invoca `setup-estacao-pessoal` em cada cérebro coletivo aplicável.
5. Confirma e instrui o usuário a reiniciar o Claude Code.

## Quando usar

- **Primeira máquina.** Pessoa acabou de clonar `nexo-labs-second-brain` em algum lugar e ainda não tem `~/nexo-labs/` montado.
- **Máquina nova.** Identidade (`~/.cowork/nexo-labs-identity`) pode existir no Cowork mas esta máquina local está crua.
- **Layout quebrado.** `~/nexo-labs/.claude/skills/` foi apagado; slash commands sumiram.

## Quando **não** usar

- Já tem `~/nexo-labs/` com os repos aplicáveis e `.claude/skills/` com os symlinks → não rodar.
- Só quer criar `inbox/{slug}/` num repo coletivo → use `setup-estacao-pessoal` direto.
- Pessoa ainda não entende o modelo dos cérebros → use `onboarding-membro-time` ou `onboarding-diretor` primeiro (eles invocam esta skill como parte do fluxo).

## Pré-condições

- [ ] Acesso GitHub aos repos aplicáveis (time sempre; diretoria se sócio; pessoal se sócio)
- [ ] Git configurado (`git config --global user.name/email`)
- [ ] Claude Code instalado
- [ ] `gh` CLI instalado e autenticado (`gh auth status`) — se faltar, sinalizar: `brew install gh && gh auth login`

## Fluxo — 7 passos

### Passo 1 — Perguntar papel

Uma pergunta só:

> _"Qual seu papel na Nexo Labs? (1) membro do time, (2) sócio-diretor"_

Salva como `PAPEL=time` ou `PAPEL=diretor`. Isso define quantos repos vai ter.

| Papel | Repos que vai usar |
|-------|--------------------|
| `time` | só `nexo-labs-second-brain` |
| `diretor` | `nexo-labs-second-brain` + `nexo-labs-diretoria` + cérebro pessoal |

### Passo 2 — Descobrir localização atual do `nexo-labs-second-brain`

O usuário acabou de rodar esta skill de dentro de um clone do `nexo-labs-second-brain`. Detectar via:

```bash
git -C . rev-parse --show-toplevel
```

Chamar esse path de `$TEAM_PATH`. Se não for uma pasta direta filha de `$HOME/nexo-labs/`, avisar que o layout recomendado é `$HOME/nexo-labs/empresa` e perguntar:

> _"O repo tá em `$TEAM_PATH`. Quer que eu mova pra `~/nexo-labs/empresa` (recomendado) ou deixar onde está e usar symlink?"_

Defaults aceitáveis:
- **Mover** (se a pasta atual não tem nada mais importante)
- **Symlink** (`~/nexo-labs/empresa` → path atual) se ele não quer mover

Criar `~/nexo-labs/` se não existir. **Nunca apagar** pasta existente sem confirmar.

### Passo 3 — (Só `PAPEL=diretor`) Clonar diretoria

Checar se `$HOME/nexo-labs/diretoria` já existe. Se não:

```bash
gh repo clone nexo-labs/nexo-labs-diretoria "$HOME/nexo-labs/diretoria"
```

Se falhar (sem permissão), mostrar URL e pedir pra pessoa falar com o CTO solo.

### Passo 4 — (Só `PAPEL=diretor`) Clonar cérebro pessoal

Perguntar:

> _"Você já tem cérebro pessoal clonado de `template-second-brain-pessoal`? Se sim, qual é a URL do repo? (ex: `github.com/{seu-user}/{seu-nome}-second-brain`) Se não, posso te ajudar a criar a partir do template."_

- **Já tem** → clonar em `$HOME/nexo-labs/pessoal`
- **Não tem** → orientar:
  1. Fork do template pessoal pra conta pessoal dele (`gh repo fork` ou via web)
  2. Clone do fork em `$HOME/nexo-labs/pessoal`
  3. Rodar `inicializar-cerebro` lá dentro (preenche placeholders)

Armazenar path em `$PESSOAL_PATH`.

### Passo 5 — Criar symlinks de slash commands

Symlinks vêm de **2 fontes diferentes**, dependendo do papel:

| Skill | Fonte | Quem recebe |
|-------|-------|-------------|
| `/cerebro`, `/sync-empresa` | `nexo-labs-second-brain/empresa/skills/{cerebro,sync-empresa}/` | **Todos** (time + diretor) |
| `/sync-pessoal` (alias `/save`) | `{pessoal}/empresa/skills/sync-pessoal/` | **Só diretor** (cérebro pessoal clonado) |
| `/sync-diretoria` | `nexo-labs-diretoria/empresa/skills/sync-diretoria/` | **Só diretor** (cérebro diretoria clonado) |

Membros do time precisam de `/sync-empresa` pra cumprir o fluxo canônico (`empresa/contexto/FLUXO-CAPTURA.md`) — sem essa skill, o membro fica forçado a fazer push direto, que é anti-padrão. A skill vive em `empresa/skills/sync-empresa/` deste cérebro coletivo, então o symlink aponta direto pra cá.

Diretor herda as do time e adicionalmente recebe `/sync-pessoal` (do cérebro pessoal) e `/sync-diretoria` (do cérebro diretoria) — cada skill vive no repo de destino. Triggers em linguagem natural ("salva", "guarda", "comita") só são aceitos por `/sync-pessoal`; cross-brain (`/sync-empresa`, `/sync-diretoria`) exige invocação explícita pra evitar mandar pra repo errado.

```bash
mkdir -p "$HOME/nexo-labs/.claude/skills"

# 1) Skills do cérebro do TIME — /cerebro, /sync-empresa (todos ganham)
TEAM_SKILLS="$HOME/nexo-labs/empresa/empresa/skills"
for skill in cerebro sync-empresa; do
  if [ -d "$TEAM_SKILLS/$skill" ]; then
    ln -sfn "$TEAM_SKILLS/$skill" "$HOME/nexo-labs/.claude/skills/$skill"
    echo "✓ $skill (do cérebro do time)"
  else
    echo "⚠️ $skill não existe em $TEAM_SKILLS — cérebro do time desatualizado?"
  fi
done

# 2) /sync-pessoal — só diretor com cérebro pessoal clonado
if [ "$PAPEL" = "diretor" ] && [ -d "$PESSOAL_PATH/empresa/skills/sync-pessoal" ]; then
  ln -sfn "$PESSOAL_PATH/empresa/skills/sync-pessoal" "$HOME/nexo-labs/.claude/skills/sync-pessoal"
  echo "✓ sync-pessoal (do cérebro pessoal)"
fi

# 3) /sync-diretoria — só diretor com cérebro diretoria clonado
DIRETORIA_SKILLS="$HOME/nexo-labs/diretoria/empresa/skills"
if [ "$PAPEL" = "diretor" ] && [ -d "$DIRETORIA_SKILLS/sync-diretoria" ]; then
  ln -sfn "$DIRETORIA_SKILLS/sync-diretoria" "$HOME/nexo-labs/.claude/skills/sync-diretoria"
  echo "✓ sync-diretoria (do cérebro diretoria)"
fi

# 4) Skills extras do cérebro PESSOAL — só diretor, sem sobrescrever as do time/empresa/diretoria
if [ "$PAPEL" = "diretor" ] && [ -d "$PESSOAL_PATH/empresa/skills" ]; then
  for d in "$PESSOAL_PATH/empresa/skills/"*/; do
    skill=$(basename "$d")
    [ -e "$HOME/nexo-labs/.claude/skills/$skill" ] && continue  # respeita symlinks já criados
    ln -sfn "$d" "$HOME/nexo-labs/.claude/skills/$skill"
    echo "✓ $skill (do cérebro pessoal — extra)"
  done
fi
```

O objetivo é o Claude Code descobrir as skills como slash commands quando a sessão é aberta em `~/nexo-labs/`. **Resultado:**
- Membro do time → `/cerebro`, `/sync-empresa` (suficiente pro fluxo canônico)
- Sócio-diretor → idem + `/sync-pessoal` (alias `/save`) + `/sync-diretoria` + skills extras do pessoal (não sobrescreve)

### Passo 6 — Invocar `setup-estacao-pessoal` em cada coletivo

- Sempre: rodar `setup-estacao-pessoal` em `$HOME/nexo-labs/empresa`
- Se `PAPEL=diretor`: rodar também em `$HOME/nexo-labs/diretoria`

Cada invocação cria `inbox/{slug}/` e salva `~/.cowork/nexo-labs-identity` / `~/.cowork/nexo-labs-diretoria-identity`.

### Passo 7 — Confirmar e instruir reinício

Reportar em 1 bloco:

```
✓ ~/nexo-labs/ montado com N repos
✓ symlinks de skills em ~/nexo-labs/.claude/skills/ ({lista})
✓ inbox/{slug}/ criado em {time} [e {diretoria}]

Próximo passo: sair do Claude Code, abrir de novo em `~/nexo-labs/`.
  cd ~/brains
  claude
No primeiro turno, rode /cerebro — carrega os CLAUDE.md dos cérebros
em paralelo e confirma que os contextos estão ativos. Durante o dia,
use /sync-empresa pra publicar capturas no inbox da empresa em staging
(diretor: também /sync-pessoal pra flush local + /sync-diretoria pra
material sensível).
```

## Idempotência

Esta skill é idempotente: detecta o que já existe e não sobrescreve. Seguro rodar de novo depois de uma queda parcial.

## Flags de erro

- **`~/nexo-labs/` já existe mas não é uma pasta** → parar e avisar
- **`gh` não instalado** → sugerir `brew install gh && gh auth login`
- **Repo sem permissão** → não tentar clonar com URL com token hardcoded; mostrar só o URL público e pedir pra pessoa resolver acesso antes
- **Symlink destino ocupado por arquivo real** → mostrar path e pedir confirmação antes de sobrescrever

## Notas

- Esta skill **não edita** nenhum arquivo canônico em `empresa/` ou `areas/` do cérebro do time — opera fora do repo (em `~/nexo-labs/` e `~/.cowork/`).
- Pra adicionar/atualizar a skill no template, o canal é proposta canônica em `inbox/{slug}/` com sidecar `tipo: proposta-canonica`.
- Claude Code **não carrega CLAUDE.md em subpastas automaticamente** — só lê do cwd e pastas pai. Por isso a recomendação é abrir o Claude Code em `~/nexo-labs/` (e não dentro de um repo específico) pra que os `CLAUDE.md` dos cérebros sejam todos acessíveis.

## Relação com skills existentes

| Skill | Relação |
|-------|---------|
| `onboarding-membro-time` | Passa a invocar `setup-workstation` no passo de criar estação |
| `onboarding-diretor` (diretoria) | Passa a invocar `setup-workstation` no passo de clonar repos |
| `setup-estacao-pessoal` | É **invocada por** `setup-workstation` em cada coletivo |
| `setup-agente-openclaw` | Complementar — cuida do OpenClaw do agente geral do cérebro (Atlas). Separada desta skill. |
