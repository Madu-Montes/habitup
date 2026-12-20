# HabitUp — Design System e Guia de Prototipagem (Figma Free)

> **Fase:** Fase 2 — UI/UX Design  
> **Status:** Base aprovada para execução dos protótipos no Figma  
> **Fluxo Figma:** **Plano Gratuito (sem Dev Mode)**  
> **Identidade visual:** [visual-identity.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/02-design/visual-identity.md)

---

## 1. Espaçamento, Grid e Bordas

### 1.1 Escala de Espaçamento (múltiplos de `4px`)
`4` · `8` · `12` · `16` · `20` · `24` · `32` · `40` · `48` · `64`

| Token | Valor | Uso típico |
| :--- | :---: | :--- |
| `space/1` | `4px` | Espaço mínimo entre ícone e label pequeno |
| `space/2` | `8px` | Gap interno de badges, entre título e subtítulo |
| `space/3` | `12px` | Gap entre itens mobile e elementos de formulário |
| `space/4` | `16px` | Padding de cards compactos / margem lateral mobile |
| `space/5` | `20px` | Padding de cards de hábito no desktop |
| `space/6` | `24px` | Padding de KPI cards/modais e gap entre seções |
| `space/8` | `32px` | Margem externa do conteúdo desktop |
| `space/12` | `48px` | Separação de blocos na landing page |

### 1.2 Grid Responsivo (Frames do Figma)
- **Desktop:** `1440×900px` · `12 columns` · Margin `32px` (área central máx. `1120px`) · Gutter `24px`.
- **Tablet (referência de adaptação):** `768×1024px` · `8 columns` · Margin `24px` · Gutter `16px`.
- **Mobile:** `390×844px` · `4 columns` · Margin `16px` · Gutter `12px`.

### 1.3 Raios de Borda (*Border Radius*)
| Token | Valor | Uso |
| :--- | :---: | :--- |
| `radius/sm` | `10px` | Inputs, selects e botões secundários |
| `radius/md` | `16px` | Cards de hábito, alertas e linhas de lista |
| `radius/lg` | `24px` | KPI cards, container principal e modais |
| `radius/full` | `9999px` | Botão `+ Novo hábito`, nav pills, badges, checks circulares |

### 1.4 Elevação / Sombras
- **Light Mode:** sombra bem suave em cards/modais (`0px 4px 20px rgba(30, 27, 58, 0.05)`) + borda `1px` `border/default`.
- **Dark Mode:** priorize borda `1px` `border/default` em vez de sombras fortes.

---

## 2. Inventário de Componentes Principais

### 2.1 Componentes Base
- **`Button`:** `Primary` (pill, `brand/primary`), `Secondary` (contorno `border/default`), `Ghost`, `Danger` (`status/danger`), `Google OAuth` · estados: `Default`, `Hover`, `Focus`, `Disabled`, `Loading` · altura mínima mobile: **`44px`**.
- **`Input` / `Textarea`:** `Default`, `Focus`, `Filled`, `Error`, `Disabled` + label superior + texto auxiliar/erro.
- **`Select` / `Dropdown`:** categorias e seleções simples.
- **`Segmented Control`:** alternância `Binário | Quantitativo` e `Claro | Escuro`.
- **`Badge`:** categoria (ponto colorido + texto) e *streak* (`🔥 12 dias`).
- **`Progress Bar`:** barra arredondada (`radius/full`) para progresso diário `X/Y`, taxa semanal e hábito quantitativo (máximo **100%**).

### 2.2 Navegação e Feedback
- **`Sidebar Item` (Desktop):** estado `Default` e `Active` (pill preenchida com `brand/soft` + texto `brand/soft-text`).
- **`Bottom Nav Item` (Mobile):** `Início`, `+ Novo` (botão circular central em `brand/primary`), `Perfil`.
- **`Modal / Dialog` (Desktop) e `Bottom Sheet` (Mobile):** criação/edição de hábito e confirmação destrutiva de exclusão.
- **`Toast / Alert`:** sucesso, atenção e erro.
- **`Empty State` e `Skeleton`:** primeiro acesso sem hábitos e carregamento de dados.

### 2.3 Componentes de Domínio (HabitUp)
- **`KPI Card`:** `Concluídos Hoje (X/Y)` e `Taxa Semanal (%)` com barra de progresso e `tabular-nums`.
- **`Habit Card — Binário`:**
  - *Pendente:* fundo `bg/surface`, borda `border/default`, ícone suave, círculo de check vazio.
  - *Concluído:* fundo `brand/soft`, ícone de check em círculo `brand/primary` com ✓ branco (ou `brand/on-primary` no dark mode).
  - Contém: nome curto, objetivo opcional, badge de categoria, badge de *streak*, menu `⋮` (Calendário / Editar / Excluir).
- **`Habit Card — Quantitativo`:** mesma base + valor `1,5 / 2,0 L (75%)` + barra até `100%` + input rápido / botão `+1` / botão concluir rápido (travado em `100%`).
- **`Color Picker` (8 cores)** e **`Icon Picker` (Lucide)**.
- **`Category Creator`:** ação inline `+ Criar nova categoria` no formulário de hábito.
- **`Monthly Habit Calendar`:** grade fixa `SEG → DOM` com **5 estados de célula**:
  1. Concluído (círculo preenchido na cor do hábito + contraste acessível)
  2. Não concluído (após a criação do hábito — tom neutro)
  3. **Hoje** (borda `2px` `brand/primary` / `brand/soft-border`)
  4. Anterior à criação (apagado / neutro)
  5. Dia futuro (apenas leitura / desabilitado)

---

## 3. Navegação e Telas do MVP

### Rotas
- **Públicas:** `/` (Landing), `/entrar`, `/cadastro`, `/confirmar-email`, `/recuperar-senha`, `/redefinir-senha`
- **Privadas:** `/dashboard`, `/habitos/:id` (página dedicada com calendário mensal do hábito, *streak* atual e recorde), `/perfil`
- **Overlays (Modal / Bottom Sheet):** Criar/Editar Hábito, Criar Nova Categoria, Confirmar Exclusão de Hábito, Confirmar Exclusão de Conta.

### Checklist de Telas para Prototipar no Figma
- [ ] Landing Page (Desktop + Mobile)
- [ ] Login e Cadastro — com botão Google (Desktop + Mobile)
- [ ] Confirmar e-mail / Recuperar senha / Redefinir senha
- [ ] Dashboard com hábitos (Desktop + Mobile — Light + Dark)
- [ ] Dashboard *Empty State* (Desktop + Mobile)
- [ ] Modal / Sheet Criar e Editar Hábito — Binário e Quantitativo (com `+ Nova categoria`)
- [ ] Detalhe do Hábito `/habitos/:id` com Calendário Mensal (Desktop + Mobile — Light + Dark)
- [ ] Modal Confirmar Exclusão de Hábito
- [ ] Perfil — nome, tema claro/escuro e excluir conta (Desktop + Mobile — Light + Dark)
- [ ] Modal Confirmar Exclusão de Conta

---

## 4. Como Organizar o Figma Gratuito (sem Dev Mode)

Como o **Dev Mode** e múltiplos *Modes* de Variables não estão disponíveis no plano gratuito, use este fluxo enxuto que entrega o mesmo resultado profissional:

### 4.1 Páginas do Arquivo Figma
1. `00 — Capa & Notas` (nome, slogan, status e legenda das cores/regras)
2. `01 — Fundações` (paleta Light + paleta Dark, tipografia, grid, raios e sombras)
3. `02 — Componentes` (todos os componentes reutilizáveis com variantes)
4. `03 — UI Desktop (1440px)` (telas completas)
5. `04 — UI Mobile (390px)` (telas completas)
6. `05 — Protótipo` (ou conexões diretas entre os frames)

### 4.2 Estilos em vez de múltiplos *Modes* de Variables
- Crie **Color Styles** organizados com barras:
  - `Light / bg-canvas`, `Light / bg-surface`, `Light / brand-primary`, `Light / brand-soft`, etc.
  - `Dark / bg-canvas`, `Dark / bg-surface`, `Dark / brand-primary`, `Dark / brand-soft`, etc.
- Crie **Text Styles** (`Display / Landing`, `Heading / H1`, `Metric / KPI`, `Body / Regular`, etc.).
- Crie **Effect Styles** (`Shadow / Card Light`, `Shadow / Modal`).
- Use **Auto Layout (`Shift + A`)** em tudo, com **`Fill container`** e **`Hug contents`** sempre que possível.

### 4.3 Substituindo o Dev Mode na Prática (Handoff gratuito)
- **Medir distâncias e paddings:** no modo de edição/design normal, selecione um elemento e segure **`Alt` (Windows)** ou **`Option` (Mac)** passando o mouse sobre os vizinhos para ver exatamente os pixels.
- **Consultar valores:** o painel direito (**Design**) já exibe fonte, tamanho, peso, `line-height`, `border-radius`, `padding`, `gap` e código hexadecimal/estilo da cor.
- **Documentar regras de negócio:** coloque um pequeno frame amarelo/roxo suave chamado **`Notas de Regra`** ao lado das telas no Figma para anotar comportamentos que não aparecem no desenho:
  - *"Limite máximo 100% no quantitativo (`RN-02`)"*
  - *"Dias passados e futuros somente leitura (`RN-03`)"*
  - *"Ativar `tabular-nums` nos números"*
  - *"Altura mínima de toque: `44px` no mobile"*
- **Fonte única da verdade para o Angular:** na Fase 4 (Desenvolvimento), vamos transformar diretamente as tabelas de [visual-identity.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/02-design/visual-identity.md) em **CSS Custom Properties (`:root` e `[data-theme="dark"]`)**.

### 4.4 Ordem Sugerida para Você Construir no Figma
1. Monte a página **`01 — Fundações`** (copiando os hexadecimais e fontes de [visual-identity.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/02-design/visual-identity.md)).
2. Crie apenas os **5 componentes essenciais** primeiro: `Button`, `Input`, `Badge`, `KPI Card` e `Habit Card` (Pendente e Concluído).
3. Desenhe **1 Dashboard Desktop + 1 Dashboard Mobile** (Light e Dark).
4. Replique a linguagem visual para Landing, Auth, `/habitos/:id` (Calendário) e Perfil.
5. Conecte os fluxos principais no modo **`Prototype`** e teste clicando no botão **Play**.

---

## 5. Checklist de Revisão Antes da Fase 3 (Arquitetura) / Fase 4 (Angular)
- [ ] Contraste legível tanto no tema **claro** quanto no **escuro** (sem texto branco sobre lavanda claro).
- [ ] Estados de erro, carregamento (*skeleton*) e vazio (*empty state*) contemplados.
- [ ] Nenhum item fora do MVP copiado das referências (sem ranking, recompensas, heatmap unificado, etc.).
- [ ] Navegação completa no protótipo clicável (Landing → Login → Dashboard → Hábito/Calendário → Perfil → Modais de exclusão).
- [ ] Layout testado nas larguras `1440px` (Desktop) e `390px` (Mobile).
