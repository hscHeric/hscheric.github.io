# [Seu nome] — página pessoal

Site estático em HTML e CSS, publicado pelo GitHub Pages no repositório `hscheric.github.io`.

## Personalizar

1. Procure por `[Seu nome]`, `[Universidade]` e textos entre colchetes e troque pelos seus dados.
2. Atualize as seções de `index.html`.
3. Inclua publicações em `publications/index.html` e referências em `publications/refs.bib`.
4. Coloque PDFs públicos nas pastas correspondentes (por exemplo, `cv/curriculo.pdf`).
5. Use apenas materiais que você tem autorização para compartilhar.

## Publicar

Depois de configurar o repositório no GitHub Pages para publicar a partir da branch `main` e da pasta `/ (root)`, faça:

```sh
git add index.html assets publications courses materials cv README.md
git commit -m "Create personal academic website"
git push origin main
```

O Pages publica as alterações após alguns minutos em `https://SEU_USUARIO.github.io/`.
