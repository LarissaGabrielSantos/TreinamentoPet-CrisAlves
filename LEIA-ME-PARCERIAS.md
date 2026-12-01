# Página Parcerias

Endereço: **https://www.treinamentopetcrisalves.com.br/parcerias/**

## O que foi criado

- `parcerias/index.html`: página nova. Ela fica numa pasta própria para o endereço ficar limpo
  (`/parcerias/`) e funcionar na Vercel sem configuração extra.
- `assets/parcerias/`: arquivos enviados pela cliente, copiados **sem recompressão nem cortes**:
  - `marques-familia-logo.jpg`: logo da Arte Marques & Família (exibido em círculo; os cantos do
    arquivo são brancos, então nada do desenho é cortado);
  - `marques-casinha-gatos-instalada.jpg`: casinha para gatos instalada na parede;
  - `marques-casinha-gatos-detalhe.jpg`: a casinha vista de frente.
- Item **Parcerias** no menu e no rodapé das duas páginas.
- `sitemap.xml` com o novo endereço.

## Conteúdo da página

- Apresentação: “A Marques é família e parceira do Adestramento Cris! ❤️”, com a informação de
  que a Marques trabalha com artesanato em madeira.
- Destaque do benefício:
  - 10% de desconto em todos os produtos da Marques durante todo o mês de dezembro;
  - exclusivo para clientes do Adestramento Cris;
  - para aproveitar, basta avisar à Marques que é cliente do Adestramento Cris.
- Fotos com legenda e ampliação ao clicar.
- Sem botão de contato da Marques (decisão da cliente).

## Como a página reaproveita o site

- O cabeçalho, o menu, o rodapé, os botões, as cores e as fontes foram copiados do `index.html`.
  O bloco “Base compartilhada” no `<style>` da página nova é idêntico ao da página inicial.
- **Se mudar o visual, o menu ou o rodapé da página inicial, replique a mudança aqui.**
- Na página nova, os links do menu apontam para as seções da página inicial (`/#servicos`,
  `/#creche` etc.).
- A tela de carregamento com as patinhas fica só na página inicial, para não aparecer de novo a
  cada troca de página.

## Depois de dezembro

A promoção vale só em dezembro. Em janeiro, atualize ou remova o bloco do desconto em
`parcerias/index.html` (a `<div class="offer">`), além da descrição e das tags `og:` no `<head>`.

## Nova parceria

Para incluir outro parceiro, copie a `<section class="section partner">` inteira, troque o `id`,
os textos e as imagens (salvas em `assets/parcerias/`), e alterne a cor de fundo se quiser
diferenciar as seções.
