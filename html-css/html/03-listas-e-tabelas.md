HTML 3 — Listas e tabelas
=========================

Listas
------

```html
<ul>              <!-- sem ordem (marcadores) -->
  <li>Pão</li>
  <li>Leite</li>
</ul>

<ol>              <!-- ordenada (números) -->
  <li>Ligar o computador</li>
  <li>Abrir o editor</li>
</ol>
```

Listas podem ser aninhadas: coloque um `<ul>` dentro de um `<li>`.

Tabelas
-------

```html
<table>
  <thead>
    <tr><th>Dia</th><th>Aula</th></tr>
  </thead>
  <tbody>
    <tr><td>Segunda</td><td>HTML</td></tr>
  </tbody>
</table>
```

- `<tr>` linha, `<th>` célula de cabeçalho, `<td>` célula de dado.
- `colspan="2"` / `rowspan="2"` mesclam células.
- Use tabelas só para **dados**, nunca para organizar o layout.

Veja: [03-listas-e-tabelas.html](03-listas-e-tabelas.html)

Exercícios
----------

1. Faça uma lista de compras (`<ul>`) e uma receita passo a passo (`<ol>`).
2. Aninhe uma sublista em um dos itens.
3. Monte uma tabela com seu horário semanal (3 colunas, 4 linhas).
4. Use `colspan` para criar uma linha "Intervalo" ocupando toda a largura.

Anterior: [Texto, links e imagens](02-texto-links-imagens.md) ·
Próxima: [Formulários](04-formularios.md)
