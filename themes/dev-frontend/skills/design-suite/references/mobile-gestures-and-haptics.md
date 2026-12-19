# Mobile Gestures, Conflict-Free Touch Hierarchy & Haptics

Padrões validados para apps web/PWA/híbridos (React + Framer Motion + Vaul) com sensação nativa sem conflitos entre gestos.

## 1. Hierarquia de Gestos Sem Conflito (Regra de Ouro)

**Nunca combine swipe horizontal global de troca de página com swipe-actions em cards ou calendários.** Quando um app possui cards arrastáveis ou calendários horizontais, remova o swipe global entre abas e adote zonas exclusivas:

| Gesto | Zona / Condição de Disparo | Regra Anti-Conflito |
| :--- | :--- | :--- |
| **Scroll vertical** | Corpo da página | Sempre tem prioridade se `|dy| > 8px && |dy| >= |dx|` antes do travamento horizontal. |
| **Swipe Actions em Cards** | Corpo do card (`< 768px` apenas) | Só trava em `x` se `|dx| > 10px && |dx| > |dy| * 1.35` e houver ação naquela direção; chama `e.stopPropagation()` e marca `data-swipe-row`. Inativo em mouse/desktop. |
| **Edge-Swipe (Menu Lateral)** | Borda extrema da tela (`<= 28px`) | Ignora se `overlay/modal/drawer` aberto ou toque em `[data-swipe-row]` / `[data-no-swipe]` / inputs. Exige `|dx| > 44px && |dx| > |dy| * 1.5`. |
| **Pull-to-Refresh** | Topo do container (`scrollTop <= 0`) | Exige `dy > 10px && |dx| <= dy * 0.65`, `overscroll-behavior-y: contain` no `<main>`, resistência elástica (`damped = (dy - 10) * 0.48`) e cancela imediatamente se o gesto virar horizontal. |
| **Bottom Sheets (`vaul`)** | Modais em `< 640px` | Todo modal responsivo vira `Drawer.Root` arrastável para baixo com alça superior (*drag handle*) no mobile e dialog centralizado no desktop (`>= 640px`). |
| **Long-Press Contextual** | Cards densos (ex.: Kanban) | Timer `~420ms` que **tolera micro-tremores** (`dx <= 10px && dy <= 10px`); cancelar em qualquer `touchmove` de 1px quebra o gesto em telas capacitivas. |
| **Tap-to-Top** | Aba já ativa na `BottomNav` | Tocar na aba ativa faz `scrollTo({ top: 0, behavior: 'smooth' })`. |

## 2. Micro-Interações & Feedback Háptico

- **Acessibilidade obrigatória:** Envolver a raiz da aplicação com `<MotionConfig reducedMotion="user">` e zerar `--duration-*` em `@media (prefers-reduced-motion: reduce)`.
- **Haptics seguro (`navigator.vibrate`):** Sempre encapsular com checagem de suporte + `prefers-reduced-motion` + `try/catch` (no-op silencioso no desktop e iOS Safari):
  - `tap`: `8ms` (troca de aba, toggle de permissão, clique tátil)
  - `selection`: `6ms` (cruzar threshold de pull-to-refresh ou swipe-action)
  - `success`: `[10, 32, 14]` (dar baixa, marcar presença, salvar)
  - `warning`: `[18, 42, 18]` (erro de validação, exclusão)
- **Indicadores deslizantes (`layoutId`):** Usar mola curta (`stiffness: 520, damping: 36`) na `BottomNav`, sub-abas, segmented controls e tabs de login.
- **Feedback visual completo:**
  - `error-shake` (`translate3d(±5px, 0, 0)`, 320ms) em banners/campos inválidos.
  - Checkmark SVG com `pathLength: 0 -> 1` em checkboxes de permissão e presença.
  - Skeleton shimmer no `Suspense` fallback de rotas lazy em vez de spinner solto.
  - Slide direcional (`x: dir * ±22px`) em calendários acompanhando mês anterior/próximo.
  - Banner de feedback com barra de progresso (`scaleX: 1 -> 0`) para auto-dismiss.
