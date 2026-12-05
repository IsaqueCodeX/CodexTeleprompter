# Codex Teleprompter

Teleprompter web minimalista, universal e 100% offline, projetado em arquivo único (`index.html`) para gravações de vídeo, narrações, podcasts e apresentações em estúdio.

## Visão Geral

O **Codex Teleprompter** elimina distrações e dependências externas. Basta abrir o arquivo localmente no navegador ou hospedá-lo em qualquer serviço estático (GitHub Pages / Vercel) para colar roteiros em texto puro ou Markdown e controlar a leitura com precisão de hardware.

- **Arquivo único & Zero dependências:** HTML, CSS e JavaScript puros, sem build step, sem frameworks e sem backend.
- **Offline-first:** Funciona integralmente sem internet, com fallback tipográfico nativo.
- **Privacidade local:** Todos os roteiros, marcações de blocos gravados e preferências de leitura ficam salvos exclusivamente no `localStorage` do navegador.

---

## Recursos Principais

- **Biblioteca de Roteiros:** Crie, renomeie, alterne, importe (clique ou *drag-and-drop* de `.md`/`.txt`), exporte em Markdown e exclua múltiplos roteiros localmente.
- **Rolagem Sub-pixel (`requestAnimationFrame`):** Movimento contínuo e estável de `10 px/s` a `160 px/s`, com ajuste em tempo real durante a leitura.
- **Telemetria em Tempo Real:** Cronômetro sincronizado com a rolagem, progresso em `%`, contagem automática de palavras faladas e tempo estimado recalculado conforme a velocidade.
- **Guia da Linha dos Olhos:** Faixa de foco no terço superior com máscara suave de contraste para manter o olhar fixo próximo à lente.
- **Modo Espelhado (Flip X):** Inversão horizontal instantânea para uso com teleprompters físicos de vidro (*beam-splitter*).
- **Contagem Regressiva de Estúdio:** Preparação opcional de `3s` antes de iniciar a rolagem.
- **Modo Foco (Tela Cheia):** Oculta a barra superior e o rail lateral; o dock inferior reaparece automaticamente ao aproximar o mouse da borda inferior.
- **Checklist por Bloco:** Marque parágrafos ou seções já gravados para acompanhar o progresso de tomadas longas.

---

## Sintaxe Suportada

O parser aceita tanto **texto puro** quanto **Markdown** com marcações de palco:

| Sintaxe | Comportamento no Teleprompter |
| :--- | :--- |
| `# Título` / `## Capítulo` / `### Bloco` | Gera seções estruturais e popula automaticamente o índice lateral de capítulos. |
| `[VISUAL: ...]` / `[NOTA: ...]` / `[PAUSA]` | Renderizado como nota de palco discreta (pode ser ocultada com `V`). |
| `**[CÂMERA]**` / `**[AVATAR]**` / `CÂMERA:` | Destaque lateral em âmbar para trechos em vídeo. |
| `**[OFF]**` / `**[NARRAÇÃO]**` / `OFF:` | Destaque lateral em índigo para trechos em narração *off*. |
| `**texto**` | Sublinhado de ênfase vocal durante a leitura. |
| `*texto*` | Itálico suave para nuances de entonação. |

---

## Atalhos de Teclado

| Atalho | Ação |
| :--- | :--- |
| `Space` | Iniciar / Pausar rolagem |
| `↑` / `↓` | Aumentar / Diminuir velocidade (`±4 px/s`) |
| `+` / `-` | Aumentar / Diminuir tamanho da fonte (`±2px`) |
| `G` | Mostrar / Ocultar guia da linha dos olhos |
| `V` | Mostrar / Ocultar notas de palco (`[...]`) |
| `M` | Ativar / Desativar modo espelhado (Flip X) |
| `C` | Mostrar / Ocultar rail lateral de capítulos |
| `E` | Alternar entre modo **Leitura** e **Editor** |
| `F` | Ativar / Sair do modo **Foco** (Tela Cheia) |
| `R` | Voltar ao topo e zerar o cronômetro |
| `Esc` | Cancelar contagem regressiva ou sair do modo Foco |

---

## Como Usar Localmente

1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/codex-teleprompter.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador (Chrome, Edge, Firefox ou Safari).
3. Clique em **Editor** (ou pressione `E`), cole seu roteiro ou arraste um arquivo `.md`/`.txt`.
4. Volte para **Leitura** e pressione `Space` para gravar.

---

## Deploy

Como o projeto é estático e não exige etapa de build, o deploy leva menos de 1 minuto:

### GitHub Pages
1. Suba o `index.html` e o `README.md` para a branch `main` do seu repositório.
2. Acesse **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e a pasta `/ (root)`.
4. Salve e aguarde a publicação da URL.

### Vercel
1. Acesse [vercel.com](https://vercel.com) e clique em **Add New → Project**.
2. Importe o repositório do GitHub.
3. Mantenha **Framework Preset** como `Other` e deixe os comandos de build em branco.
4. Clique em **Deploy**.

---

## Estrutura do Projeto

```text
codex-teleprompter/
├── index.html   # Aplicação completa (HTML, CSS e JS)
└── README.md    # Documentação do projeto
```

---

## Licença

Distribuído sob a licença **MIT**. Sinta-se livre para usar, adaptar e evoluir conforme o seu fluxo de produção.
