# Domínio próprio: treinamentopetcrisalves.com.br

Endereço oficial do site: **https://treinamentopetcrisalves.com.br**
(o endereço com `www` redireciona para ele).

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
   **recomendada**, que redireciona o `www` para o endereço sem `www`.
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

## Depois de no ar (opcional)

Cadastrar o site no Google Search Console (https://search.google.com/search-console) e enviar
`https://treinamentopetcrisalves.com.br/sitemap.xml` ajuda o Google a encontrar o site mais rápido.
