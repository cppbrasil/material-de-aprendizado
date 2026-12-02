CSS 3 — Modelo de caixa
=======================

Todo elemento é uma **caixa** com quatro camadas, de dentro para fora:

```
┌──────────── margin ────────────┐
│  ┌──────── border ─────────┐   │
│  │  ┌──── padding ─────┐   │   │
│  │  │     conteúdo     │   │   │
│  │  └──────────────────┘   │   │
│  └─────────────────────────┘   │
└────────────────────────────────┘
```

```css
.caixa {
  width: 300px;
  padding: 16px;                 /* espaço interno */
  border: 2px solid #333;        /* borda */
  margin: 24px auto;             /* espaço externo; auto centraliza */
  border-radius: 8px;            /* cantos arredondados */
  box-shadow: 0 2px 8px rgb(0 0 0 / 20%);
}

* { box-sizing: border-box; }    /* width inclui padding e borda */
```

- Atalhos: `padding: 10px 20px;` (vertical horizontal) ou
  `padding: 1px 2px 3px 4px;` (topo, direita, baixo, esquerda).
- Elementos **block** (`div`, `p`, `h1`) ocupam a linha toda; **inline**
  (`span`, `a`) acompanham o texto. `display: inline-block` mistura os dois.
- Sempre use `box-sizing: border-box` — evita contas surpresa.

Veja: [03-modelo-de-caixa.html](03-modelo-de-caixa.html) (usa
[estilo-03.css](estilo-03.css)).

Exercícios
----------

1. Faça um "cartão" com borda, padding, sombra e cantos arredondados.
2. Centralize o cartão horizontalmente com `margin`.
3. Remova `box-sizing: border-box` e compare a largura real da caixa.
4. Use as ferramentas do desenvolvedor (F12 → inspecionar) para ver as
   camadas de uma caixa.

Anterior: [Cores e texto](02-cores-e-texto.md) ·
Próxima: [Flexbox](04-flexbox.md)
