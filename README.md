# Argus · site

Landing page do Argus. Branch separada do código do app (sem histórico em comum com a `main`).

## Idiomas

- **Inglês** (padrão) fica na raiz: `index.html`, `about.html`, `help/`, `blog/`…
- **Português** fica em `pt/`, com os nomes de arquivo em português: `pt/sobre.html`, `pt/ajuda/`, `pt/blog/`…

Cada página aponta para a versão no outro idioma pelo botão EN/PT do menu e pelos
`<link rel="alternate" hreflang>` do `<head>`. Ao criar ou renomear uma página, faça as duas
versões e acerte esses links nos dois lados.

`styles.css`, `script.js` e `assets/` são compartilhados. O `script.js` lê o `lang` do `<html>`
para escolher os textos que ele mesmo escreve na página.
