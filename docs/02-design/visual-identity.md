# HabitUp — Identidade Visual

> **Fase:** Fase 2 — UI/UX Design  
> **Direção escolhida:** **Direção A — Foco Limpo (Estética Lavanda & Roxo)**  
> **Status:** Base aprovada para prototipagem no Figma (sem Dev Mode — plano gratuito)  
> **Slogan oficial:** *"Construa hábitos melhores, um dia de cada vez."*  
> **Documento relacionado:** [design-system.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/02-design/design-system.md)

---

## 1. Personalidade e Referências Visuais

A identidade visual do HabitUp une **foco em métricas e clareza visual** com uma estética **calma, moderna e acolhedora em tons de lavanda e roxo**, adaptada das referências enviadas:

- **Atmosfera leve e arejada:** fundo branco com leve toque lavanda (`#F6F5FC`), cards brancos limpos com cantos bem arredondados (`16px` a `24px`), bordas muito sutis e sombras quase imperceptíveis.
- **Hierarquia por preenchimento suave:** itens ativos de navegação e hábitos concluídos ganham fundo lavanda suave + ícone/check em roxo profundo — fácil de escanear em segundos tanto no mobile quanto no desktop.
- **Botões e badges em formato *pill*:** ações primárias (`+ Novo hábito`), badges de categoria e filtros com bordas totalmente arredondadas (`9999px`).
- **Dark mode confortável:** tons de ameixa/ardósia profundos (em vez de preto puro `#000000`), mantendo o caráter roxo da marca para longas sessões de estudo à noite.

> **Atenção ao escopo do MVP:** as imagens de referência contêm elementos que **não fazem parte do MVP** (ranking/*leaderboard*, recompensas, dicas, equilíbrio mente/corpo/energia, sono, subtarefas, mapa de calor, cronômetro e seção *"Algum dia"*). Inspire-se apenas no **estilo visual, paleta, espaçamento e acabamento dos cards** — mantenha apenas as telas e funcionalidades definidas em [requirements.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/01-product/requirements.md).

---

## 2. Princípio de Acessibilidade para Tons Lavanda

Tons de lavanda muito claros com texto branco ficam bonitos em mockups estáticos, mas **falham em contraste (WCAG AA < 4,5:1)** no uso real. Por isso adotamos uma regra simples:

- **Lavanda claro (`#EDE9FE`, `#DDD6FE`, `#C4B5FD`):** usado apenas em **fundos de destaque suave, bordas, trilhos de progresso e círculos de calendário**, sempre acompanhado de **texto roxo escuro ou grafite-indigo**.
- **Roxo principal (`#6D5BD0` / `#5B46D4`):** usado em **botões primários, checkboxes concluídos e ações principais com texto branco**, garantindo leitura nítida (WCAG AA).
- **Nunca depender apenas da cor:** estados como *concluído*, *erro* e *streak* sempre combinam cor + ícone ou texto.

---

## 3. Paleta de Cores (Tokens Semânticos)

| Token CSS / Figma | Light Mode | Dark Mode | Aplicação |
| :--- | :--- | :--- | :--- |
| `bg/canvas` | `#F6F5FC` | `#110F1F` | Fundo geral da página |
| `bg/surface` | `#FFFFFF` | `#1C1830` | Cards, modais, sidebar, inputs |
| `bg/surface-subtle` | `#EFEDF9` | `#272242` | Hover de linhas, trilho de barra de progresso |
| `bg/header-tint` | `#ECE9FE` → `#F6F5FC` | `#1D1738` → `#110F1F` | Gradiente sutil opcional no topo mobile |
| `border/default` | `#E6E2F5` | `#332C54` | Bordas de cards, divisórias e inputs |
| `border/strong` | `#CFC7EC` | `#4A4075` | Borda em hover/foco suave |
| `text/primary` | `#1E1B3A` | `#F3F1FC` | Títulos, nomes de hábitos, KPIs |
| `text/secondary` | `#575279` | `#B4AED1` | Subtítulos, labels, datas e objetivos |
| `text/muted` | `#6E6991` | `#968FB8` | Placeholders e dias desabilitados |
| `brand/primary` | `#6D5BD0` | `#A799F5` | Botão principal, check concluído, link ativo |
| `brand/primary-hover` | `#5B46D4` | `#9180F0` | Hover do botão principal |
| `brand/on-primary` | `#FFFFFF` | `#110F1F` | Texto/ícone sobre `brand/primary` |
| `brand/soft` | `#EDE9FE` | `#2E2656` | Fundo de aba ativa, hábito concluído, badge |
| `brand/soft-border` | `#C4B5FD` | `#5A4A9E` | Borda suave de destaque (ex.: dia de hoje) |
| `brand/soft-text` | `#3B2F7E` | `#DDD6FE` | Texto/ícone sobre `brand/soft` |
| `status/success` | `#047857` | `#34D399` | Feedback positivo e metas concluídas (100%) |
| `status/success-soft` | `#ECFDF5` | `#064E3B` | Fundo de alerta/toast de sucesso |
| `status/warning` | `#B45309` | `#FBBF24` | *Streak* ativo (ícone de chama) e atenção |
| `status/warning-soft` | `#FFFBEB` | `#451A03` | Fundo de badge de *streak* |
| `status/danger` | `#DC2626` | `#F87171` | Ações destrutivas (excluir) e erros de validação |
| `status/danger-soft` | `#FEF2F2` | `#450A0A` | Fundo de alerta/erro |

> **Gradiente sutil da marca (uso moderado):** `linear-gradient(135deg, #6D5BD0 0%, #8B7AE6 100%)` apenas em elementos de destaque (ex.: hero da landing page ou topo mobile), nunca atrás de textos longos.

### Cores Selecionáveis para Hábitos (`RF-11`)
Grade fixa de **8 cores equilibradas** para personalização dos hábitos pelo usuário:
- Roxo `#6D5BD0` · Índigo `#4F46E5` · Azul `#2563EB` · Ciano `#0891B2`
- Esmeralda `#047857` · Âmbar `#D97706` · Rosa `#DB2777` · Coral `#EA580C`

---

## 4. Tipografia

Fontes gratuitas disponíveis no **Google Fonts** e nativamente no **Figma**:

- **Títulos e marca:** `Plus Jakarta Sans` (traz ar moderno, geométrico e amigável — lembra o espírito das referências).
- **Corpo, UI e formulários:** `Inter` (excelente legibilidade em telas pequenas e métricas).
- **Números de métricas (`tabular-nums`):** ativar `font-variant-numeric: tabular-nums` em KPIs (`3/5`, `78%`), *streaks* (`12 dias`) e células do calendário.

| Estilo | Tamanho (Desktop / Mobile) | Peso | Line Height | Uso |
| :--- | :--- | :--- | :--- | :--- |
| `Display / Landing` | `40px` / `32px` | Bold (700) | `120%` | Título principal da landing page |
| `Heading / H1` | `28px` / `24px` | Bold (700) | `125%` | Saudação e títulos de tela |
| `Heading / H2` | `20px` / `18px` | SemiBold (600) | `130%` | Títulos de seção e modais |
| `Heading / H3` | `16px` / `16px` | SemiBold (600) | `140%` | Nome do hábito no card |
| `Metric / KPI` | `32px` / `28px` | Bold (700) | `110%` | `X/Y`, taxa semanal `%`, *streak* |
| `Body / Regular` | `16px` / `16px` | Regular (400) | `150%` | Textos, objetivos e inputs (evita zoom no iOS) |
| `Body / Small` | `14px` / `14px` | Regular/Medium | `145%` | Subtítulos, labels e metadados |
| `Caption` | `12px` / `12px` | Medium (500) | `135%` | Dias da semana (`SEG–DOM`), badges |

---

## 5. Iconografia

- **Biblioteca recomendada:** **Lucide Icons** (plugin gratuito no Figma e suporte simples no Angular).
- **Estilo:** traço (*stroke*) uniforme de `1.75px` ou `2px`, cantos arredondados (`rounded caps/joins`), tamanho padrão `20px` (dentro de container quadrado arredondado `40px×40px` ou círculo).
