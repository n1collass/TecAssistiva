# Planejamento detalhado: Navbar global — Projeto Tecnologia Assistiva CEFET-RJ

Versão: 1.0
Data: 2026-05-23
Autor: Equipe de UX/UI (planejamento para implementação)

---

Resumo executivo

Este documento contém um blueprint detalhado da navbar global do site do projeto "Tecnologia Assistiva CEFET-RJ". O objetivo é fornecer especificações visuais, hierárquicas e de UX para que a navbar seja implementada como um componente reutilizável em todas as páginas, garantindo consistência visual, identidade institucional, navegabilidade intuitiva, acessibilidade e responsividade.

Importante: este arquivo descreve apenas estrutura, layout, microinterações, textos e diretrizes de design — NÃO CONTÉM CÓDIGO.

---

**Objetivos da Navbar**
- Guiar o usuário de forma clara e rápida às principais seções.
- Reforçar a identidade institucional (CEFET-RJ + projeto).
- Priorizar áreas com maior importância (Ações, Tecnologia Assistiva, Contato/CTA).
- Integrar acessibilidade e usabilidade desde a estrutura.
- Ser leve, escaneável e humanizada.

---

**Princípios de design**
- Consistência: aparência e comportamento idênticos em todas as páginas.
- Clareza hierárquica: uso de peso tipográfico, espaçamento e contrastes para diferenciar níveis.
- Acessibilidade: navegação por teclado, foco visível, contraste suficiente e touch targets adequados.
- Responsividade: transição fluida entre desktop, tablet e mobile com padrões conhecidos (hambúrguer/drawer).
- Humanização: microcopy acolhedora, ícones discretos e tons afáveis.
- Minimalismo funcional: mostrar apenas o necessário, com acesso rápido a conteúdos secundários via dropdowns.

---

**Estrutura base (hierarquia fornecida)**

Base (obrigatória — preservar exatamente a hierarquia):

- Página Inicial
- Ações
  - Eventos
  - Brinquedos
- Sobre
- Tecnologia Assistiva
- Impacto Social
- Equipe
- Parceiros
- Contato

A partir desta árvore, o planejamento a seguir define agrupamentos, ordem de exibição, prioridade visual e comportamento responsivo.

---

**Organização profissional e agrupamentos inteligentes**

- Agrupamento primário (visível na navbar principal, ordem da esquerda para direita):
  1. Área institucional (logo + nome) — alinhada à esquerda.
  2. Links de navegação principais — agrupados em blocos com espaço consistente.
  3. CTA principal — alinhada à direita, com destaque visual.
  4. Ícone/menu mobile — aparece em larguras pequenas.

- Ordem recomendada dos links (visualmente):
  - Página Inicial (primeiro — reconhecimento imediato)
  - Ações (com dropdown)
  - Tecnologia Assistiva
  - Impacto Social
  - Sobre
  - Equipe
  - Parceiros
  - Contato (próximo ao CTA ou integrado com CTA dependendo do peso)

Racional: priorizar conteúdos orientados à ação e ao entendimento do projeto (Ações, Tecnologia Assistiva, Impacto) antes de páginas institucionais mais estáticas (Sobre, Equipe, Parceiros).

---

**1. Área Institucional (logo, nome, slogan)**

Esquematização
- Elementos: Logo do projeto, nome institucional completo "Tecnologia Assistiva CEFET-RJ", slogan curto opcional (ex.: "Tecnologia com acessibilidade humana").
- Área clicável: todo o bloco (logo + nome) deve atuar como link para Página Inicial.

Tamanho ideal e escala
- Altura da navbar padrão (desktop): 64px — altura confortável e moderna.
- Área institucional (container): altura 44–48px para o logo, espaçamento interno superior/inferior 8–10px.
- Logo: versão horizontal reduzida para navbars (largura proporcional: 110–160px em desktop). Nome textual ao lado com fonte em peso médio.

Posicionamento
- Alinhado à esquerda, com margem externa à esquerda de 20–28px em desktop (usar espaçamento responsivo).

Espaçamento e prioridade visual
- Espaçamento entre logo e primeiros links: 28–36px — garante separação clara.
- Prioridade visual: logo e nome têm prioridade média — visível, sem competir com CTA.

Comportamento responsivo
- Em telas pequenas, reduzir logo para ícone (marca reduzida) e ocultar o nome institucional, mantendo tooltip textual "Tecnologia Assistiva CEFET-RJ" quando necessário.
- Em navegação mobile, o logo permanece no topo do drawer/hambúrguer para manter contexto.

Observações
- Garantir contraste sempre legível entre logo/texto do nome e fundo da navbar.

---

**2. Links de Navegação — Descrição por item**

Diretrizes gerais para todos os links
- Ordem: seguir o agrupamento profissional descrito acima.
- Peso visual: link padrão com tipografia regular; subseções ou itens com importância recebem peso médio.
- Espaçamento horizontal entre itens (desktop): 18–26px.
- Touch targets (mobile): mínimo 44x44px.
- Hover/focus/ativo: mudanças sutis — sublinhado animado, alteração de cor de preenchimento ou elevação leve.
- Microanimações: duração curta 160–220ms, easing suave (cubic-bezier 0.2,0.8,0.2,1) para transições.

Itens específicos
- Página Inicial
  - Função: ponto de retorno; reconhecimento imediato.
  - Hierarquia: top-level; peso visual discreto.
  - Estado ativo: destaque leve (cor de destaque + 1px border-bottom animado).

- Ações (dropdown)
  - Função: área de ações práticas do projeto (Eventos, Brinquedos).
  - Hierarquia: top-level com dropdown.
  - Indicação: caret discreto (seta), mudança de cor no hover; foco acessível.

- Tecnologia Assistiva
  - Função: conteúdo técnico/explicativo; alto valor informativo.
  - Ordem: logo após Ações para enfatizar missão técnica.

- Impacto Social
  - Função: resultados e métricas; secundário porém importante para doadores/parceiros.

- Sobre
  - Função: institucional, origem, visão.
  - Mover para depois de Impacto para que contexto venha antes da história institucional.

- Equipe
  - Função: credenciais e pessoas; baixo peso visual comparado a Ações e Tecnologia.

- Parceiros
  - Função: credibilidade; pode ter ícone discreto quando presente em navbars maiores.

- Contato
  - Função: ligação direta; pode ser duplicado como CTA (mensagem curta) ou link simples.

Hover / Focus / Ativo
- Hover: cor de texto levemente mais escura/contrastante, sublinhado animado de 2–3px que cresce da esquerda para a direita.
- Focus: contorno visível de alta acessibilidade (ex.: 3px outline com cor de alto contraste e gap de 4px) — garantir contraste e não sobrepor conteúdo.
- Ativo: estado persistente visual (ex.: cor de destaque + microlinha inferior sólida).

Microfeedback visual
- Ao pressionar um item com submenu, indicar com leve sombra/elevação o painel aberto.

---

**3. Dropdown "Ações" — Especificação detalhada**

Estrutura exigida:

Ações
├── Eventos
└── Brinquedos

Comportamento do dropdown (desktop)
- Disparo: abrir ao passar o cursor (hover) e também ao focar/ativar por teclado (Enter/Space) — dever primário para teclado e leitor de tela.
- Delay: abertura instantânea com 40–80ms; fechamento com delay curto (150–250ms) para tolerância a pequenas movimentações do cursor.
- Posicionamento: painel abaixo do link, alinhado ao eixo do item pai, com margem superior de 8–12px.
- Largura: conteúdo em colunas únicas; largura mínima 200px, máxima 360px dependendo do conteúdo.
- Espaçamento interno: padding 12–16px.
- Visual: fundo levemente elevado (sombra sutil), cantos arredondados 8px, separador discreto entre itens.
- Transição: opacity + translateY (de 6–10px para 0) em 160–200ms.
- Indicador visual: caret rotaciona 180° quando aberto e recebe mudança de cor.

Experiência mobile
- Comportamento: submenus expandidos dentro do drawer ou full-screen menu — ao tocar em "Ações" expande verticalmente os itens (acordeão).
- Ação de tocar no rótulo "Ações" não deve navegar imediatamente para uma página (a menos que exista uma página dedicada), primeiro expande o submenu; um segundo toque pode navegar se item tiver destino próprio.
- Espaçamento touch-friendly: cada item mínimo 44–56px de altura.

Área clicável
- Clicar em caret ou no rótulo deve abrir/fechar.
- Em desktop, permitir também foco via teclado e ativação por Enter/Space.

Transições e indicadores
- Usar microtransições suaves (160–220ms) para abrir/fechar.
- Destacar item sobrevoado com leve mudança de background (5–8% de contraste) e ícone discreto se aplicável.

---

**4. CTA Principal — Estratégia e localização**

Opções de CTA (priorizar uma principal):
- Primária sugerida: "Apoie o projeto" (mais direta para doações/apoio institucional)
- Alternativa: "Seja voluntário" (se voluntariado for o foco operacional)

Posicionamento ideal
- Desktop: botão à direita da barra de navegação (end of line) — padrão reconhecido e escaneável.
- Tablet/mobile: CTA deve continuar visível dentro do header ou logo dentro do drawer como item destacado no início.

Destaque visual
- Aparência: botão com preenchimento contrastante e bordas arredondadas suaves (ex.: 6–10px).
- Contraste: cor de fundo do CTA com relação de contraste >= 4.5:1 em relação ao texto.
- Peso: usar cor de destaque institucional (ex.: tom principal do CEFET-RJ adaptado para paleta acolhedora) com sombra leve para separação.

Comportamento responsivo
- Em navbars compactas, transformar CTA em ícone + label (ex.: ícone de coração/ajuda) ou mantê-lo como item primeiro no drawer.

Hierarquia
- CTA é o elemento de maior destaque visual, mas não deve sufocar logo/nome.

---

**5. Navbar Mobile — Planejamento completo**

Estrutura mobile recomendada
- Padrão: menu hambúrguer (canto direito) que abre um drawer lateral direito (ou esquerdo, conforme preferência institucional). Alternativa: full-screen sheet deslizada de baixo.
- Topo fixo: logo à esquerda (reduzido), hambúrguer à direita.

Drawer (comportamento)
- Dimensão: ocupar 80–92% da largura em phones; altura total da viewport com scroll interno.
- Conteúdo: lista vertical ordenada pela prioridade definida.
- Hierarquia vertical primeiramente: CTA destacado, seguido por Página Inicial, Ações (expandível), Tecnologia Assistiva, Impacto Social, Sobre, Equipe, Parceiros, Contato.
- Ações expandível: comportamento de acordeão, com indicativo claro de expandido/colapsado e animação suave.

Touch targets e espaçamento
- Altura mínima de linha por item: 48–56px.
- Margens internas: 12–18px entre itens.

Acessibilidade mobile
- Fechar drawer por gesto (swipe) e botão explícito de fechar; foco retornado ao botão de menu ao fechar.
- Ordem de leitura linear e lógica para leitores de tela.

Estados abertos/fechados
- Ao abrir: aplicar overlay escuro semi-transparente com contraste mínimo para distinguir o fundo.
- Ao fechar: transição reversa suave; foco gerenciado de volta ao gatilho.

Microcopy mobile sugerida (exemplos curtos):
- Botão close: "Fechar menu"
- CTA no drawer: "Apoie o projeto — Contribua"

---

**Diretrizes visuais e de layout**

Altura e espaçamentos
- Altura navbar (desktop): 64px; compact (scrolled) 56px.
- Padding horizontal: 20–28px desktop; 12–16px tablet; 12px mobile.

Tipografia
- Família: tipografia institucional legível; usar variantes médias/semibold para itens top-level e regular para subseções.
- Tamanhos: top-level 16px–18px; subtítulos/descrições 14px.

Uso de ícones
- Ícones discretos apenas onde agregam clareza (caret para dropdowns, ícone de telefone para Contato no mobile, ícone de coração/handshake no CTA opcional).
- Estilo: linha fina (stroke) e monoline para combinar com estética moderna.

Separadores e dividers
- Separadores sutis entre grupos (ex.: entre navegação e CTA) 1px com opacidade baixa.

Transparência, blur e sticky
- Sticky: navbar fixa no topo com mudança sutil quando a página é rolada (e.g., redução de altura e leve sombra) para manter contexto.
- Fundo: preferir cor sólida com leve transparência opcional; se usar blur, mantê-lo sutil (ex.: blur 6–10px) para não comprometer legibilidade.

Comportamento durante scroll
- Estado inicial: navbar com fundo ligeiramente translúcido ou sólido leve.
- Ao scroll down: reduzir altura para compact mode (ex.: 64 → 56px), esconder elementos secundários se necessário (ex.: slogan), mantê-la sticky.
- Ao scroll up: restaurar altura e elementos gradualmente.

---

**Diretrizes de acessibilidade (detalhadas)**

Contraste e legibilidade
- Garantir contraste mínimo 4.5:1 entre texto e fundo para texto normal; 3:1 para textos grandes.

Navegação por teclado
- Ordem de tabulação lógica: logo → links (esquerda→direita) → CTA → menu mobile.
- Submenus acessíveis por teclado: abrir com Enter/Space, navegar com setas (Up/Down) para itens do dropdown; Esc para fechar.

Foco visual
- Foco visível e consistente (ex.: outline de 3px com cor de alto contraste e margem mínima).

Alvos de toque
- Mínimo 44x44px e preferivelmente 48x48px para conforto.

Leitores de tela e semântica
- Estrutura hierárquica clara (landmarks): indicar região de navegação principal e texto alternativo para imagens/ícones.

Tempo e tolerância
- Evitar tempos curtos que causem fechamento acidental de menus; permitir pequenos delays ao mover o cursor entre item pai e painel dropdown.

Feedback
- Mensagens curtas para estados (ex.: "Menu aberto", "Submenu Eventos expandido") — implementadas como live regions quando aplicável.

---

**Microinterações e comportamento detalhado**

- Abertura de submenu: fade + translateY (6–10px) em 160–200ms.
- Hover em item: sublinhado animado em 160ms do lado esquerdo para o direito.
- Clique no CTA: micro-feedback imediato (press/active) com ligeira escala 0.98 e ripple mínimo se apropriado.
- Mudança de estado sticky: transição de altura em 160–200ms.
- Animações: evitar movimentos rápidos demais; tempo recomendado 160–220ms, easing amigável.

---

**Microcopy, CTAs e tooltips sugeridos**

Microcopy institucional
- Slogan curto (opcional): "Tecnologia com acessibilidade humana"

CTAs (prioritizadas)
- Primário (botão): "Apoie o projeto"
- Secundário (link leve): "Seja voluntário" ou "Contribua como parceiro"
- Contato (alternativa): "Fale conosco"

Tooltips e textos auxiliares (curtos)
- Logo hover: "Tecnologia Assistiva CEFET-RJ — Ir para página inicial"
- Ações hover: "Veja eventos e iniciativas do projeto"
- Eventos (tooltip): "Calendário de atividades e workshops"
- Brinquedos (tooltip): "Brinquedos adaptados — saiba como participar"

Mensagens de navegação e avisos
- Ao abrir menu mobile: "Menu aberto — pressione Esc para fechar"
- Se existir conteúdo temporariamente indisponível: "Em breve" como badge discreto ao lado do item.

Exemplos de microcopy curtas e acolhedoras para CTAs
- "Apoie o projeto — Doe, participe ou divulgue"
- "Seja voluntário — Junte-se a nós"

---

**Guia rápido de implementação (para o time de frontend/design, sem código)**

Tokens e variáveis de design sugeridas (descrição conceitual)
- Espaçamentos: xs, sm, md, lg (ex.: 8/12/20/28)
- Alturas: header-desktop, header-compact, touch-target
- Cores: primária institucional, secundária acolhedora, neutros para textos, destaque para CTA
- Raios: borda suave 6–8px para botões/painéis

Checklist antes da entrega
- Verificar contraste e navegabilidade por teclado.
- Testar dropdowns com teclado e com leitor de tela.
- Testar touch targets em dispositivos reais.
- Testar comportamento sticky e compact.
- Validar microcopy e traduções (se aplicável).

---

**Casos de uso e fluxos de navegação (exemplos)**

Fluxo 1 — Usuário busca evento
1. Usuário vê a navbar; identifica "Ações".
2. Hover/abrir "Ações" mostra "Eventos".
3. Usuário clica em "Eventos" e vai para lista de eventos.

Fluxo 2 — Visitante quer apoiar o projeto
1. Usuário escaneia navbar e encontra CTA "Apoie o projeto" no canto direito.
2. Clique no CTA abre fluxo de apoio (landing de contribuição ou formulário de contato).

Fluxo 3 — Usuário mobile procura contato
1. Toca no ícone de menu; drawer abre.
2. Vê "Contato" destacado; toca e navega para formulário/links de contato.

---

**Métricas de sucesso (KPIs sugeridos)**

- Taxa de cliques no CTA (Apoie o projeto).
- Taxa de abertura do dropdown "Ações" (para avaliar discoverability).
- Tempo médio até interação (quanto tempo para encontrar Contato/Eventos).
- Taxa de sucesso em tarefas de navegação em testes de usabilidade (ex.: encontrar evento em ≤30s).

---

**Notas finais e recomendações**

- Manter o sistema de navegação como um componente atômico no design system.
- Documentar tokens e variações (cores, espaçamentos, fontes) para consistência.
- Priorizar testes de acessibilidade com usuários reais e leitores de tela.
- Revisar microcopy em contexto para manter tom acolhedor.

Arquivo criado para orientar implementação fiel ao propósito do projeto: transmitir profissionalismo, acolhimento e acessibilidade.
