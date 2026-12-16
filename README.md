# Heric da Silva Cruz

Site acadêmico pessoal, construído com HTML, CSS e Jekyll. O GitHub Pages processa as páginas e os dados ao publicar a branch `main`.

## Atualizar informações

Edite [_data/profile.yml](_data/profile.yml) para atualizar nome, contato, localização, formação, áreas de pesquisa, experiência, prêmios, competências ou publicações. As páginas inicial, currículo e publicações são preenchidas a partir desse arquivo.

Este repositório é público e tudo o que estiver nele pode ser publicado. Mantenha no arquivo apenas informações que queira tornar públicas. Não coloque senhas, tokens, documentos privados ou dados pessoais que não queira divulgar.

Para adicionar ou remover um item, copie ou remova o bloco correspondente em `research_areas`, `education`, `experience`, `research`, `activities`, `awards`, `publications`, `skills` ou `languages`. Em cada publicação, `text_url` aponta para o texto completo e `proceedings_url` aponta para os anais. Cada publicação gera também uma entrada no arquivo `publications/refs.bib`.

Os vínculos exibidos na coluna lateral são os itens de `education` e `experience` marcados com `current: true`. Remova essa marcação quando um vínculo terminar ou adicione-a ao vínculo atual.

Os arquivos de layout ficam em `_includes/`; o estilo visual está em `assets/style.css`. Para mudar a paleta de destaque, edite `accent`, `accent_soft` e `accent_highlight` em [_data/theme.yml](_data/theme.yml). Ao criar ou remover páginas públicas, atualize também o `sitemap.xml`. A localização pessoal é mantida em `location`. Os nomes oficiais da universidade e dos eventos acadêmicos preservam o Campus de Quixadá quando necessário.

## Publicar

O GitHub Pages deve publicar a branch `main` a partir da pasta `/ (root)`. Depois de editar os arquivos:

```sh
git add _config.yml _data _includes README.md index.html assets cv publications
git commit -S -m "Update academic personal website"
git push origin main
```

O site fica em `https://hscheric.github.io/`. A publicação pode levar alguns minutos.
