# Panino Pizzas — site e cardápio digital

Site institucional e cardápio digital do **Panino Pizzas** (Lago Azul, Ibirité/MG), com o conceito **“Sabor que transforma momentos.”**

> **Status: prévia local para aprovação.**
> Nada foi publicado, hospedado ou enviado ao estabelecimento. **Não publique sem a autorização do Panino Pizzas** e sem antes resolver as pendências listadas em [`docs/pendencias-e-confirmacoes.md`](docs/pendencias-e-confirmacoes.md).

---

## Prévia local

Requisitos: Node.js 18 ou superior.

```powershell
cd C:\Users\Otávio\panino-pizzas
npm install        # só é necessário se a pasta node_modules não existir
npm start          # abre a prévia em http://127.0.0.1:5173/
```

O site é 100% estático (HTML, CSS, JS e imagens locais), sem framework e sem etapa de build. Também funciona abrindo `index.html` diretamente no navegador, mas a prévia pelo servidor local é recomendada.

### Scripts disponíveis

| Comando | O que faz |
| --- | --- |
| `npm start` / `npm run preview` | Sobe o servidor estático local em `http://127.0.0.1:5173/` (`scripts/serve.js`). |
| `npm run check` | Confere a integridade do cardápio (23 sabores × 5 tamanhos, 15 paninos + 6 adicionais, 7 calzones × 2 tamanhos, 4 massas, 20 bebidas, 3 sobremesas, galeria 4 oficiais + 4 ilustrativas) e se todas as imagens/fontes referenciadas no HTML existem (`scripts/check-menu.js`). |
| `npm run assets` | Regenera as imagens otimizadas em `assets/images/` a partir dos originais em `raw/` (`scripts/build-assets.js`, usa `sharp`). |

---

## O que o site tem

- **Abertura cinematográfica** com pizza em close, queijo derretido e movimento suave de câmera (Ken Burns), respeitando `prefers-reduced-motion`.
- **Manifesto** da marca com fotos oficiais e ilustrativas.
- **Destaques** do cardápio: Mineiríssima (foto oficial), panino e calzone (imagens ilustrativas).
- **Cardápio interativo** com dados vindos de um único arquivo editável (`data/menu.js`):
  - **Pizzas:** 5 tamanhos (Broto, M, G, GG, EXG), 23 sabores com preço por tamanho, até 2 sabores (o valor da pizza meio a meio é o do sabor mais caro), borda de Cheddar ou Catupiry (exceto Broto), quantidade e resumo fixo.
  - **Paninos:** 15 receitas, até 2 adicionais (6 opções) e quantidade.
  - **Calzones:** 7 receitas em 2 tamanhos (Grande e Gigante).
  - **Massas, bebidas e sobremesas:** adição rápida pelo botão `+` ou pelo modal com quantidade.
  - **Busca global** em todas as categorias, com resultados agrupados; em pizzas, o botão “Montar” leva direto ao sabor no montador.
- **Comanda** persistida no navegador (`localStorage`, chave `panino_pizzas_cart_v1`): alterar quantidade, remover, limpar, nome, endereço, observações e forma de pagamento. O pedido é montado e aberto no **WhatsApp `(31) 99518-5197`** (`5531995185197`). **Não há pagamento online.**
- **Galeria** em mosaico com 8 imagens (4 fotos oficiais do Instagram e 4 imagens ilustrativas Pexels), com legenda, crédito e lightbox.
- **Localização** com endereço, horários, telefones, Instagram e mapa do Google Maps incorporado.
- **SEO local**: título, descrição, Open Graph, Twitter Card, dados estruturados `Restaurant` (JSON-LD), favicons e âncoras semânticas.
- **Acessibilidade**: navegação por teclado nas abas e modais (`dialog` nativo), foco visível, `skip link`, contrastes AA, rótulos ARIA e respeito a movimento reduzido.
- **Sem chamadas a terceiros para fontes ou scripts**: fontes WOFF2 hospedadas localmente; o único recurso externo é o mapa incorporado do Google Maps (carregado com `loading="lazy"`).

---

## Estrutura do projeto

```
panino-pizzas/
├─ index.html                  # página única (todas as seções)
├─ css/styles.css              # estilos, animações e responsividade
├─ js/app.js                   # cardápio, busca, comanda, WhatsApp, galeria, menu mobile
├─ data/menu.js                # ÚNICO arquivo de conteúdo editável (cardápio, marca, horários, galeria)
├─ assets/
│  ├─ fonts/                   # Fraunces, Cormorant Garamond e Manrope (WOFF2)
│  └─ images/                  # imagens otimizadas em WebP/PNG/JPG usadas pelo site
├─ scripts/
│  ├─ serve.js                 # servidor de prévia local
│  ├─ check-menu.js            # verificação de integridade do cardápio e dos assets
│  └─ build-assets.js          # geração das imagens otimizadas a partir de raw/
├─ docs/                       # documentação para edição, créditos, pendências e publicação
├─ raw/                        # arquivos originais (NÃO publicar)
└─ package.json
```

---

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [`docs/guia-cardapio.md`](docs/guia-cardapio.md) | Como editar preços, sabores, adicionais, endereço, horários, WhatsApp e galeria. |
| [`docs/imagens-e-creditos.md`](docs/imagens-e-creditos.md) | Origem de cada imagem e fonte, marcações “Foto oficial” / “Imagem ilustrativa” e licenças. |
| [`docs/pendencias-e-confirmacoes.md`](docs/pendencias-e-confirmacoes.md) | O que precisa ser confirmado com o cliente antes de publicar. |
| [`docs/publicacao.md`](docs/publicacao.md) | Checklist e passos para publicar somente depois da autorização. |

---

## Verificações já realizadas nesta prévia

- `npm run check`: cardápio e referências locais do HTML aprovados.
- Testes funcionais automatizados com navegador real (desktop 1296×886 e mobile 390×844, com toque): 52 verificações no desktop e 17 no mobile, sem erros de console ou overflow horizontal.
- Lighthouse (no painel de prévia): **Acessibilidade 100, Boas práticas 100, SEO 100**.

> Os testes automatizados e os relatórios Lighthouse são ferramentas de apoio e ficam fora do pacote publicável. Antes de publicar, repita o teste do pedido no WhatsApp em um aparelho real e rode `npm run check` novamente após qualquer edição no cardápio.
