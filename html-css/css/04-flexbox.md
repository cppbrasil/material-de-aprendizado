CSS 4 — Flexbox
================

**Flexbox** organiza itens em uma linha ou coluna, distribuindo espaço.
Aplique `display: flex` no **contêiner**; os filhos viram itens flexíveis.

```css
.menu {
  display: flex;
  flex-direction: row;            /* row (padrão) ou column */
  justify-content: space-between; /* eixo principal */
  align-items: center;            /* eixo transversal */
  gap: 16px;                      /* espaço entre itens */
  flex-wrap: wrap;                /* quebra de linha quando faltar espaço */
}

.item   { flex: 1; }              /* ocupa o espaço disponível */
```

`justify-content`: `flex-start`, `center`, `flex-end`, `space-between`,
`space-around`, `space-evenly`.
`align-items`: `stretch`, `flex-start`, `center`, `flex-end`.

Truque clássico — centralizar algo na tela:

```css
.tela { display: flex; justify-content: center; align-items: center; min-height: 100vh; }
```

Veja: [04-flexbox.html](04-flexbox.html) (usa [estilo-04.css](estilo-04.css)).

Exercícios
----------

1. Faça um menu horizontal com links espaçados usando `gap`.
2. Alinhe logo à esquerda e links à direita com `justify-content: space-between`.
3. Crie três cartões lado a lado com `flex: 1` e `flex-wrap: wrap`.
4. Centralize uma caixa na tela (horizontal e vertical).
5. Jogue [Flexbox Froggy](https://flexboxfroggy.com/#pt-br).

Anterior: [Modelo de caixa](03-modelo-de-caixa.md) ·
Próxima: [Grid e responsividade](05-grid-e-responsividade.md)
