# Reshaped - State Machine Diagrams

Diagramas de máquina de estados para os principais padrões e componentes do design system Reshaped.

---

## 1. Padrão Controlled / Uncontrolled (Padrão Central)

O padrão mais fundamental do Reshaped. Todos os componentes com estado (Accordion, Tabs, Select, Flyout, Modal, Checkbox, etc.) seguem esta arquitetura.

```mermaid
stateDiagram-v2
    [*] --> DecisaoDeRenderizacao

    state DecisaoDeRenderizacao <<choice>>
    DecisaoDeRenderizacao --> ModoControlled : prop value/active definida
    DecisaoDeRenderizacao --> ModoUncontrolled : prop value/active indefinida

    state ModoControlled {
        [*] --> AguardandoProps
        AguardandoProps --> Renderizado : props recebidas
        Renderizado --> AguardandoProps : nova renderização
        Renderizado --> CallbackDisparado : interação do usuário
        CallbackDisparado --> AguardandoProps : pai atualiza props (onChange/onToggle)
    }

    state ModoUncontrolled {
        [*] --> EstadoInterno
        EstadoInterno --> EstadoInternoPadrao : inicializa com defaultValue
        EstadoInternoPadrao --> AtualizacaoInterna : interação do usuário
        AtualizacaoInterna --> EstadoInternoPadrao : setState + callback onChange
    }
```

---

## 2. Máquina de Estados do Flyout (Mais Complexa)

O Flyout é o componente com a máquina de estados mais complexa do Reshaped. É a base para `Popover`, `DropdownMenu`, `Tooltip` e `Select`.

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Rendered : active=true / handleOpen()

    Rendered --> Visible : requestAnimationFrame\n+ cálculo de posição

    state Visible {
        [*] --> Interativo
        Interativo --> FocoCapturado : focus trap ativado
        FocoCapturado --> Interativo : focus trap liberado
        Interativo --> Reposicionando : scroll / resize
        Reposicionando --> Interativo : posição recalculada
        Interativo --> DragAtivo : início do gesto de arrasto
        DragAtivo --> Interativo : arrasto cancelado
        DragAtivo --> SolicitacaoFechamento : distância de arrasto > limiar
    }

    Visible --> Hidden : handleClose()

    state Hidden {
        [*] --> Animando
        Animando --> AnimacaoCompleta : transitionEnd
    }

    Hidden --> Idle : animação completa → remover do DOM

    note right of Visible
        Gatilhos de fechamento:
        - Tecla Escape (reason: escape-key)
        - Clique externo (reason: outside-click)
        - Arrasto (reason: drag)
        - Seleção de item (reason: item-selection)

        Guardas:
        - lockedRef impede alternâncias rápidas
        - isDismissible() respeita fila
        - triggerType define comportamento (hover vs click)
    end note
```

### 2.1 Sub-estados do Flyout por Tipo de Gatilho

```mermaid
stateDiagram-v2
    state "Tipo de Gatilho" as TT {
        [*] --> GatilhoClick
        [*] --> GatilhoHover

        state GatilhoClick {
            [*] --> Ocioso_C
            Ocioso_C --> Aberto_C : onClick no trigger
            Aberto_C --> Ocioso_C : Escape / clique externo / seleção
        }

        state GatilhoHover {
            [*] --> Ocioso_H
            Ocioso_H --> DelayAbertura : mouseEnter no trigger
            DelayAbertura --> Aberto_H : delay completado
            DelayAbertura --> Ocioso_H : mouseLeave antes do delay
            Aberto_H --> VerificandoAreaSegura : mouseLeave
            VerificandoAreaSegura --> Aberto_H : mouse na área segura do conteúdo
            VerificandoAreaSegura --> DelayFechamento : mouse fora da área segura
            DelayFechamento --> Ocioso_H : delay completado
            DelayFechamento --> Aberto_H : mouseEnter de volta
        }
    }
```

---

## 3. Máquina de Estados do Modal / Overlay

```mermaid
stateDiagram-v2
    [*] --> Inativo

    Inativo --> Montado : active=true

    state Montado {
        [*] --> MontandoDOM
        MontandoDOM --> AnimandoEntrada : renderizado no portal
        AnimandoEntrada --> VisualmenteAberto : animação CSS completa

        state VisualmenteAberto {
            [*] --> Normal
            Normal --> Arrastando : início do gesto touch/mouse
            Arrastando --> ProgredindoArrasto : movendo
            ProgredindoArrasto --> Normal : arrasto cancelado (distância < limiar)
            ProgredindoArrasto --> AnimandoSaida : arrasto confirmado (distância > limiar)
            Normal --> AnimandoSaida : solicitação de fechamento
        }

        AnimandoSaida --> [*] : transitionEnd
    }

    Montado --> Inativo : animação de saída completa\n→ remover do DOM\n→ onAfterClose()

    note right of Montado
        Scroll lock ativado na montagem.
        Focus trap ativado quando visível.

        Razões de fechamento:
        - reason: escape-key
        - reason: overlay-click
        - reason: drag
    end note
```

### 3.1 Posições do Modal e Transições de Arrasto

```mermaid
stateDiagram-v2
    state "Posição do Modal" as MP {
        [*] --> Centro
        [*] --> Inicio
        [*] --> Fim
        [*] --> Inferior

        state Centro {
            [*] --> CentroOcioso
            CentroOcioso --> CentroArrastando : touch/mouse drag
            CentroArrastando --> CentroOcioso : soltar (distância < limiar)
            CentroArrastando --> Fechando : soltar (distância > limiar)
        }

        state Inicio {
            note right of Inicio : Drawer esquerdo (LTR)
            [*] --> InicioOcioso
            InicioOcioso --> InicioArrastando : arrastar para esquerda
            InicioArrastando --> InicioOcioso : soltar (distância < limiar)
            InicioArrastando --> Fechando : soltar (distância > limiar)
        }

        state Fim {
            note right of Fim : Drawer direito (LTR)
            [*] --> FimOcioso
            FimOcioso --> FimArrastando : arrastar para direita
            FimArrastando --> FimOcioso : soltar (distância < limiar)
            FimArrastando --> Fechando : soltar (distância > limiar)
        }

        state Inferior {
            note right of Inferior : Bottom sheet (mobile)
            [*] --> InferiorOcioso
            InferiorOcioso --> InferiorArrastando : arrastar para baixo
            InferiorArrastando --> InferiorOcioso : soltar (distância < limiar)
            InferiorArrastando --> Fechando : soltar (distância > limiar)
        }

        Fechando --> [*]
    }
```

---

## 4. Máquina de Estados de Inputs de Formulário

Aplicável a: `TextField`, `TextArea`, `NumberField`, `PinField`, `Select`, `Slider`, `Calendar`.

```mermaid
stateDiagram-v2
    [*] --> Ocioso

    state Ocioso {
        [*] --> Habilitado
        [*] --> Desabilitado

        Habilitado --> ComFoco : focus / tab
        Habilitado --> Hover : mouseEnter
        Hover --> Habilitado : mouseLeave
        Hover --> ComFoco : click / focus

        ComFoco --> Editando : início da entrada
        Editando --> ComFoco : entrada concluída
        ComFoco --> Habilitado : blur / tab out

        Habilitado --> Desabilitado : prop disabled=true
        Desabilitado --> Habilitado : prop disabled=false
    }

    state "Validação" as V {
        [*] --> SemErro
        SemErro --> ComErro : prop hasError=true
        ComErro --> SemErro : prop hasError=false
    }

    note right of Ocioso
        Contexto do FormControl injeta:
        - disabled
        - hasError
        - required
        - id / aria attributes

        Mudanças de valor:
        onChange({ name, value, event })
    end note
```

### 4.1 Máquina de Estados do Checkbox

```mermaid
stateDiagram-v2
    [*] --> Desmarcado

    Desmarcado --> Marcado : click / Space
    Marcado --> Desmarcado : click / Space
    Desmarcado --> Indeterminado : prop indeterminate=true
    Marcado --> Indeterminado : prop indeterminate=true
    Indeterminado --> Marcado : click / Space
    Indeterminado --> Desmarcado : prop indeterminate=false

    state "Contexto do Grupo" as GC {
        [*] --> Standalone
        [*] --> EmGrupo

        state EmGrupo {
            [*] --> GrupoOcioso
            GrupoOcioso --> CheckboxAlternado : checkbox filho clicado
            CheckboxAlternado --> GrupoOcioso : estado do grupo atualizado

            note right of EmGrupo
                CheckboxGroup gerencia array de valores
                onChange({ name, value: string[] })
            end note
        }
    }
```

---

## 5. Máquina de Estados do Tema

```mermaid
stateDiagram-v2
    [*] --> Inicializacao

    Inicializacao --> TemaRaiz : ThemeProvider montado

    state TemaRaiz {
        [*] --> TemaAtivo

        state TemaAtivo {
            [*] --> ModoClaro
            ModoClaro --> ModoEscuro : setColorMode("dark") / toggle
            ModoEscuro --> ModoClaro : setColorMode("light") / toggle
        }

        TemaAtivo --> TrocandoTema : setTheme(novoNome)
        TrocandoTema --> TemaAtivo : data-rs-theme atualizado
    }

    state "Tema com Escopo" as ST {
        [*] --> HerdaRaiz
        HerdaRaiz --> TemaSobrescrito : prop name definida
        TemaSobrescrito --> HerdaRaiz : prop name removida
        HerdaRaiz --> ModoCoresSobrescrito : prop colorMode definida
        ModoCoresSobrescrito --> HerdaRaiz : prop colorMode removida
    }

    note right of TemaRaiz
        Temas disponíveis:
        - reshaped (padrão)
        - slate
        - figma
        - twitter

        Context API fornece:
        - theme, rootTheme
        - colorMode
        - setTheme, setRootTheme
    end note
```

---

## 6. Máquina de Estados do Accordion

```mermaid
stateDiagram-v2
    [*] --> VerificacaoControlado

    state VerificacaoControlado <<choice>>
    VerificacaoControlado --> Controlled : prop value definida
    VerificacaoControlado --> Uncontrolled : prop value indefinida

    state Controlled {
        [*] --> ItemAtivo_C
        ItemAtivo_C --> TriggerClicado_C : click no AccordionTrigger
        TriggerClicado_C --> CallbackOnChange : onToggle(itemId)
        CallbackOnChange --> ItemAtivo_C : pai atualiza value prop
    }

    state Uncontrolled {
        [*] --> ItemAtivo_U
        ItemAtivo_U --> TriggerClicado_U : click no AccordionTrigger
        TriggerClicado_U --> EstadoAtualizado : setState interno
        EstadoAtualizado --> ItemAtivo_U : re-renderização
    }

    note right of Controlled
        Modos:
        - single: apenas um item ativo
        - multiple: vários itens ativos

        Context fornece para filhos:
        - active (item aberto?)
        - onToggle (callback)
        - disabled
    end note
```

---

## 7. Máquina de Estados das Tabs

```mermaid
stateDiagram-v2
    [*] --> OciosoTabs

    state OciosoTabs {
        [*] --> TabSelecionada

        TabSelecionada --> TabClicada : click em Tab.Item
        TabClicada --> AtualizacaoValor : onChange({ value })
        AtualizacaoValor --> TabSelecionada : nova tab renderizada

        TabSelecionada --> NavegacaoTeclado : Arrow keys
        NavegacaoTeclado --> ProximaTab : ArrowRight / ArrowDown
        NavegacaoTeclado --> TabAnterior : ArrowLeft / ArrowUp
        ProximaTab --> TabSelecionada : foco movido + onChange
        TabAnterior --> TabSelecionada : foco movido + onChange
    }

    note right of OciosoTabs
        Funcionalidades:
        - Indicador animado de tab ativa
        - Navegação por teclado (setas)
        - Variante com scroll horizontal
        - Padrão controlled/uncontrolled
    end note
```

---

## 8. Máquina de Estados do Carousel

```mermaid
stateDiagram-v2
    [*] --> CarouselOcioso

    state CarouselOcioso {
        [*] --> SlideAtual

        SlideAtual --> NavegandoProximo : click próximo / swipe esquerda
        SlideAtual --> NavegandoAnterior : click anterior / swipe direita
        SlideAtual --> NavegandoPara : navigateTo(index)
        SlideAtual --> ScrollAutomatico : autoPlay ativo

        NavegandoProximo --> Scrollando : cálculo de scroll
        NavegandoAnterior --> Scrollando : cálculo de scroll
        NavegandoPara --> Scrollando : cálculo de scroll
        ScrollAutomatico --> Scrollando : intervalo do timer

        Scrollando --> SlideAtual : scroll completo + onSlideChange
    }

    state "Visibilidade dos Slides" as SV {
        [*] --> VerificandoIntersection
        VerificandoIntersection --> SlideVisivel : IntersectionObserver trigger
        SlideVisivel --> SlideOculto : scroll passa do slide
        SlideOculto --> SlideVisivel : scroll volta ao slide
    }

    note right of CarouselOcioso
        API imperativa:
        - instanceRef.navigateTo(index)

        Funcionalidades:
        - Scroll por snap CSS
        - IntersectionObserver para detecção de visibilidade
        - Navegação loop (circular)
        - Auto-play com pausa em hover
    end note
```

---

## 9. Máquina de Estados do Toast

```mermaid
stateDiagram-v2
    [*] --> Provedor

    state Provedor {
        [*] --> FilaVazia

        FilaVazia --> ToastAdicionado : toast({ title, text, ... })
        ToastAdicionado --> FilaAtiva : toast entra na fila

        state FilaAtiva {
            [*] --> ToastVisivel
            ToastVisivel --> TimerAtivo : timeout iniciado
            TimerAtivo --> ToastSaindo : timeout expira
            ToastVisivel --> ToastSaindo : usuário dispensa / clique ação
            ToastVisivel --> TimerPausado : hover no toast
            TimerPausado --> TimerAtivo : mouseLeave
            ToastSaindo --> AnimacaoSaida : animação de transição
            AnimacaoSaida --> ToastRemovido : animação completa
        }

        ToastRemovido --> FilaAtiva : próximo toast na fila
        ToastRemovido --> FilaVazia : fila vazia
    }

    note right of Provedor
        Posições:
        - top-start, top, top-end
        - bottom-start, bottom, bottom-end

        Opções:
        - timeout (auto-dismiss)
        - actionsSlot (botões de ação)
        - icon, color
    end note
```

---

## 10. Visão Geral: Hierarquia de Estados do Sistema

```mermaid
stateDiagram-v2
    state "Reshaped Design System" as RDS {
        state "Camada de Tema" as TL {
            ThemeProvider --> ModoDeCor
            ThemeProvider --> NomeDoTema
            ModoDeCor --> claro
            ModoDeCor --> escuro
        }

        state "Camada de Componentes" as CL {
            state "Componentes de Formulário" as FC {
                TextField
                TextArea
                NumberField
                Select
                Checkbox
                Radio
                Switch
                Slider
                Calendar
                PinField
            }

            state "Componentes Interativos" as IC {
                Accordion
                Tabs
                Modal
                Flyout
                Popover
                DropdownMenu
                Carousel
                Toast
            }

            state "Componentes de Exibição" as DC {
                Button
                Alert
                Progress
                Skeleton
                Avatar
                Badge
            }
        }

        state "Camada de Contexto" as CTX {
            FormControl --> FC : injeta disabled, hasError, required
            ThemeContext --> CL : injeta theme, colorMode
            CheckboxGroupContext --> Checkbox : injeta valor do grupo
            RadioGroupContext --> Radio : injeta valor do grupo
            FlyoutContext --> Popover : injeta estado do flyout
            FlyoutContext --> DropdownMenu
        }
    }
```

---

## Legenda

| Elemento | Significado |
|----------|-------------|
| `[*]` | Estado inicial / final |
| `-->` | Transição de estado |
| `<<choice>>` | Ponto de decisão |
| Estado aninhado | Sub-máquina de estados |
| `note` | Informação contextual / metadados |
| `reason: xxx` | Razão passada nos callbacks de fechamento |

## Referências de Arquivos

| Componente | Arquivo Principal |
|------------|-------------------|
| Flyout | `packages/reshaped/src/components/Flyout/FlyoutControlled.tsx` |
| Modal | `packages/reshaped/src/components/Modal/Modal.tsx` |
| Overlay | `packages/reshaped/src/components/Overlay/Overlay.tsx` |
| Theme | `packages/reshaped/src/components/Theme/Theme.tsx` |
| FormControl | `packages/reshaped/src/components/FormControl/FormControl.tsx` |
| Accordion | `packages/reshaped/src/components/Accordion/Accordion.tsx` |
| Tabs | `packages/reshaped/src/components/Tabs/Tabs.tsx` |
| Carousel | `packages/reshaped/src/components/Carousel/Carousel.tsx` |
| Toast | `packages/reshaped/src/components/Toast/Toast.tsx` |
| useToggle | `packages/headless/src/hooks/useToggle.ts` |
