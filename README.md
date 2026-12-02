# BeatEmAll Wiki

Sitio de la wiki de BeatEmAll, publicado con GitHub Pages (Jekyll, tema `minima`).

## Cómo actualizar

1. Edita la página correspondiente (`personajes.md`, `enemigos.md`). Las imágenes van en `assets/img/`.
2. Conserva en el front matter `title`, `description` e `image`.
3. Haz `git add`, `git commit` y `git push`. Pages reconstruye en un minuto.

## Vista previa local (opcional)

Requiere Ruby moderno (3.x). Con Ruby 2.6 no funciona la gema `github-pages`.

```
bundle install
bundle exec jekyll serve
```

## Compartir en X

`jekyll-seo-tag` emite `og:title`, `og:description`, `og:image` y `twitter:card` (summary_large_image). La imagen compartida está en `assets/og/home.png` (1200x630).
