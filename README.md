# Fort Alimentos

Catálogo online da Fort Alimentos, distribuidora de frios, laticínios, bebidas, congelados e condimentos. Os clientes são empresas: elas se cadastram pelo CNPJ, montam o pedido no carrinho e enviam pelo WhatsApp da loja. No ar em [fort-alimentos-local-att.vercel.app](https://fort-alimentos-local-att.vercel.app).

Projeto feito pela PachBann para um cliente.

## Funcionalidades

Loja:

- Catálogo por categorias, com busca e filtros de promoção, lançamento e disponibilidade
- Página própria para cada produto
- Cadastro de empresa com validação de CNPJ e login da área do cliente
- Carrinho salvo no navegador
- Fechamento do pedido pelo WhatsApp, com itens, quantidades e forma de pagamento já escritos na mensagem

Painel em `/admin`:

- Cadastro, edição e remoção de produtos, com upload de imagens
- Gestão das empresas clientes e dos vendedores responsáveis por cada uma
- Relatório de visitas, buscas e cliques, com exportação para Excel

O site não processa pagamento. A venda é fechada pelo WhatsApp.

## Stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Query, Supabase (Postgres, Auth e Storage), Recharts e ExcelJS. Testes com Vitest.

## Rodando localmente

```bash
npm install
cp .env.example .env
npm run dev
```

| Variável | Valor |
| --- | --- |
| `VITE_SUPABASE_URL` | URL do projeto no Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | chave pública (anon) |
| `VITE_SUPABASE_PROJECT_ID` | id do projeto |
| `VITE_FORT_WHATSAPP` | número que recebe os pedidos, só dígitos com DDI |

As migrations do banco estão em `supabase/migrations`.

## Testes

```bash
npm test
```

Cobrem a validação de CNPJ, a montagem da mensagem do pedido e as regras de upload de imagem.

## Deploy

Na Vercel. O `vercel.json` mantém funcionando as rotas internas do React, como `/admin` e `/produto/:id`, quando acessadas direto.
