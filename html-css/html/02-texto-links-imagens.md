HTML 2 — Texto, links e imagens
===============================

Texto
-----

- `<h1>` a `<h6>`: títulos (use um único `<h1>` por página).
- `<p>`: parágrafo.
- `<strong>` (importância/negrito) e `<em>` (ênfase/itálico).
- `<br>`: quebra de linha; `<hr>`: linha horizontal.

Links
-----

```html
<a href="https://developer.mozilla.org/pt-BR/">MDN</a>
<a href="01-primeira-pagina.html">Outra página do meu site</a>
<a href="https://example.com" target="_blank" rel="noopener">Nova aba</a>
```

Imagens
-------

```html
<img src="foto.jpg" alt="Descrição da foto" width="300">
```

O atributo `alt` é obrigatório: ajuda leitores de tela e aparece se a imagem
não carregar. `<img>` não tem tag de fechamento.

**Atributos** (`href`, `src`, `alt`) ficam na tag de abertura: `nome="valor"`.

Veja: [02-texto-links-imagens.html](02-texto-links-imagens.html)

Exercícios
----------

1. Escreva um texto sobre você com `<h1>`, dois `<h2>` e parágrafos.
2. Destaque três palavras com `<strong>` e `<em>`.
3. Crie 3 links: um externo, um para a lição anterior, um que abre em nova aba.
4. Insira uma imagem da internet (use a URL em `src`) com `alt` adequado.

Anterior: [Primeira página](01-primeira-pagina.md) ·
Próxima: [Listas e tabelas](03-listas-e-tabelas.md)
