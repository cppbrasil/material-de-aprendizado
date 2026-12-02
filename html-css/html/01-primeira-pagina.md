HTML 1 — Primeira página
========================

**HTML** (HyperText Markup Language) descreve a *estrutura* de uma página
usando **tags** entre `<` e `>`. A maioria vem em par: abertura e fechamento.

```html
<p>Olá, mundo!</p>
```

Esqueleto de toda página
------------------------

```html
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8">
    <title>Título na aba</title>
  </head>
  <body>
    <h1>Conteúdo visível</h1>
  </body>
</html>
```

- `<!DOCTYPE html>`: avisa que é HTML5.
- `<html lang="pt-BR">`: raiz; informa o idioma.
- `<head>`: informações *sobre* a página (codificação, título).
- `<body>`: o que aparece na tela.
- `charset="UTF-8"` garante acentos corretos.

Veja: [01-primeira-pagina.html](01-primeira-pagina.html)

Exercícios
----------

1. Crie `ola.html` com o esqueleto acima e mostre seu nome em um `<h1>`.
2. Mude o `<title>` e veja o que muda na aba do navegador.
3. Adicione um comentário `<!-- isto não aparece -->` e confirme.
4. Remova o `charset` e escreva "ação" — o que acontece? Depois restaure.

Próxima: [Texto, links e imagens](02-texto-links-imagens.md)
