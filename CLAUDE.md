# AutoHub Vídeos — Remotion

Projeto de vídeos para Instagram do AutoHub, produzidos com Remotion no GitHub Codespaces.

---

## O produto

**AutoHub** é um SaaS para distribuidoras de autopeças no Brasil.

- Agente IA no WhatsApp que responde pedidos, consulta estoque e registra pedidos automaticamente
- Dashboard Kanban para gestão dos atendimentos (colunas: Aguardando Humano → Em Atendimento → Finalizado)
- Painel de métricas em tempo real
- Slogan: "Seus pedidos. Suas métricas. Seu controle."
- Persona do cliente: Carlos Alberto Mendes — dono de distribuidora, sobrecarregado, avesso à tecnologia

---

## Especificações técnicas

- **Formato:** 1080×1920 px (Instagram Reels e Stories, 9:16)
- **FPS:** 30
- **Duração padrão:** 15s (450 frames) a 30s (900 frames)
- **Framework:** Remotion 4 + React + TypeScript
- **Entry point:** `src/index.ts`
- **Compositions:** registradas em `src/Root.tsx`

---

## Paleta de cores

| Nome            | Hex       |
|-----------------|-----------|
| Laranja principal | `#F97316` |
| Laranja escuro  | `#C2590A` |
| Fundo dark      | `#0F172A` |
| Card surface    | `#1E293B` |
| Texto branco    | `#F8FAFC` |
| Texto muted     | `#94A3B8` |
| WhatsApp green  | `#25D366` |
| Bubble enviada  | `#005C4B` |

---

## Tipografia

- Fonte: `sans-serif` (padrão do sistema, sem Google Fonts no Remotion)
- Títulos: `fontWeight: 900`, `letterSpacing: -1` a `-2`
- Corpo: `fontWeight: 400`, `lineHeight: 1.5`

---

## Padrão de estrutura dos vídeos

Cada vídeo usa `<Sequence>` para dividir em 3 fases:

1. **Intro** (~60 frames / 2s) — Logo AutoHub animado com `spring()` entrando de baixo
2. **Conteúdo principal** (~300–780 frames) — Demo do produto, chat, Kanban, métricas etc.
3. **CTA final** (~90 frames / 3s) — Fundo dark, ícone pulsante, texto de impacto + botão WhatsApp

---

## Animações padrão

- Entradas: `spring({ frame, fps, config: { damping: 18, stiffness: 120 } })`
- Fade + slide: `interpolate(progress, [0, 1], [40, 0])` no `translateY`
- Pulse: `Math.sin((frame / fps) * Math.PI * 2)` interpolado entre 0.9 e 1.05
- Nunca usar CSS transitions — sempre `useCurrentFrame()` + `spring()` + `interpolate()`

---

## Comandos do projeto

```bash
# Instalar dependências
npm install

# Preview (abre na porta 3000)
npm run preview

# Render de um vídeo específico
npx remotion render NomeDoVideo output/nomeDoVideo.mp4

# Render de todos
npm run render:all
```

---

## Vídeos existentes

| ID | Arquivo | Duração | Descrição |
|----|---------|---------|-----------|
| `AgentIA` | `src/AgentIA/AgentIA.tsx` | 15s | Chat WhatsApp simulado: agente IA respondendo pedido de amortecedor Cofap pro Onix 2021 |

---

## Vídeos planejados

- `KanbanDemo` — Cards animados passando pelas colunas do dashboard
- `MetricasDash` — Painel de métricas com números crescendo (pedidos, receita, tempo de resposta)
- `AntesDepois` — Split screen: caos manual vs. AutoHub organizado
- `ROINumeros` — Calculadora de ROI animada: quanto o distribuidor perde sem automação
- `DepoimentoSimulado` — "Carlos Alberto" relatando o antes e depois

---

## Observações importantes

- Não usar `localStorage` nem `sessionStorage`
- Não usar Google Fonts (Remotion não suporta sem configuração extra)
- Cada novo vídeo = novo arquivo em `src/NomeDoVideo/NomeDoVideo.tsx` + nova `<Composition>` no `Root.tsx`
- Output sempre em `output/nomeDoVideo.mp4`
