CSS 1 — Primeiros estilos e seletores
=====================================

**CSS** (Cascading Style Sheets) controla a *aparência*: cores, fontes,
espaçamentos e layout.

Uma regra CSS
-------------

```css
seletor {
  propriedade: valor;
}
```

Três formas de aplicar CSS
--------------------------

1. **Arquivo externo** (a melhor): `<link rel="stylesheet" href="estilo.css">`
   dentro do `<head>`.
2. Bloco `<style>` no `<head>`.
3. Atributo `style="..."` na tag (evite).

Seletores
---------

```css
p { color: navy; }              /* por tag */
.destaque { background: yellow; } /* por classe: class="destaque" */
#topo { font-size: 2rem; }      /* por id: id="topo" (único na página) */
nav a { text-decoration: none; }  /* a dentro de nav */
a:hover { color: red; }           /* pseudo-classe: mouse em cima */
h1, h2 { font-family: Georgia; }  /* vários seletores */
```

**Cascata**: quando duas regras conflitam, vence a mais específica
(id > classe > tag); em empate, a que vem por último.

Veja: [01-primeiros-estilos.html](01-primeiros-estilos.html) (usa
[estilo-01.css](estilo-01.css)).

Exercícios
----------

1. Pegue uma página HTML sua e ligue um arquivo `estilo.css`.
2. Pinte todos os `<h2>` de uma cor e dê a uma classe `.aviso` fundo amarelo.
3. Faça os links mudarem de cor no `:hover`.
4. Descubra por que um `id` vence uma classe: crie um conflito e teste.

Anterior: [Semântica](../html/05-semantica.md) ·
Próxima: [Cores, fontes e texto](02-cores-e-texto.md)
