# Tudo Vira Ponto

App que transforma uma imagem em modelo de ponto cruz: recorta a figura, reduz para até 20 cores de linha DMC e gera gráfico, lista de linhas e guia para iniciantes. Tudo roda no navegador; a imagem não é enviada a nenhum servidor. Na opção "Criar com IA", só o texto do pedido é enviado.

## Arquivos

- `index.html`: o app inteiro.
- `recorte.json`: modelo que recorta a figura do fundo. Precisa ficar na mesma pasta do `index.html`.
- `manifest.json` e `icones/`: nome e ícone usados quando a pessoa salva o app na tela inicial.
- `capa.jpg`: imagem que aparece quando alguém compartilha o link. Se o endereço do site mudar, troque também as linhas `og:url` e `og:image` no `index.html`.
- `functions/api/criar.js`: cria imagens com IA (Cloudflare Workers AI). O limite por pessoa fica em `POR_PESSOA`, no começo do arquivo.
- `wrangler.toml`: configuração do Cloudflare, que liga a IA. O `name` precisa ser igual ao nome do projeto no Pages.

## Idiomas

Português quando o navegador está em português; inglês nos demais. A pessoa pode trocar no topo da página. As traduções ficam em `const EN`, no `index.html`. Para forçar um idioma no link: `?lang=en` ou `?lang=pt`.

## Publicar no Cloudflare Pages

1. Conecte este repositório no Cloudflare Pages.
2. Deixe o comando de build vazio.
3. Use `/` como pasta de saída.

Para testar no computador, rode `python3 -m http.server` nesta pasta e abra `http://localhost:8000`. Abrir o `index.html` com dois cliques não carrega o recorte automático.

## Apoio

No `index.html`, procure `const CAFE=` para trocar o link do Buy Me a Coffee e a chave Pix.

## Créditos

- Cores das linhas: [craft-color-codes, por MakeBead](https://makebead.com/), CC BY 4.0.
- Recorte: [U²-Net](https://github.com/xuebinqin/U-2-Net) (u2netp), Apache 2.0, convertido para 16 bits.
- [TensorFlow.js](https://www.tensorflow.org/js), Apache 2.0, carregado do jsDelivr.

DMC é marca de seu respectivo dono. Este projeto não tem ligação com a DMC.
