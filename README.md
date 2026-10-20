# Páginas públicas do Hora Boa (ADR-053)

Fonte do site estático publicado no GitHub Pages (repositório público `FabioRenno/hora-boa-site`, só com estes arquivos). Esta pasta é a fonte única; o repositório público é uma cópia para publicação.

- `index.html`, `privacidade/`, `termos/`, `excluir-conta/` e `style.css`: sem JavaScript, sem cookies e sem recursos externos.
- O e-mail de suporte (`horaboaapp@gmail.com`) aparece em todas as páginas; para trocá-lo, procurar o endereço atual em todos os arquivos.
- Publicar: copiar os arquivos desta pasta para um clone de `hora-boa-site`, conferir que não há nada além deles e fazer `git push` na `main`.
- Os textos (política e exclusão 1.2; termos 1.1) passaram por uma revisão técnica interna (`docs/revisao-juridica-adr053.md`). A revisão de um advogado é obrigatória antes de abrir o app ao público.
