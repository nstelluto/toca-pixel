# Toca Pixel

Vitrine online da Toca Pixel: artesanato em hama beads feito à mão (totens, quadros, chaveiros e ímãs).

Site estático (HTML, CSS e JS num só `index.html`, imagens em `img/`). Publicado no GitHub Pages pelo workflow `.github/workflows/deploy.yml` a cada push na `main`.

## Editar as peças

As peças ficam na lista `cats` dentro do `<script>` no fim do `index.html`. Para adicionar uma peça, coloque a foto em `img/` e acrescente uma linha como:

```js
{n:'Nome da peça',p:30,w:10,h:12,img:['nome-da-foto']},
```

`p` é o preço em reais (deixe sem `p` e use `ex:1` para peça sob encomenda), `w` e `h` são largura e altura em cm.
