HTML 4 — Formulários
====================

Formulários coletam dados do usuário.

```html
<form action="#" method="post">
  <label for="nome">Nome:</label>
  <input type="text" id="nome" name="nome" required>

  <button type="submit">Enviar</button>
</form>
```

Elementos principais
--------------------

- `<input type="...">`: `text`, `email`, `password`, `number`, `date`,
  `checkbox`, `radio`, `range`.
- `<textarea>`: texto longo.
- `<select>` + `<option>`: lista de opções.
- `<button>`: botão (`type="submit"` envia).
- `<label for="id">`: associa o rótulo ao campo (clicar no texto foca o campo).
- Atributos úteis: `placeholder`, `required`, `min`, `max`, `name`.

> Neste curso o formulário não envia dados a lugar nenhum (`action="#"`);
> isso exige um servidor, assunto para outro momento.

Veja: [04-formularios.html](04-formularios.html)

Exercícios
----------

1. Crie um formulário de cadastro: nome, e-mail, senha e data de nascimento.
2. Adicione um grupo de `radio` (mesmo `name`) e vários `checkbox`.
3. Adicione um `<select>` com estados e um `<textarea>` de mensagem.
4. Teste o `required`: envie o formulário vazio e veja a validação do navegador.

Anterior: [Listas e tabelas](03-listas-e-tabelas.md) ·
Próxima: [Tags semânticas](05-semantica.md)
