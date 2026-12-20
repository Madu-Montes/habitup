# HabitUp — Histórias de Usuário e Critérios de Aceite (MVP)

> **Fase:** Fase 1 — Discovery & Requirements Engineering  
> **Status:** Rascunho consolidado — aguardando revisão final antes da Fase 2  
> **Documento relacionado:** [requirements.md](file:///c:/Users/monte/OneDrive/Documentos/GitHub/habitup/docs/01-product/requirements.md)  
> **Formato dos critérios de aceite:** Dado / Quando / Então

---

## Índice de Épicos

1. [Épico 1 — Landing Page e Acesso Público](#épico-1--landing-page-e-acesso-público) (`US-01`)
2. [Épico 2 — Autenticação e Segurança](#épico-2--autenticação-e-segurança) (`US-02` a `US-06`)
3. [Épico 3 — Perfil e Preferências](#épico-3--perfil-e-preferências) (`US-07` a `US-09`)
4. [Épico 4 — Gestão de Hábitos e Categorias](#épico-4--gestão-de-hábitos-e-categorias) (`US-10` a `US-13`)
5. [Épico 5 — Registro Diário de Progresso](#épico-5--registro-diário-de-progresso) (`US-14` a `US-16`)
6. [Épico 6 — Dashboard, Calendário e Métricas](#épico-6--dashboard-calendário-e-métricas) (`US-17` a `US-19`)

---

## Épico 1 — Landing Page e Acesso Público

### US-01 — Conhecer o HabitUp na landing page
**Referências:** `RF-01`, `RNF-02`, `RNF-03`  
**Prioridade:** Must

> **Como** visitante,  
> **quero** acessar uma página inicial clara apresentando o HabitUp,  
> **para** entender sua proposta de valor e decidir criar uma conta ou entrar.

**Critérios de aceite:**
- **Dado** que sou um visitante não autenticado, **quando** acesso a URL pública do HabitUp, **então** visualizo a apresentação do produto, sua proposta de valor e o slogan *"Construa hábitos melhores, um dia de cada vez."* em PT-BR.
- **Dado** que estou na landing page, **quando** interajo com os botões principais, **então** sou direcionado para as telas de **Criar conta** ou **Entrar**.
- **Dado** que acesso em tela mobile ou desktop, **quando** a página é carregada, **então** o layout se adapta sem quebra visual ou rolagem horizontal indesejada.

---

## Épico 2 — Autenticação e Segurança

### US-02 — Criar conta com e-mail e senha
**Referências:** `RF-02`, `RF-04`, `RN-12`, `RNF-01`, `RNF-03`  
**Prioridade:** Must

> **Como** novo usuário,  
> **quero** me cadastrar com e-mail e senha,  
> **para** criar meu espaço pessoal seguro no HabitUp.

**Critérios de aceite:**
- **Dado** que estou na tela de cadastro, **quando** informo um e-mail válido e uma senha que atenda aos critérios mínimos de segurança, **então** a conta é criada e uma mensagem em PT-BR orienta a confirmar o e-mail recebido.
- **Dado** que a conta foi criada com e-mail e senha e ainda não foi confirmada, **quando** tento acessar o dashboard, **então** o acesso é bloqueado até que o e-mail seja confirmado.
- **Dado** que informo um e-mail inválido, já cadastrado ou senha fora do padrão, **quando** envio o formulário, **então** recebo uma mensagem de erro clara em PT-BR sem criar conta duplicada.

### US-03 — Entrar com e-mail e senha
**Referências:** `RF-02`, `RF-06`, `RN-12`, `RNF-01`  
**Prioridade:** Must

> **Como** usuário cadastrado,  
> **quero** entrar com meu e-mail e senha,  
> **para** acessar meus hábitos e acompanhar meu desempenho.

**Critérios de aceite:**
- **Dado** que possuo uma conta confirmada, **quando** informo e-mail e senha corretos, **então** sou autenticado e redirecionado ao meu dashboard.
- **Dado** que informo credenciais inválidas, **quando** tento entrar, **então** visualizo uma mensagem de erro clara em PT-BR e permaneço na tela de login.
- **Dado** que estou autenticado, **quando** recarrego a página, **então** minha sessão permanece ativa sem exigir novo login.

### US-04 — Entrar ou cadastrar com Google (OAuth)
**Referências:** `RF-03`, `RF-06`, `RNF-01`  
**Prioridade:** Must

> **Como** estudante,  
> **quero** entrar ou criar minha conta usando minha conta Google,  
> **para** começar a usar o HabitUp com menos fricção.

**Critérios de aceite:**
- **Dado** que estou na tela de login ou cadastro, **quando** clico em **Continuar com Google**, **então** sou direcionado ao fluxo oficial de autenticação do Google.
- **Dado** que autorizo o acesso no Google, **quando** retorno ao HabitUp, **então** minha sessão é iniciada e sou redirecionado ao meu dashboard pessoal.
- **Dado** que cancelo ou ocorre erro na autenticação do Google, **quando** retorno ao HabitUp, **então** permaneço na tela de login com uma mensagem de feedback em PT-BR.

### US-05 — Recuperar e redefinir senha
**Referências:** `RF-05`, `RNF-03`  
**Prioridade:** Must

> **Como** usuário que esqueceu a senha,  
> **quero** solicitar a recuperação por e-mail e definir uma nova senha,  
> **para** recuperar o acesso à minha conta.

**Critérios de aceite:**
- **Dado** que estou na tela de login, **quando** acesso **Esqueci minha senha** e informo meu e-mail, **então** o sistema envia um e-mail de redefinição e exibe confirmação em PT-BR.
- **Dado** que abro o link válido de redefinição de senha, **quando** informo e confirmo uma nova senha válida, **então** a senha é atualizada e consigo entrar com a nova credencial.
- **Dado** que o link está expirado ou inválido, **quando** tento usá-lo, **então** recebo orientação clara em PT-BR para solicitar um novo link.

### US-06 — Sair da conta e proteger rotas privadas
**Referências:** `RF-06`, `RN-13`, `RNF-01`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** encerrar minha sessão com segurança,  
> **para** proteger meus dados quando estiver em um dispositivo compartilhado.

**Critérios de aceite:**
- **Dado** que estou autenticado, **quando** aciono **Sair**, **então** minha sessão é encerrada e sou redirecionado para a página pública ou de login.
- **Dado** que não estou autenticado, **quando** tento acessar diretamente uma rota privada (ex.: dashboard, perfil ou calendário), **então** sou redirecionado para a tela de login sem visualizar dados privados.
- **Dado** que estou autenticado como Usuário A, **quando** qualquer consulta ou ação é realizada, **então** nunca visualizo ou modifico dados pertencentes ao Usuário B.

---

## Épico 3 — Perfil e Preferências

### US-07 — Editar nome de exibição
**Referências:** `RF-07`, `RNF-06`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** visualizar e editar meu nome de exibição,  
> **para** personalizar minha experiência no HabitUp.

**Critérios de aceite:**
- **Dado** que estou na tela de perfil, **quando** altero meu nome para um valor válido e salvo, **então** o novo nome é persistido no banco de dados e atualizado na interface.
- **Dado** que recarrego a página ou entro em outro dispositivo, **quando** acesso minha conta, **então** o nome atualizado continua sendo exibido.

### US-08 — Alternar tema claro e escuro
**Referências:** `RF-08`, `RNF-04`, `RNF-09`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** alternar entre tema claro e escuro,  
> **para** usar o aplicativo com conforto visual em diferentes ambientes.

**Critérios de aceite:**
- **Dado** que estou autenticado, **quando** alterno entre tema **claro** e **escuro**, **então** toda a interface atualiza imediatamente mantendo contraste legível.
- **Dado** que alterei o tema, **quando** faço novo login ou recarrego a página, **então** minha preferência salva é mantida.

### US-09 — Excluir a própria conta
**Referências:** `RF-09`, `RN-13`, `RNF-07`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** excluir definitivamente minha conta e todos os meus dados,  
> **para** ter controle total sobre minha privacidade.

**Critérios de aceite:**
- **Dado** que estou na tela de perfil, **quando** clico em **Excluir conta**, **então** é aberto um **modal de confirmação** explicando claramente que a ação é irreversível e apagará todos os hábitos e registros.
- **Dado** que o modal está aberto, **quando** cancelo ou fecho o modal, **então** minha conta e meus dados permanecem intactos.
- **Dado** que confirmo a exclusão no modal, **quando** a operação é concluída, **então** minha conta, meus hábitos, minhas categorias personalizadas e meus registros são removidos definitivamente, a sessão é encerrada e sou redirecionado para a página pública.

---

## Épico 4 — Gestão de Hábitos e Categorias

### US-10 — Criar hábito diário binário ou quantitativo
**Referências:** `RF-10`, `RF-11`, `RN-01`, `RN-02`, `RNF-06`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** criar um hábito diário binário ou quantitativo com nome, objetivo opcional, categoria, cor e ícone,  
> **para** estruturar e identificar facilmente minha rotina.

**Critérios de aceite:**
- **Dado** que estou no formulário de novo hábito, **quando** preencho nome curto, categoria, cor, ícone e tipo **binário** (com ou sem objetivo opcional) e salvo, **então** o hábito diário é persistido e exibido no dashboard.
- **Dado** que seleciono o tipo **quantitativo**, **quando** informo meta numérica maior que zero e unidade de medida (ex.: `2`, `L` ou `30`, `min`) e salvo, **então** o hábito é criado com a meta configurada.
- **Dado** que tento criar um hábito sem nome curto, ou um hábito quantitativo sem meta válida (`> 0`) ou sem unidade, **quando** envio o formulário, **então** a criação é impedida com mensagem de validação em PT-BR.

### US-11 — Criar categoria personalizada
**Referências:** `RF-12`, `RN-11`, `RNF-01`, `RNF-06`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** usar categorias pré-definidas ou criar minhas próprias categorias,  
> **para** organizar meus hábitos de acordo com a minha rotina de estudos e vida pessoal.

**Critérios de aceite:**
- **Dado** que estou criando ou editando um hábito (ou gerenciando categorias), **quando** visualizo as opções, **então** encontro as categorias pré-definidas (ex.: Saúde, Estudos, Espiritual, Produtividade, Bem-estar, Outro).
- **Dado** que crio uma categoria personalizada com nome válido, **quando** salvo, **então** ela fica persistida e disponível apenas para minha conta ao criar ou editar hábitos.
- **Dado** que outro usuário acessa o HabitUp, **quando** lista suas categorias, **então** não visualiza minhas categorias personalizadas.

### US-12 — Editar hábito existente
**Referências:** `RF-13`, `RN-09`, `RNF-06`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** editar os dados de um hábito existente,  
> **para** ajustar minha rotina conforme meus objetivos evoluem.

**Critérios de aceite:**
- **Dado** que possuo um hábito criado, **quando** altero nome, objetivo, categoria, cor, ícone ou meta quantitativa (mantendo valores válidos) e salvo, **então** as alterações são persistidas e refletidas na interface.
- **Dado** que edito a meta diária de um hábito quantitativo, **quando** consulto dias anteriores já concluídos, **então** o status de conclusão desses dias passados é preservado.

### US-13 — Excluir hábito definitivamente
**Referências:** `RF-14`, `RN-04`, `RN-05`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** excluir um hábito que não desejo mais acompanhar,  
> **para** manter meu painel limpo e focado.

**Critérios de aceite:**
- **Dado** que escolho excluir um hábito, **quando** clico em **Excluir**, **então** é exibido um **modal de confirmação** informando que o hábito e todo o seu histórico serão apagados definitivamente.
- **Dado** que cancelo no modal, **quando** fecho a janela, **então** o hábito e seu histórico permanecem intactos.
- **Dado** que confirmo a exclusão no modal, **quando** a ação é concluída, **então** o hábito e todos os seus registros deixam de existir e as estatísticas do dashboard (`X/Y` e taxa semanal) são recalculadas considerando apenas os hábitos restantes.

---

## Épico 5 — Registro Diário de Progresso

### US-14 — Concluir ou desmarcar hábito binário no dia atual
**Referências:** `RF-15`, `RN-02`, `RN-03`, `RN-07`, `RNF-04`, `RNF-10`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** marcar ou desmarcar um hábito binário como concluído hoje,  
> **para** registrar rapidamente o cumprimento da minha rotina.

**Critérios de aceite:**
- **Dado** que visualizo um hábito binário no dia atual, **quando** o marco como concluído, **então** o registro é persistido na data local atual, o status visual muda imediatamente e o indicador `X/Y`, a taxa semanal e o *streak* são atualizados.
- **Dado** que marquei um hábito binário hoje por engano, **quando** o desmarco ainda no dia atual, **então** o status volta para não concluído e as métricas e o *streak* são recalculados imediatamente.

### US-15 — Registrar progresso de hábito quantitativo no dia atual
**Referências:** `RF-16`, `RN-02`, `RN-03`, `RN-07`, `RNF-04`, `RNF-10`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** registrar meu progresso em hábitos quantitativos no dia atual por digitação ou atalhos rápidos,  
> **para** acompanhar metas graduais de forma prática.

**Critérios de aceite:**
- **Dado** que tenho um hábito quantitativo (ex.: meta de `2L`), **quando** informo um valor diretamente ou uso um atalho (`+1` / concluir rápido) no dia atual, **então** o progresso é salvo na data local atual e atualizado visualmente.
- **Dado** que tento registrar um valor acima da meta diária, **quando** atualizo o progresso, **então** o valor e o percentual ficam limitados ao máximo de **100% da meta**.
- **Dado** que o valor registrado atinge **100% da meta**, **quando** as métricas são atualizadas, **então** o hábito passa a contar como **`1`** hábito concluído no indicador `X/Y`, na taxa semanal e no *streak*.
- **Dado** que o valor é reduzido abaixo da meta ainda no dia atual, **quando** salvo a alteração, **então** o hábito volta a constar como não concluído e as métricas e o *streak* são recalculados.

### US-16 — Restringir edição ao dia atual
**Referências:** `RF-15`, `RF-16`, `RN-03`, `RNF-10`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** que apenas o dia atual possa ser editado,  
> **para** manter a integridade e a disciplina do acompanhamento diário.

**Critérios de aceite:**
- **Dado** que consulto qualquer data anterior ou futura no calendário mensal do hábito, **quando** visualizo esses dias, **então** eles são exibidos apenas em modo leitura, sem opção de marcar, desmarcar ou alterar valores.
- **Dado** que estou próximo da virada do dia, **quando** o sistema identifica o dia atual, **então** considera a data local do fuso horário do navegador (`YYYY-MM-DD`).

---

## Épico 6 — Dashboard, Calendário e Métricas

### US-17 — Visualizar dashboard com progresso diário (`X/Y`)
**Referências:** `RF-17`, `RN-05`, `RNF-02`, `RNF-04`  
**Prioridade:** Must

> **Como** estudante,  
> **quero** ver todos os meus hábitos do dia e quantos já concluí (`X/Y`) ao abrir o app,  
> **para** saber de forma imediata o quanto falta para cumprir minha meta diária.

**Critérios de aceite:**
- **Dado** que tenho hábitos cadastrados e acesso o dashboard, **quando** a tela carrega, **então** visualizo minha lista de hábitos do dia com cor, ícone, categoria, status visual de conclusão e o indicador **`X/Y`** refletindo os hábitos concluídos hoje sobre o total existente.
- **Dado** que ainda não possuo hábitos cadastrados, **quando** acesso o dashboard, **então** visualizo um estado vazio claro em PT-BR com uma chamada para criar meu primeiro hábito.

### US-18 — Consultar calendário mensal individual por hábito
**Referências:** `RF-18`, `RN-03`, `RNF-02`, `RNF-04`  
**Prioridade:** Must

> **Como** usuário autenticado,  
> **quero** visualizar um calendário mensal para cada hábito,  
> **para** entender visualmente minha consistência ao longo do mês.

**Critérios de aceite:**
- **Dado** que abro os detalhes/calendário de um hábito específico, **quando** a visualização carrega, **então** vejo o mês atual com destaque visual claro para os dias concluídos daquele hábito.
- **Dado** que desejo revisar meses anteriores, **quando** navego entre os meses, **então** os registros correspondentes àquele hábito são carregados em modo leitura.

### US-19 — Acompanhar taxa de conclusão semanal e *streaks*
**Referências:** `RF-19`, `RF-20`, `RF-21`, `RN-05`, `RN-06`, `RN-07`, `RN-08`, `RN-10`  
**Prioridade:** Must (`RF-19`, `RF-20`) / Should (`RF-21`)

> **Como** usuário focado em métricas,  
> **quero** acompanhar minha taxa de conclusão semanal e meus *streaks*,  
> **para** medir minha disciplina e me manter motivado.

**Critérios de aceite:**
- **Dado** que possuo hábitos cadastrados, **quando** visualizo minhas métricas, **então** vejo a **taxa de conclusão semanal (%)** referente à **semana fixa (segunda-feira a domingo)**.
- **Dado** que um hábito foi criado no meio da semana (ex.: quinta-feira), **quando** a taxa semanal é calculada, **então** esse hábito entra como oportunidade esperada apenas a partir da sua data de criação.
- **Dado** que concluí um hábito ontem e ainda não concluí hoje, **quando** consulto o *streak* atual, **então** a sequência acumulada até ontem permanece visível até o fim do dia atual.
- **Dado** que ontem não foi concluído e concluo hoje, **quando** o *streak* é recalculado, **então** a sequência atual passa a ser `1`.
- **Dado** que o recorde histórico (`RF-21`) está habilitado, **quando** consulto o hábito, **então** visualizo a maior sequência de dias consecutivos já alcançada por aquele hábito.
