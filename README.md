# Heric da Silva Cruz — página acadêmica

Site pessoal estático, feito em HTML e CSS e publicado pelo GitHub Pages.

## Estrutura

- `index.html`: apresentação e áreas de atuação.
- `publications/`: produção bibliográfica, prêmios e referências BibTeX.
- `cv/`: formação, experiência profissional, pesquisa, docência e competências.
- `assets/style.css`: identidade visual e estilos responsivos.

As áreas de disciplinas e materiais estão fora da navegação por enquanto. Podem ser adicionadas quando houver conteúdo do mestrado para publicar.

## Publicação

No GitHub, configure **Settings → Pages** para publicar a branch `main` a partir da pasta `/ (root)`. Depois, no diretório do repositório:

```sh
git add index.html assets publications cv README.md
git commit -m "Update academic personal website"
git push origin main
```

O endereço será `https://hscheric.github.io/` e o Pages pode levar alguns minutos para publicar as alterações.
