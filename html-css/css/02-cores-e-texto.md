CSS 2 — Cores, fontes e texto
=============================

Cores
-----

```css
color: red;                    /* nome */
color: #ff8800;                /* hexadecimal */
color: rgb(255 136 0);         /* RGB */
color: hsl(30 100% 50%);       /* matiz, saturação, luminosidade */
background-color: rgb(0 0 0 / 50%);  /* com transparência */
```

Texto e fontes
--------------

```css
font-family: "Segoe UI", Arial, sans-serif;  /* lista de reserva */
font-size: 1.125rem;     /* rem = relativo ao tamanho base (16px) */
font-weight: 700;        /* ou bold */
font-style: italic;
line-height: 1.6;        /* altura da linha: melhora a leitura */
text-align: center;      /* left, right, center, justify */
text-decoration: underline;
text-transform: uppercase;
letter-spacing: 1px;
```

Unidades: `px` (fixo), `rem`/`em` (relativas à fonte), `%` (relativo ao pai),
`vw`/`vh` (relativas à janela).

Veja: [02-cores-e-texto.html](02-cores-e-texto.html) (usa
[estilo-02.css](estilo-02.css)).

Exercícios
----------

1. Defina um fundo de página e uma cor de texto com bom contraste.
2. Estilize `h1` centralizado, em maiúsculas, com `letter-spacing`.
3. Use `line-height: 1.6` em um texto longo e compare com o padrão.
4. Escolha duas cores em hexadecimal e uma em `hsl`; ajuste a luminosidade.

Anterior: [Primeiros estilos](01-primeiros-estilos.md) ·
Próxima: [Modelo de caixa](03-modelo-de-caixa.md)
