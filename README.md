# A Estante

Catálogo pessoal de livros de culinária — um site estático de página única, com estética riográfica. A coleção em conversa consigo mesma.

## Modos

- **O mapa** — dispersão 2D dos livros em dois eixos: técnica/ciência ↔ história/identidade (horizontal) e honra a tradição ↔ reinventa/questiona (vertical).
- **O globo** — globo interativo (Natural Earth 110m) com os países que o acervo cobre.
- **Próximos livros** — a wishlist e as sugestões, com o porquê de cada uma.
- **A roleta** — provocações aleatórias pra atravessar a estante.
- **O debate** — grafo de forças com as **tensões** (livros que discordam, em vermelho tracejado) e as **complementaridades** (livros que se completam, em verde) do acervo. Arraste os nós, toque numa linha pra ler o argumento, num livro pra ver o que ele propõe.

## Arquitetura

- **`index.html`** — engine de renderização (HTML + CSS + JS puro, sem dependências além das fontes do Google). Os dados do catálogo estão **embutidos** no próprio arquivo, então o site é 100% estático e não faz nenhuma chamada de rede em runtime.
- **`catalogo.json`** — a **fonte da verdade** dos dados (livros, posições nos eixos, pinos do globo, sugestões). Para atualizar o site, edite este arquivo e regenere o bloco de dados embutido em `index.html`.
- **`COMO_ATUALIZAR.md`** — guia de como editar o catálogo e regerar a página.
- **`vercel.json`** — configuração de deploy estático.

## Deploy

Site estático puro: não há build. O `index.html` na raiz é servido diretamente. Ligado ao Git, cada push para a branch principal publica automaticamente.
