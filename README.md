# WhatsApp oficial sem tropeço · página de vendas

Site estático (HTML, CSS e JS puros, sem build). Pronto para a Vercel.

## Antes de subir

1. **Link do checkout**: `CHECKOUT_URL` no fim do `index.html` (já preenchido com a oferta da Hotmart).
   Parâmetros `utm_*`, `src` e `sck` da URL da página são repassados para o checkout.
   Ele vai para o botão do card de preço e para a barra fixa do celular.
   Os outros botões rolam até a oferta.
2. **Tempo de acesso**: 1 ano (já preenchido no FAQ).
3. **Fontes**: `assets/fonts` tem Safiro e Regola Pro. Confira se a sua licença cobre uso na web (webfont).
   Se não cobrir, apague os arquivos e as linhas `@font-face`: a página cai para fontes do sistema.

## Pixel da Meta

- ID configurado em `META_PIXEL_ID` (fim do `index.html`): `1678128283785443`.
- O pixel só carrega depois que a pessoa clica em **Aceitar** no aviso de cookies (LGPD). A escolha fica salva no navegador.
- Eventos: `PageView` (ao aceitar), `ViewContent` (quando a oferta aparece na tela) e `InitiateCheckout` (clique nos botões de compra), com valor de R$ 48,50 em BRL.
- A **compra** (`Purchase`) é registrada pela Hotmart: configure o mesmo ID nas configurações de pixel do produto na Hotmart.
- Para testar: Gerenciador de Eventos → Testar eventos → abra o site, aceite os cookies e clique em "Quero o curso".

## Contagem anônima de visitas (Vercel Web Analytics)

O pixel depende do aceite, então a maioria das visitas não aparece na Meta. Para ter o número real, a página
também usa o Vercel Web Analytics, que **não usa cookies nem guarda dados pessoais** (contagem agregada),
por isso roda para todos, sem depender do aviso.

- **Ativar uma vez**: Vercel → projeto → **Analytics** → **Enable**. Depois, faça um novo deploy (o merge já faz).
- O funil aparece no painel **Pages** como páginas:
  - `/` → visitas na página
  - `/funil/viu-oferta-topo` → viu o bloco curto de preço logo depois do topo
  - `/funil/viu-oferta` → chegou até o card de preço (fim da página)
  - `/funil/clicou-comprar` → clicou para ir ao checkout
  Cada etapa conta no máximo uma vez por visita.
- No plano Hobby (grátis): 50 mil eventos/mês e histórico de 1 mês. Eventos personalizados são só do Pro,
  por isso o funil usa essas "páginas virtuais".
- Bloqueadores de anúncio podem esconder uma parte pequena das visitas.
- Vendas: confira na Hotmart.

## Subir na Vercel

**Pelo site (sem terminal)**
1. Crie um repositório no GitHub e envie esta pasta (com `index.html` na raiz).
2. Na Vercel: Add New → Project → importe o repositório.
3. Framework Preset: **Other**. Build Command e Output Directory: deixe vazio.
4. Deploy.

**Pela CLI**
```bash
npm i -g vercel
cd pagina-vendas-waba
vercel          # primeira vez: cria o projeto (preview)
vercel --prod   # publica em produção
```

Domínio próprio: Project → Settings → Domains.

## Estrutura

```
index.html          página completa (estilos e scripts embutidos)
vercel.json         cache longo para /assets e cabeçalhos de segurança
assets/img/         prints usados na seção "Na prática"
assets/fonts/       Safiro e Regola Pro em woff2
assets/favicon.svg
```

## O que a página faz

- Responsiva (desktop, tablet e celular), com barra fixa de compra no celular depois do topo.
- Animações de entrada ao rolar e balões do topo aparecendo um a um. Tudo desliga com "reduzir movimento" do sistema.
- FAQ em accordion animado, um item aberto por vez, acessível por teclado.
- Prints ampliam ao clicar (lightbox).
