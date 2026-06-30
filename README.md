# Guia de instalação — MCP do Figma (`figma-developer-mcp`)

Guia passo a passo para subir localmente o servidor **[figma-developer-mcp](https://github.com/GLips/Figma-Context-MCP)** e conectá-lo a um cliente que suporte MCP (Claude Code, Cursor, etc.).

O servidor roda **localmente** e se conecta ao Figma usando uma **chave de API individual** de cada usuário.

---

## 1. Pré-requisitos

- **Node.js** (≥ 18) e npm instalados
- Acesso ao Figma
- Uma **`FIGMA_API_KEY`** própria (Personal Access Token)
- Um cliente que suporte MCP

Valide o Node:

```bash
node -v
npm -v
```

Se os dois respondem com uma versão, o ambiente está pronto.

---

## 2. Gerar a chave do Figma

1. Acesse o Figma → ícone da conta → **Settings**
2. Aba **Security** → **Personal access tokens** → **Generate new token**
3. Copie o token (formato `figd_...`). Ele só aparece uma vez.

> ⚠️ **Nunca compartilhe sua chave** nem use a de outra pessoa. Se uma chave for exposta em arquivo, chat ou repositório, **revogue-a e gere outra**.

---

## 3. Instalar o servidor

### Opção A — sem instalar (npx)

Útil para testar rápido:

```bash
npx -y figma-developer-mcp --help
```

### Opção B — instalação global

```bash
npm install -g figma-developer-mcp
figma-developer-mcp --version
```

Descubra o caminho do binário (você vai precisar dele na config):

```bash
which figma-developer-mcp
# macOS Homebrew:  /opt/homebrew/bin/figma-developer-mcp
# nvm:             ~/.nvm/versions/node/<versão>/bin/figma-developer-mcp
# Linux/npm:       /usr/local/bin/figma-developer-mcp
```

---

## 4. Configurar no cliente MCP

> 💡 Muitos clientes MCP iniciam o servidor **sem** o seu `PATH` de shell. Por isso, prefira apontar o **caminho completo** do binário (saída do `which` acima) em vez de só `figma-developer-mcp`.

### Formato genérico (`mcpServers`)

```json
{
  "mcpServers": {
    "figma": {
      "command": "/CAMINHO/COMPLETO/figma-developer-mcp",
      "args": ["--figma-api-key=SUA_CHAVE", "--stdio"]
    }
  }
}
```

### Alternativa com npx (sem instalar global)

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp", "--figma-api-key=SUA_CHAVE", "--stdio"]
    }
  }
}
```

### Claude Code (via CLI)

```bash
claude mcp add figma --scope user -- /CAMINHO/COMPLETO/figma-developer-mcp --figma-api-key=SUA_CHAVE --stdio
```

A única coisa que cada pessoa troca é **`SUA_CHAVE`**.

---

## 5. Flags úteis

Veja todas com `figma-developer-mcp --help`. As mais comuns:

| Flag | Para quê |
|------|----------|
| `--figma-api-key <key>` | Personal Access Token do Figma |
| `--stdio` | Modo stdio (obrigatório para clientes MCP) |
| `--image-dir <dir>` | Pasta de destino dos downloads de imagem |
| `--no-telemetry` | Desliga a telemetria (ligada por padrão) |
| `--format tree\|yaml\|json` | Formato de saída dos dados de design |

Para desligar telemetria também serve a env `DO_NOT_TRACK=1`.

---

## 6. Testar

1. Salve a config e **reinicie o cliente MCP**.
2. Confirme que o servidor `figma` aparece como conectado.

**Teste da chave** (independe do cliente) — deve retornar `HTTP 200`:

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" \
  -H "X-Figma-Token: SUA_CHAVE" https://api.figma.com/v1/me
```

- `200` → chave válida ✅
- `403` → chave inválida/revogada

**Teste ponta a ponta:** peça ao cliente algo como *"pegue os dados deste arquivo Figma: <URL>"*. Se vierem dados reais, está tudo funcionando.

---

## 7. Diagnóstico rápido

| Sintoma | Causa provável |
|---|---|
| `command not found` | binário não instalado ou `PATH` errado — use o caminho completo |
| Cliente não conecta | caminho do `command` errado na config |
| Conecta mas dá erro de auth | chave inválida (o `curl` acima dá 403) |
| Tools não aparecem | faltou reiniciar o cliente |

---

## Licença

MIT. Este é apenas um guia; o servidor `figma-developer-mcp` tem licença própria.
