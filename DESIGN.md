# Método Primeiro Emprego — Documentação de Design

Landing page em `index.html` + `style.css` + `script.js`, sem build tools. Abra `index.html`
direto no navegador ou rode `npx serve .` na pasta.

Estilo de referência: Linear / Vercel / Stripe / Arc — dark mode premium, muito espaço em
branco (negativo), tipografia grande, cards com borda sutil + glass, poucos textos por bloco,
gradiente indigo→cyan como assinatura visual.

**Paleta**
| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#08090c` | fundo base |
| `--bg-elevated` | `#0d0f14` | seções alternadas |
| `--surface` | `rgba(255,255,255,.035)` | cards |
| `--text` / `--text-dim` / `--text-faint` | `#f5f6f8` / `#a1a5b0` / `#6b6f7a` | hierarquia de texto |
| `--accent-1 → --accent-2` | `#6366f1 → #22d3ee` | gradiente de marca (CTAs, títulos-chave, ícones) |
| `--success` / `--danger` | `#34d399` / `#f87171` | positivo / negativo (checklist, dores) |

**Tipografia:** Sora (display, títulos) + Inter (corpo). Títulos com `letter-spacing` negativo
(-0.02 a -0.03em) para efeito "premium/tech".

**Espaçamento:** seções com `padding: 120px 0` (80px no mobile); cards com `gap: 24px`;
`section-head` com `margin-bottom: 56px` — respiro generoso entre bloco e bloco.

---

## 1. Hero

- **Objetivo:** comunicar a promessa em <3s e gerar o primeiro clique.
- **Copy:** eyebrow "Método Primeiro Emprego" · H1 "Seu primeiro emprego não vai cair do céu.
  Vai ser construído." · subheadline com a promessa completa (LinkedIn, portfólio, currículo,
  networking, IA) · CTA duplo (primário + "ver como funciona").
- **Estrutura/Layout:** grid 2 colunas (60/40) — texto à esquerda, mockup à direita; em mobile
  empilha com o mockup vindo primeiro (`order:-1`) pra dar impacto visual imediato.
- **Imagem:** mockup 100% CSS/SVG (sem asset externo) simulando um "painel de perfil
  otimizado" — janela estilo browser com avatar, barras de progresso e dois chips flutuantes
  ("Entrevista marcada", "Perfil +300% visitas"). Fácil de trocar por print real do produto.
- **Ícones:** `sparkles` (eyebrow), `arrow-right` (CTA), `star` (avaliação), `user`,
  `file-check-2`, `message-circle`, `check-circle-2`, `trending-up` (mockup).
- **Animações:** fade-up ao carregar; mockup com `floatY` (flutuação infinita 6s); chips
  flutuantes com float invertido; seta do CTA desliza no hover.
- **Cores:** fundo com glow radial indigo/cyan atrás do texto; CTA em gradiente sólido;
  palavra "construído" em gradiente de texto.
- **Prova social:** stack de avatares + 5 estrelas. **Os números/avatares são placeholders —
  troque por dados reais (nº de alunos, avaliação real) antes de publicar.**

## 2. O Problema

- **Objetivo:** gerar identificação rápida com a dor (sem parecer vitimização).
- **Copy:** 4 cards curtíssimos, formato "fato + consequência em negrito". Fecho de seção:
  "O problema nunca foi você. Foi a falta de método." (vira a chave pra seção da solução).
- **Layout:** grid de 4 colunas (2 no tablet, 1 no mobile), cards iguais, ícone no topo.
- **Ícones:** `inbox`, `lock`, `eye-off`, `brain-circuit` — todos em vermelho (`--danger`) pra
  reforçar a tensão antes da resolução.
- **Animação:** reveal em cascata (delay incremental por card ao entrar na viewport).
- **Hierarquia:** ícone > frase-fato (cinza) > consequência (branco/negrito) — o olho pousa no
  contraste de peso, não no texto todo.

## 3. A Solução — Fluxo do Método

- **Objetivo:** mostrar que existe um sistema linear, não uma lista solta de dicas.
- **Copy:** eyebrow "A solução" · título "O Método Primeiro Emprego" · descrição de uma linha.
- **Estrutura:** stepper vertical central (pills conectadas por setas) — Mentalidade →
  LinkedIn → Portfólio → Currículo → Networking → Entrevista → Primeiro Emprego (pill final em
  gradiente sólido, destacando o resultado).
- **Ícones:** `brain`, `id-card`, `layers`, `file-text`, `users`, `message-circle`, `rocket`.
- **Animação:** hover em cada pill (leve scale + borda acesa); fade-in do fluxo inteiro ao
  entrar na tela.
- **Cores:** seção em `--bg-elevated` pra separar visualmente da anterior; step final com
  fundo em gradiente cheio (único elemento "sólido colorido" da seção).

## 4. O que você vai aprender (Módulos)

- **Objetivo:** apresentar o conteúdo sem parecer uma ementa burocrática.
- **Copy:** 6 cards, um por módulo — número + ícone + título + 4 bullets curtos (não
  parágrafos).
- **Layout:** grid 3×2 (2 colunas no tablet, 1 no mobile), cards com número fantasma no topo
  (`01`–`06`) estilo editorial.
- **Ícones por módulo:** `brain`, `id-card`, `award`, `file-text`, `share-2`,
  `message-circle`.
- **Animação:** hover eleva o card (`translateY -6px`) com sombra difusa; reveal em cascata.
- **Hierarquia:** número (fantasma, pequeno) → ícone (cor de destaque) → título (bold) →
  bullets (dim, com marcador em ponto colorido).

## 5. Bônus

- **Objetivo:** aumentar valor percebido da oferta sem parecer "enchimento".
- **Copy:** 7 cards curtos — nome do bônus + 1 frase de benefício + tag "Bônus 0X".
- **Layout:** grid de 4 colunas (2/1 responsivo); fundo da seção com glow radial no topo pra
  dar destaque de "área especial".
- **Ícones:** `calendar-heart`, `file-pen-line`, `id-card`, `message-square-text`, `bot`,
  `search`, `calendar-check-2`.
- **Animação:** hover com borda acendendo em `--accent-1` + leve elevação.
- **Cores:** tag do bônus em cyan uppercase pequena — reforça "bônus" como categoria, não
  módulo.

## 6. Para quem é / não é

- **Objetivo:** qualificar o lead (aumenta conversão de quem compra e reduz reembolso).
- **Copy:** duas listas de 4–5 itens, direto ao ponto, sem justificar demais.
- **Layout:** grid 2 colunas lado a lado — verde ("é pra você") vs. vermelho ("não é pra
  você") — contraste visual imediato sem precisar ler tudo.
- **Ícones:** `check-circle-2` / `x-circle` nos headers; `check` / `x` em cada item.
- **Cores:** fundo com gradiente sutil verde (`fit-yes`) e vermelho (`fit-no`) por trás dos
  cards, bem discreto (8% de opacidade) — dá personalidade sem gritar.

## 7. Depoimentos

- **Objetivo:** prova social qualitativa.
- **Copy:** 3 cards com citação em itálico + 5 estrelas + nome/avatar.
- **Layout:** grid de 3 colunas, cards simétricos.
- **Placeholders:** nomes genéricos ("Aluno(a) do método") e nota abaixo da seção avisando
  que são ilustrativos. **Troque por depoimentos reais (print, vídeo ou texto autorizado)
  antes de publicar** — depoimento fabricado é problema tanto ético quanto legal (CDC/Procon).
- **Ícones:** `star` (rating).
- **Animação:** reveal em cascata igual às demais seções de cards.

## 9. Oferta

- **Objetivo:** apresentar preço com ancoragem de valor e reduzir fricção de decisão.
- **Copy:** stack de valor (método + 7 bônus, cada um com "valor" riscado) → total riscado →
  preço final em destaque (R$29,90) → CTA grande → selos de garantia/segurança.
- **Layout:** card único centralizado, largura máxima 560px — foco total, zero distração ao
  redor.
- **Ícones:** um por item da lista (`package`, `calendar-heart`, `file-pen-line`, `id-card`,
  `message-square-text`, `bot`, `search`, `calendar-check-2`), mais `shield-check`, `lock`,
  `infinity` nos selos finais.
- **Animação:** nenhuma decorativa aqui de propósito — seção de conversão pede clareza, não
  distração.
- **Cores:** preço em gradiente de texto grande (4rem); linha pontilhada separando "total" do
  "preço final" pra guiar o olho na ancoragem.
- **Nota:** os valores de cada bônus (R$47, R$37 etc.) são sugestões de ancoragem — ajuste
  para os valores que fizerem sentido pro seu posicionamento.

## 10. FAQ

- **Objetivo:** remover as últimas objeções antes da compra.
- **Estrutura:** accordion (uma pergunta aberta por vez), 7 perguntas essenciais (experiência
  prévia, área de atuação, prazo, acesso, garantia, pagamento, mensalidade).
- **Ícones:** `chevron-down` que rotaciona 180° ao abrir.
- **Animação:** `max-height` transition suave (0.35s) — sem "pulo" de layout.
- **Layout:** largura contida (`container-narrow`, 760px) — texto longo em coluna estreita lê
  melhor.

## 11. Footer

- **Objetivo:** fechar com credibilidade e compliance (não gerar expectativa irreal).
- **Estrutura:** marca + tagline · 3 colunas de links (Página / Legal / Contato) · linha
  inferior com copyright + disclaimer de resultados.
- **Copy:** disclaimer "Resultados dependem de esforço individual e não são garantidos" —
  importante manter isso num infoproduto de carreira, é o padrão ético do mercado.

---

## Pontos de atenção antes de publicar

1. **Prova social do hero e depoimentos são placeholders.** Substitua nomes, avatares e
   números por dados reais — não publique estatística ou depoimento fabricado.
2. **Valores dos bônus na oferta são sugestões de ancoragem**, ajuste conforme sua estratégia.
3. **E-mail de contato no rodapé é fictício** (`contato@metodoprimeiroemprego.com.br`) — troque
   pelo canal real de suporte.
4. **Link de checkout:** o botão de compra aponta para `#oferta` (âncora); troque o `href` do
   `.offer-cta` e do `.sticky-cta` pelo link real da plataforma de pagamento quando tiver.
