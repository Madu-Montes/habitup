# HabitUp — Requisitos do Produto (MVP)

> **Fase:** Fase 1 — Discovery & Requirements Engineering  
> **Status:** Rascunho consolidado — aguardando revisão final antes da Fase 2  
> **Idioma oficial (interface e documentação):** Português (PT-BR)  
> **Slogan oficial:** *"Construa hábitos melhores, um dia de cada vez."*

---

## 1. Visão do Produto

### 1.1 Problema que o produto resolve
Pessoas — em especial **estudantes** — enfrentam dificuldade em manter **foco** e **disciplina** para criar e sustentar hábitos positivos no dia a dia. Sem uma ferramenta simples e visual para registrar o progresso e acompanhar a própria consistência, fica difícil perceber evolução e manter o ritmo.

### 1.2 Proposta de valor
Oferecer uma aplicação web pública, simples e intuitiva, com **foco em métricas e facilidade visual para entender o desempenho**, permitindo que cada usuário crie hábitos diários, registre sua evolução com segurança e acompanhe sua constância tanto no **mobile** quanto no **desktop**.

### 1.3 Público-alvo e Persona Principal
- **Público-alvo:** Pessoas que desejam desenvolver rotinas mais saudáveis, melhorar a produtividade pessoal, criar consistência diária e monitorar seu progresso ao longo do tempo.
- **Uso esperado:** Multiplataforma web (**mobile e desktop**).
- **Persona principal (MVP):** **Estudante** que precisa organizar e manter disciplina em hábitos de estudo, saúde, bem-estar e vida pessoal/espiritual, buscando uma interface direta onde consiga registrar o dia rapidamente e visualizar métricas claras (progresso diário `X/Y`, taxa semanal, calendário mensal por hábito e *streaks*).

---

## 2. Escopo do Produto

### 2.1 Escopo do MVP (Dentro desta versão)
1. **Landing page pública** apresentando o HabitUp, proposta de valor e slogan em PT-BR.
2. **Autenticação completa:** cadastro e login com e-mail/senha, login com **Google (OAuth)**, confirmação de e-mail, recuperação/redefinição de senha e logout.
3. **Perfil do usuário:** edição do nome de exibição, alternância de tema (**claro/escuro**) e **exclusão definitiva da própria conta** com confirmação em modal.
4. **Gestão de hábitos diários:** criação, edição e exclusão definitiva (com confirmação em modal) de hábitos **binários** e **quantitativos**, com os campos nome curto, objetivo (opcional), categoria (pré-definida ou personalizada), cor e ícone.
5. **Registro diário restrito ao dia atual:** conclusão/desmarcação de hábitos binários e registro/atualização de progresso em hábitos quantitativos (limitado a 100% da meta).
6. **Dashboard pessoal** com lista de hábitos do dia, status visual e indicador diário **`X/Y` hábitos concluídos**.
7. **Calendário mensal individual por hábito** destacando os dias concluídos.
8. **Estatísticas e consistência:** taxa de conclusão semanal (semana fixa de segunda a domingo), ***streak* atual** e **maior sequência (*recorde*)**.
9. **Persistência real e isolamento de dados por usuário** (PostgreSQL + Supabase Auth + Row Level Security).
10. **Deploy público no Netlify.**

### 2.2 Funcionalidades para Versões Futuras (Fora do MVP)
- Frequências personalizadas (dias específicos da semana, *X* vezes por semana)
- Registro retroativo (marcar ou alterar dias passados)
- Arquivamento de hábitos (*soft delete* / pausa mantendo histórico)
- Calendário ou mapa de calor unificado de todos os hábitos
- Lembretes e notificações (e-mail / push)
- Recursos sociais (amigos, ranking, compartilhamento)
- Gamificação (pontos, medalhas, níveis)
- Planos pagos / monetização
- Templates de hábitos / *onboarding* guiado
- App mobile nativo ou modo offline completo (PWA)
- Migração do backend para **Java + Spring Boot (REST API)**

---

## 3. Requisitos Funcionais (`RF`)

Priorização utilizando **MoSCoW**:
- **Must:** obrigatório para o lançamento do MVP.
- **Should:** importante para o MVP; incluído desde que não comprometa o prazo de entrega.

| ID | Módulo | Descrição do Requisito | Prioridade |
| :--- | :--- | :--- | :--- |
| RF-01 | Público | Exibir landing page pública com apresentação do HabitUp, proposta de valor, slogan (*"Construa hábitos melhores, um dia de cada vez."*) e ações para entrar ou criar conta. | Must |
| RF-02 | Autenticação | Permitir cadastro e login utilizando e-mail e senha. | Must |
| RF-03 | Autenticação | Permitir cadastro e login via OAuth utilizando exclusivamente o provedor **Google**. | Must |
| RF-04 | Autenticação | Exigir confirmação de e-mail para contas criadas via e-mail e senha antes do acesso ao dashboard. | Must |
| RF-05 | Autenticação | Permitir recuperação e redefinição de senha via e-mail. | Must |
| RF-06 | Autenticação | Permitir logout e manter a sessão autenticada de forma segura entre recarregamentos da página. | Must |
| RF-07 | Perfil | Permitir ao usuário visualizar e editar seu nome de exibição. | Must |
| RF-08 | Perfil | Permitir alternar e persistir a preferência de tema da interface (**claro** / **escuro**). | Must |
| RF-09 | Perfil | Permitir ao usuário excluir definitivamente sua própria conta e todos os dados associados, mediante confirmação em **modal**. | Must |
| RF-10 | Hábitos | Permitir criar hábitos diários do tipo **binário** (feito/não feito) ou **quantitativo** (com meta numérica diária `> 0` e unidade de medida). | Must |
| RF-11 | Hábitos | Permitir informar no hábito: nome curto (obrigatório), objetivo/descrição rápida (opcional), categoria, cor e ícone. | Must |
| RF-12 | Hábitos | Disponibilizar categorias pré-definidas (ex.: Saúde, Estudos, Espiritual, Produtividade, Bem-estar, Outro) e permitir ao usuário **criar categorias personalizadas**. | Must |
| RF-13 | Hábitos | Permitir editar os dados de um hábito existente. | Must |
| RF-14 | Hábitos | Permitir excluir definitivamente um hábito existente, mediante confirmação em **modal**. | Must |
| RF-15 | Registro | Permitir marcar ou desmarcar um hábito **binário** exclusivamente no **dia atual**. | Must |
| RF-16 | Registro | Permitir registrar ou atualizar o valor realizado de um hábito **quantitativo** exclusivamente no **dia atual**, por entrada direta ou atalhos (`+1` / concluir rápido), com limite máximo de **100% da meta**. | Must |
| RF-17 | Dashboard | Exibir dashboard pessoal com a lista de hábitos do dia, status visual de conclusão e indicador diário **`X/Y` hábitos concluídos**. | Must |
| RF-18 | Visualização | Exibir **calendário mensal individual por hábito**, destacando visualmente os dias concluídos e permitindo navegar entre meses para consulta. | Must |
| RF-19 | Métricas | Calcular e exibir a **taxa de conclusão semanal (%)** referente à **semana fixa (segunda a domingo)**. | Must |
| RF-20 | Métricas | Calcular e exibir o ***streak* atual** (sequência de dias consecutivos concluídos) de cada hábito. | Must |
| RF-21 | Métricas | Calcular e exibir a **maior sequência (*recorde*)** histórica de cada hábito. | Should |

---

## 4. Requisitos Não Funcionais (`RNF`)

| ID | Categoria | Descrição |
| :--- | :--- | :--- |
| RNF-01 | Segurança e Isolamento | Cada usuário deve acessar, criar, editar e excluir exclusivamente seus próprios dados (Row Level Security no PostgreSQL via Supabase). Rotas privadas devem bloquear acesso não autenticado. |
| RNF-02 | Responsividade | A interface deve ser responsiva e confortável para uso tanto em **mobile** quanto em **desktop**. |
| RNF-03 | Idioma | Toda a interface, mensagens de feedback/validação e documentação do projeto devem estar em **PT-BR**. |
| RNF-04 | Usabilidade e Clareza Visual | O fluxo de registro diário deve ser rápido (poucos cliques/toques) e as métricas devem ser fáceis de interpretar nos temas claro e escuro. |
| RNF-05 | Portabilidade Arquitetural | O acesso a dados e autenticação no frontend Angular deve ser isolado por abstrações/serviços, facilitando a futura migração do Supabase para uma API REST em **Java + Spring Boot**. |
| RNF-06 | Persistência Real | Todos os dados de negócio devem ser persistidos no PostgreSQL, sem depender de armazenamento apenas local ou em memória. |
| RNF-07 | Privacidade (LGPD) | A exclusão da conta deve remover definitivamente os dados pessoais e registros do usuário. *(Ver nota técnica na Seção 6.)* |
| RNF-08 | Hospedagem e Deploy | A aplicação Angular deve estar configurada para publicação no **Netlify**, incluindo redirecionamento de rotas SPA. |
| RNF-09 | Acessibilidade Básica | Manter contraste adequado nos temas claro e escuro, labels semânticos em formulários e suporte básico à navegação por teclado. |
| RNF-10 | Confiabilidade de Datas | Utilizar a data local do fuso horário do navegador do usuário (`YYYY-MM-DD`) para determinar o "dia atual", evitando desvios de fuso horário em registros e *streaks*. |

---

## 5. Regras de Negócio (`RN`)

| ID | Regra | Descrição |
| :--- | :--- | :--- |
| RN-01 | Frequência diária única | No MVP, todo hábito criado possui frequência **diária**. |
| RN-02 | Critério de conclusão e limite | **Binário:** concluído quando marcado no dia.<br>**Quantitativo:** possui meta diária `> 0` e unidade; o valor registrado e o percentual exibido são limitados a **100% da meta** (`0 <= valor <= meta`). O hábito é considerado concluído quando `valor_registrado == meta` e contabiliza como **`1`** hábito concluído no indicador `X/Y`. |
| RN-03 | Restrição ao dia atual | O usuário só pode criar, alterar ou desmarcar registros referentes ao **dia atual** (no seu fuso horário local). Dias passados e futuros são apenas para leitura. |
| RN-04 | Exclusão definitiva de hábito | Ao confirmar a exclusão em modal, o hábito e todo o seu histórico de registros são removidos **permanentemente** e deixam de existir. |
| RN-05 | Consistência após exclusão | Indicadores diários, taxa semanal e *streaks* são sempre calculados considerando apenas os hábitos atualmente existentes. |
| RN-06 | *Streak* atual | Corresponde à quantidade de dias consecutivos concluídos terminando em **hoje** (se hoje já estiver concluído) **ou em ontem** (caso hoje ainda não tenha sido concluído). |
| RN-07 | Quebra e correção de *streak* | Se o dia de **ontem** encerrou sem conclusão, o *streak* é quebrado; concluir hoje inicia uma nova sequência em `1`. Como o usuário pode corrigir o registro do **dia atual**, desmarcar um hábito binário ou reduzir um hábito quantitativo abaixo da meta recalcula o *streak* imediatamente. |
| RN-08 | Maior sequência (*recorde*) | Registra o maior número de dias consecutivos já concluídos pelo hábito ao longo do histórico existente. |
| RN-09 | Edição de meta quantitativa | Ao editar a meta diária de um hábito quantitativo, o status de conclusão já salvo nos dias anteriores deve ser **preservado**, evitando perda indevida de *streaks* conquistados com a meta anterior. |
| RN-10 | Taxa de conclusão semanal | Calculada sobre a **semana fixa (segunda-feira a domingo)**: `conclusões no período / oportunidades diárias esperadas no período × 100`. Hábitos criados no meio da semana passam a gerar oportunidades apenas a partir da sua **data de criação** (não penalizam dias em que ainda não existiam). |
| RN-11 | Categorias | As categorias personalizadas pertencem exclusivamente ao usuário que as criou e não são visíveis para outros usuários. |
| RN-12 | Confirmação de e-mail | Contas criadas com e-mail e senha só podem acessar áreas privadas após a confirmação do e-mail. |
| RN-13 | Isolamento e exclusão de conta | Nenhum usuário pode visualizar ou modificar dados de outro usuário. Ao confirmar a exclusão da própria conta em modal, a conta e todos os hábitos, categorias personalizadas e registros vinculados são removidos definitivamente. |

---

## 6. Notas e Pontos de Atenção para as Próximas Fases

Os itens abaixo **não alteram os requisitos do MVP**, mas foram identificados durante o Discovery para serem endereçados nas fases de Design e Arquitetura:

1. **Exclusão de usuário no Supabase (`RF-09` / `RNF-07`):** por segurança, o cliente frontend não pode excluir diretamente o registro de autenticação em `auth.users`. Na Fase 3 (Arquitetura/Segurança), definir uma função segura no servidor (ex.: Edge Function ou RPC com validação) — ou mapear como isso será substituído pelo endpoint de conta no futuro backend Spring Boot.
2. **Categorias personalizadas em uso (`RF-12`):** na modelagem do banco (Fase 3), definir regras simples de validação (ex.: impedir nome duplicado para o mesmo usuário) e comportamento caso o usuário tente renomear ou excluir uma categoria vinculada a hábitos existentes.
3. **Snapshot de conclusão diária (`RN-09`):** na modelagem do banco (Fase 3), armazenar no registro diário tanto o `valor_registrado` quanto a flag `concluido` (ou snapshot da meta do dia), garantindo que alterações futuras na meta não alterem o passado.
4. **Validação da regra do dia atual (`RN-03`):** além da trava visual na interface Angular, considerar validação adicional no banco/API para evitar gravação acidental em datas diferentes do dia atual.
5. **Regras de exibição de métricas (`RF-18`, `RF-19`):** na Fase 2 (UI/UX), definir o visual do calendário mensal por hábito (destacando dias anteriores à criação do hábito, dias concluídos, dias não concluídos e o dia atual) e da taxa semanal.
6. **Persistência do tema (`RF-08`):** na Fase 3, alinhar como o tema claro/escuro será carregado rapidamente sem "piscar" (*flash* de tema) e se usuários não autenticados também podem alternar na landing page.
