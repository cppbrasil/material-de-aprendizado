CSS 5 — Grid e responsividade
=============================

Grid
----

Flexbox é para **uma dimensão** (linha ou coluna); **Grid** para **duas**
(linhas e colunas).

```css
.galeria {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* 3 colunas iguais */
  gap: 16px;
}

/* colunas que se ajustam sozinhas, sem media query */
.auto {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
}

.largo { grid-column: span 2; }  /* item ocupa 2 colunas */
```

Responsividade
--------------

1. Inclua no `<head>`:
   `<meta name="viewport" content="width=device-width, initial-scale=1">`
2. Use unidades relativas (`%`, `rem`, `fr`) e `max-width`.
3. Use **media queries** para mudar o estilo conforme a tela:

```css
@media (max-width: 600px) {
  .galeria { grid-template-columns: 1fr; }
}
```

4. Imagens flexíveis: `img { max-width: 100%; height: auto; }`

Veja: [05-grid-e-responsividade.html](05-grid-e-responsividade.html) (usa
[estilo-05.css](estilo-05.css)). Redimensione a janela!

Exercícios
----------

1. Crie uma galeria de 6 caixas em 3 colunas.
2. Faça a primeira caixa ocupar 2 colunas (`grid-column: span 2`).
3. Adicione uma media query para 1 coluna em telas pequenas.
4. Teste no modo dispositivo do navegador (F12 → ícone de celular).
5. Jogue [Grid Garden](https://cssgridgarden.com/#pt-br).

Anterior: [Flexbox](04-flexbox.md) ·
Próximo passo: [Projeto final](../projeto-final/index.html)
