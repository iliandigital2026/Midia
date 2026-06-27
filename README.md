# AutoHub Videos — Remotion

Vídeos para Instagram do AutoHub produzidos com [Remotion](https://remotion.dev).

## Pré-requisitos
- GitHub Codespace (Node.js 18+ já vem instalado)
- Nenhuma instalação local necessária

---

## Setup no Codespace

```bash
# 1. Clone ou faça upload desta pasta no seu repo do GitHub
# 2. Abra o Codespace (Code → Codespaces → Create codespace)

# 3. Instale as dependências
npm install

# 4. Inicie o preview (abre na porta 3000)
npm run preview
```

No Codespace, clique em **Ports → 3000 → Open in browser** para ver o preview.

---

## Renderizar o vídeo

```bash
# Render do vídeo AgentIA (15s, 1080×1920, MP4)
npm run render

# O arquivo aparece em: output/agentIA.mp4
```

Depois do render, baixe o arquivo `output/agentIA.mp4` e suba direto no Instagram como Reels.

---

## Vídeos disponíveis

| ID | Arquivo | Duração | Descrição |
|----|---------|---------|-----------|
| `AgentIA` | `src/AgentIA/AgentIA.tsx` | 15s | Agente IA respondendo pedido de autopeças no WhatsApp |

---

## Estrutura do projeto

```
src/
  index.ts          → Entry point do Remotion
  Root.tsx          → Registro de todas as Compositions
  AgentIA/
    AgentIA.tsx     → Vídeo: Agente IA no WhatsApp
output/             → MP4s renderizados (gerado automaticamente)
```

---

## Paleta de cores AutoHub

| Nome | Hex |
|------|-----|
| Laranja principal | `#F97316` |
| Laranja escuro | `#C2590A` |
| Fundo dark | `#0F172A` |
| Card surface | `#1E293B` |
| Texto branco | `#F8FAFC` |
| Texto muted | `#94A3B8` |
| WhatsApp green | `#25D366` |
