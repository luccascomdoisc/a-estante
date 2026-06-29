# Como atualizar "A Estante"

Este projeto tem **dois arquivos que andam juntos**:

- **`catalogo.json`** — a **FONTE DA VERDADE**. Todo o conteúdo (livros, países do globo, sugestões) mora aqui. É só isto que você edita.
- **`estante.html`** — o **MOTOR** (visual risográfico, mapa de 2 eixos, globo, roleta, "pergunte à estante"). Ele carrega uma cópia do catálogo *assada* dentro dele, num bloco demarcado. Você quase nunca mexe aqui à mão.

---

## O ciclo de atualização (para qualquer chat do Projeto)

1. **Leia o `catalogo.json`** atual (está na base de conhecimento do Projeto).
2. **Edite só o `catalogo.json`** — adicione/altere um livro, um pino do globo ou uma sugestão.
3. **Regenere o `estante.html`**: troque tudo entre as linhas
   `/* ===== DADOS DA ESTANTE ... NÃO EDITE À MÃO ===== */`
   e
   `/* ===== FIM DOS DADOS ... ===== */`
   pela linha `const CATALOGO = «conteúdo novo do catalogo.json»;`. **Nada mais no HTML muda** — nem o globo, nem o CSS, nem o resto do JS.
4. **Re-suba os dois arquivos** no Projeto, **substituindo** os antigos (não acumule versões `v2`, `v3`…).

> **Atalho seguro:** peça ao chat → *"Leia o catalogo.json, faça [a mudança], e regenere o estante.html assando o catálogo novo no bloco de dados demarcado, sem tocar em mais nada. Valide o JSON e a sintaxe do JS."*

---

## Esquema do `catalogo.json`

**`books[]`** (os 25 livros que você tem):
- `t` título · `a` autor · `y` ano · `th` tema
- `mx` eixo horizontal **0–100** → 0 = técnica/ciência, 100 = história/identidade
- `my` eixo vertical **0–100** → 0 = honra/transmite a tradição, 100 = reinventa/questiona
- `p` proposta (o que o livro defende) · `c` consulte quando · `f` a fagulha
- `d` "conversa com" → **títulos exatos** de outros livros da estante

**`pins[]`** (os países no globo):
- `name` país (em PT) · `lat` · `lon` · `theme` tema/cor · `cuisine` a cozinha ali
- `books` títulos que cobrem o lugar
- `geo` (opcional) nome do país **em inglês**, como no mapa-múndi, para **pintar** o país. Ilhas minúsculas não têm (ficam só com o alfinete).

**`suggestions[]`** (a aba "Próximos livros"):
- `g` grupo → `"t"` território (lugar novo, literal) · `"a"` aprofundar (técnica/tema, figurado)
- `title` · `author` · `th` tema · `tag` etiqueta · `why` por quê · `corr` "conversa com" (títulos da estante)

**Temas válidos** (`th`/`theme`): `ciencia`, `fermentacao`, `especiarias`, `italia`, `fogo`, `brasil`, `mundo`.

---

## Regras de ouro (pra não desandar o que foi construído)

- **Eixo vertical:** a pergunta NÃO é "o livro fala de tradição?", e sim **"ele quer que a tradição continue igual (sobe) ou mexe no que a gente entende por ela (desce)?"**. *In Bibi's Kitchen* lá no alto (herança oral pura); *Noma* e *As Mentiras da Nonna* lá embaixo.
- **Granularidade dos pinos:** pino na **menor unidade geográfica que o CONTEÚDO do livro sustenta** — e a **mesma régua vale pra todo país** (EUA, Brasil, China…). Livro regional (ex.: *Caipira da Paulistânia*) → estado/região; livro nacional → país. Sem zoom de favorito.
- **Livros sem cozinha fixa** (universais): ancorados por **autor ou escola** (SFAH no Irã, Noma na Dinamarca). Podem ter **mais de um país** (estilo *Islas*).
- **Sugeridos NÃO entram no mapa:** o campo `d` dos `books` só cita livros que você **tem**. Sugestões vivem só em `suggestions[]`.
- **Estética:** papel risográfico claro, **nada de dark mode**. O conserto de mobile (wrapper branco opaco + `color-scheme: light`) já está no HTML — **não remova**.
- **Capas** são estilizadas em CSS (o ambiente não puxa a arte real dos livros).
- O globo é desenhado sobre o mapa-múndi **Natural Earth (110m)**, embutido no HTML como `const WORLD`. Não precisa mexer nele para atualizar o catálogo.

---

## Opções de sincronização

- **Manual (hoje, zero setup):** edite o `catalogo.json`, regenere o `estante.html`, re-suba os dois. Simples e robusto.
- **Google Drive:** se os dois arquivos morarem numa pasta conectada do Drive, um chat pode **ler e gravar** a versão nova direto lá, fechando o ciclo sem upload manual.
- **App auto-editável (outro paradigma, futuro):** dá pra tornar o catálogo editável **dentro do próprio app**, salvo na memória do artefato (Live Artifact — só funciona depois de *publicado*). Aí você edita clicando, sem abrir chat — mas isso **desacopla** do `catalogo.json`. Peça se quiser seguir por esse caminho.
