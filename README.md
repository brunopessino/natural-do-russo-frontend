# Natural do Russo — Frontend

Frontend da aplicação de pedidos da Natural do Russo: a loja online usada pelos clientes e o painel administrativo usado pelo dono da loja.

Os dois são páginas HTML independentes, escritas em HTML, CSS e JavaScript puro (sem framework e sem etapa de build), que consomem a API do backend.

- Loja: https://naturaldorusso.netlify.app
- Painel: https://painel-naturaldorusso.netlify.app
- Backend: [natural-do-russo-backend-public](https://github.com/brunopessino/natural-do-russo-backend-public)

## Estrutura

```text
site/index.html     → loja (landing page, cardápio, carrinho e checkout)
painel/index.html   → painel administrativo
```

Cada página é um único arquivo: o CSS e o JavaScript ficam dentro do próprio HTML.

## Loja (`site/`)

- landing page com seções de diferenciais, como pedir, área de entrega e chamada final;
- menu de navegação no topo, visível também no celular;
- cardápio carregado da API, com filtro por categoria;
- carrinho lateral com ajuste de quantidade;
- checkout em etapas: Dados → Entrega → Pagamento → Pronto;
- frete calculado automaticamente pelo bairro escolhido;
- registro do pedido na API antes do pagamento;
- PIX com QR Code e "copia e cola" gerados no próprio navegador;
- pagamento com cartão pelo Mercado Pago (Checkout Pro), quando habilitado no painel;
- opção de enviar o pedido direto para o WhatsApp da loja;
- tela de confirmação ao final, com o carrinho esvaziado;
- aviso de pagamento aprovado/em análise quando o cliente volta do Mercado Pago.

## Painel (`painel/`)

- login com usuário e senha (token JWT guardado no navegador);
- menu lateral: Dashboard, Pedidos, Produtos, Categorias, Frete e Configurações;
- dashboard com pedidos do dia, faturamento do dia, pedidos aguardando pagamento, em preparo e entregues;
- lista de pedidos com troca de status;
- atualização automática a cada 15 segundos, com som e destaque quando chega pedido novo;
- cadastro e edição de produtos com foto, categoria, estoque e disponibilidade;
- cadastro de categorias e de frete por bairro;
- configurações da loja: nome, logo, WhatsApp, endereço, dados do PIX e ativação do cartão.

## Tecnologias

- HTML5
- CSS3 (variáveis, Grid, Flexbox e media queries)
- JavaScript puro (ES6+)
- Fetch API
- localStorage
- Web Audio API (alerta sonoro de pedido novo)
- Clipboard API
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) via CDN
- Google Fonts (Baloo 2, DM Sans e Space Mono)
- PIX no padrão BR Code (EMV) com CRC16-CCITT
- Netlify (hospedagem)

## PIX

O código PIX é montado no próprio navegador, no padrão BR Code do Banco Central, com o valor exato do pedido e o dígito verificador CRC16. A chave, o nome do recebedor e a cidade vêm das configurações da loja, cadastradas no painel.

## Conexão com o backend

As duas páginas apontam para a API pela constante `API_URL`, perto do início do `<script>`:

```js
const API_URL = "https://natural-do-russo-api.onrender.com";
```

Para usar outro backend, troque esse valor nos dois arquivos.

As chamadas da loja usam `cache: 'no-store'`, para que alterações feitas no painel (como a chave PIX) apareçam na hora em qualquer dispositivo.

## Executar localmente

Não é preciso instalar nada. Abra o arquivo no navegador ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
npx serve site
npx serve painel
```

O backend precisa estar no ar para o cardápio e o painel funcionarem.

## Publicação

A loja e o painel são publicados como dois projetos separados no Netlify. Cada pasta já contém um `index.html`, então basta publicar a pasta (arrastando no Netlify Drop ou conectando este repositório e definindo `site` ou `painel` como diretório de publicação).

## Segurança

Este repositório não contém senhas, tokens ou credenciais. O token do Mercado Pago, o segredo do JWT e os dados do banco ficam somente nas variáveis de ambiente do backend.

O login do painel usa usuário e senha validados pela API; o usuário administrador é criado no backend com `npm run criar-admin`.
