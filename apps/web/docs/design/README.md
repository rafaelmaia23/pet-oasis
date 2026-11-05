# Protótipos das telas — vitrine do Pet Oasis

Referência visual das telas da vitrine, desenhadas em três larguras (mobile 390, tablet 768,
desktop 1280) sobre os tokens de [`../design-system.md`](../design-system.md). É **entrada para
implementar**, não código que roda: cada tela é um `.dc.html` em [`telas/`](telas/).

## Como ler um `.dc.html`

- É HTML com a estrutura, o texto, o espaçamento e os estados da tela. Um `<x-dc>` marca o
  conteúdo; `<sc-if>`, `<sc-for>` e `{{x}}` são o formato do canvas onde foram desenhadas
  (condição, laço e valor) e viram JSX/props no Next.
- O bloco `<script type="text/x-dc">` no fim tem os **dados de exemplo e o estado** da tela
  (variante escolhida, filtros, ordenação). Os dados são de mentira; o formato mostra o que a
  tela precisa receber.
- Os arquivos **não abrem sozinhos no navegador**: dependem do runtime do canvas (`support.js`),
  que não está no repo. Leia como código-fonte.

## O que **não** copiar

- Alturas fixas (`height: 2400px`), rodapé com `position: absolute` e `overflow: hidden` no
  raiz: existem só para a arte caber numa prancha do canvas. No Next o layout flui.
- As classes `po-*` do CSS do protótipo: o equivalente já existe nos tokens do `globals.css` e
  nos componentes do shadcn (tabela abaixo).
- Os controles tracejados "Tipo de lista" e "Estado da tela": servem para alternar variações no
  protótipo. Na aplicação a variação vem da rota e da resposta da API.
- Textos de exemplo (descrição, benefícios, produtos): vêm da API.

## Telas, rotas e API

As rotas são **sugestão** a confirmar antes de implementar; os endpoints são os de
[`apps/api/docs/guides/integrating-with-the-api.md`](../../../api/docs/guides/integrating-with-the-api.md).

| Tela | Arquivos | Rota sugerida | API |
|---|---|---|---|
| Home | `Hero-*` (+ `Mobile-Menu`) | `/` | `GET /products?sort=createdAt`, `GET /categories` |
| Categorias e tags | `Categorias-*` | `/categorias` | `GET /categories`, `GET /tags`, `GET /products` |
| Produtos (lista geral) | `Produtos-*` | `/produtos` | `GET /products` (filtros, `sort`, paginação por offset) |
| Lista por categoria, marca, espécie ou tag | `Lista-*` | a mesma lista com filtro na URL | `GET /products?category=&tag=&brand=&species=`, `GET /brands` |
| Detalhe do produto | `Produto-*` | `/produtos/[slug]` | `GET /products/:idOrSlug` |
| Visão rápida (só desktop) | `VisaoRapida-Desktop` | modal sobre a grade | `GET /products/:idOrSlug` |
| Resultados da busca | `Busca-*` | `/busca?q=` | `GET /products?q=&sort=relevance` (mínimo 2 letras) |
| Componentes | `Componentes` | — | — |

`*` = `Mobile`, `Tablet` e `Desktop`. O mapa completo de páginas (inclui autenticação, área do
cliente e back-office, ainda sem desenho) está no canvas do protótipo.

## Componentes

A tela `Componentes.dc.html` lista tudo o que as páginas usam, com o nome da classe do
protótipo. Correspondência com o que o app já tem:

| No protótipo | No app |
|---|---|
| `po-cta-pri`, `po-btn-primary`, `po-add` | `Button` (default) |
| `po-cta-hl`, `po-promo` | `Button` `variant="highlight"` |
| `po-cta-ink`, `po-btn-ghost`, `po-pet-cta` | `Button` (secondary, ghost e outline) |
| `po-card`, `po-cat` | `Card` |
| `po-disc`, selo de espécie, `po-count` | `Badge` |
| `po-search`, campos de preço | `Input` (+ `Label`) |
| `po-chip` (filtro e embalagem) | `ToggleGroup` / `Toggle` |
| `po-ibtn`, `po-ctrl`, `po-fav`, `po-soc` | `Button` `size="icon"` |
| preço (`R$ 189,90`) | `Money` (a API devolve centavos) |
| estado vazio | `EmptyState` |

Ainda **não existem** no app e saem destas telas: `Header`, `Footer`, `ProductCard`,
`CategoryCard`, `Breadcrumb`, `Pagination` (e "Carregar mais"), `QuantityStepper`,
`VariantPicker`, `Gallery`, `StockStatus`, `PriceBlock` (preço + riscado + desconto) e
`ListHeader`.

## Limites da API que o desenho já respeita

- Não há contagem de produtos por categoria: as telas não mostram contagem.
- Espécie e tag não têm página própria: são parâmetros de `GET /products`. Cães e Gatos são
  espécie, não categoria.
- Não existe ordenação por mais vendidos; `sort` aceita `createdAt`, `name`, `price` e
  `relevance`. O padrão da lista é "Mais recentes".
- Carrinho, favoritos, aviso de reposição, avaliações e frete por CEP não têm rota: os botões
  estão desenhados, mas ainda não fazem nada. A adoção de animais não está na vitrine.
- O aviso "você digitou X, mostrando Y" da busca depende de a API devolver o termo corrigido, o
  que hoje não está confirmado.
- Preço, preço de comparação, estoque, SKU e rótulo vêm **por variante**; trocar a embalagem
  muda tudo isso na tela de detalhe.

## Regras que valem para toda tela

Alvos de toque de 44 px, anel de foco visível, raio de 12 px, transição de 120 ms e a versão
dark de toda cor e componente (regra de [`../design-system.md`](../design-system.md)). Os
protótipos têm alternância de tema para conferir.
