HTML 5 — Tags semânticas
========================

Tags semânticas dizem **o que** cada pedaço da página é, não só como aparece.
Ajudam leitores de tela, buscadores e a organização do seu código.

| Tag | Uso |
|-----|-----|
| `<header>` | Cabeçalho da página ou de uma seção |
| `<nav>` | Menu de navegação |
| `<main>` | Conteúdo principal (um por página) |
| `<section>` | Seção temática, normalmente com título |
| `<article>` | Conteúdo independente (post, notícia) |
| `<aside>` | Conteúdo lateral/complementar |
| `<footer>` | Rodapé |
| `<div>` / `<span>` | Contêineres sem significado (bloco / linha) |

Prefira a tag semântica; use `<div>` apenas quando nenhuma se encaixar.

Veja: [05-semantica.html](05-semantica.html)

Exercícios
----------

1. Reescreva a página pessoal da lição 2 usando `header`, `nav`, `main` e `footer`.
2. Crie um `nav` com links âncora para seções: `<a href="#sobre">` + `<section id="sobre">`.
3. Valide seu HTML em <https://validator.w3.org/>.

Fim do HTML! Siga para o CSS: [Primeiros estilos](../css/01-primeiros-estilos.md)
