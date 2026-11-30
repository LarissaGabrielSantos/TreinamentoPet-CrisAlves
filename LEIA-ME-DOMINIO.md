# Domínio próprio: treinamentopetcrisalves.com.br

Endereço oficial do site: **https://www.treinamentopetcrisalves.com.br**
(na Vercel, o endereço sem `www` redireciona para o com `www`; o código usa o com `www` em todos
os lugares para o Google receber um sinal só).

## O que já está no código

- `index.html`:
  - link canônico para o domínio;
  - Open Graph com endereço e imagem completos, para a prévia do link aparecer com foto no WhatsApp,
    no Facebook e no Instagram;
  - dados estruturados (JSON-LD) com `url`, `image` e `logo` do domínio.
- `robots.txt` liberando o site para buscadores e apontando o sitemap.
- `sitemap.xml` com a página principal.

## Passo 1 — Vercel (onde o site está hospedado)

1. Entre em https://vercel.com e abra o projeto **treinamentopet-crisalves**.
2. Vá em **Settings → Domains** e clique em **Add Domain**.
3. Digite `treinamentopetcrisalves.com.br` e confirme.
4. Quando a Vercel sugerir adicionar também o `www.treinamentopetcrisalves.com.br`, aceite a opção
   recomendada. **Configuração atual:** o endereço sem `www` redireciona para o com `www`.
   Se um dia isso for invertido na Vercel, troque também os endereços no `index.html`, no
   `robots.txt` e no `sitemap.xml`.
5. A Vercel vai mostrar os dois domínios com o aviso **Invalid Configuration** e os registros de DNS
   a criar. **Anote exatamente os valores mostrados.** Normalmente são:

   | Tipo | Nome | Valor |
   |---|---|---|
   | A | (vazio / @) | `76.76.21.21` (ou `216.198.79.1`, se a Vercel mostrar esse) |
   | CNAME | www | `cname.vercel-dns.com` (ou um endereço terminado em `vercel-dns-xxx.com`) |

## Passo 2 — Registro.br (onde o domínio foi registrado)

O domínio usa o DNS do próprio Registro.br (`a.auto.dns.br` e `b.auto.dns.br`), então os registros
são criados lá:

1. Entre em https://registro.br com a sua conta e clique em **treinamentopetcrisalves.com.br**.
2. Na área **DNS**, clique em **Editar zona** (ou **Configurar zona DNS**). Se aparecer a opção
   **Modo avançado**, ative-a.
3. Se já existir algum registro **A** sem nome ou **CNAME/A** com nome `www` apontando para outro
   lugar, apague-o.
4. Clique em **Nova entrada** e crie:
   - Tipo **A**, nome **em branco**, dados/IP: o valor de A que a Vercel mostrou.
   - Tipo **CNAME**, nome **www**, dados: o valor de CNAME que a Vercel mostrou.
5. Clique em **Salvar alterações**.

## Passo 3 — Esperar a propagação

- Normalmente leva de alguns minutos a 2 horas; em casos raros, até 24 horas.
- Quando a Vercel mostrar **Valid Configuration** nos dois domínios, ela gera o certificado de
  segurança (o cadeado do `https`) sozinha.
- O endereço antigo `.vercel.app` continua funcionando.

## Aparecer no Google

O `robots.txt` só **libera** o Google para ler o site; ele não faz o site aparecer. Para isso:

1. **Google Search Console** (https://search.google.com/search-console):
   - Adicione a propriedade “Prefixo do URL” com `https://www.treinamentopetcrisalves.com.br/`.
   - Verifique pela opção **Tag HTML**: o código `<meta name="google-site-verification" ...>`
     vai no `<head>` do `index.html`. Também dá para verificar por registro TXT no Registro.br.
   - Em **Sitemaps**, envie `https://www.treinamentopetcrisalves.com.br/sitemap.xml`.
   - Em **Inspeção de URL**, cole o endereço do site e clique em **Solicitar indexação**.
2. **Perfil da Empresa no Google** (https://business.google.com): é o que faz a empresa aparecer no
   Google Maps e nas buscas locais (“adestrador perto de mim”, “creche para cachorro no RJ”). Dá
   para cadastrar como empresa que atende na região, sem mostrar endereço. Coloque o site, o
   WhatsApp, os horários (Creche 08h às 17h; Hotel 24 horas), fotos e peça avaliações aos clientes.
3. **Link do site** na bio do Instagram (@adestramentocris) e no perfil do WhatsApp Business.
4. **Conferir:** depois de alguns dias, pesquise `site:www.treinamentopetcrisalves.com.br` no Google.
