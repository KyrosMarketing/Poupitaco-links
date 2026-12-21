# Poupitaco — Links oficiais

Página estática para a bio: https://links.poupitaco.com.br/

## Publicar no Cloudflare Workers

1. Acesse **Workers & Pages → Create application → From Git repository → Connect GitHub**.
2. Selecione o repositório `KyrosMarketing/Poupitaco-links`.
3. Nome do projeto: `poupitaco-links`; comando de build: vazio; comando de deploy: `npx wrangler deploy`.
4. A configuração `wrangler.jsonc` serve os arquivos estáticos de `public/` diretamente, sem código de servidor.
5. Confira o endereço `*.workers.dev` após a publicação.
6. Em **Settings → Domains & Routes → Add → Custom Domain**, informe `links.poupitaco.com.br` e confirme quando o domínio estiver ativo.

Documentação: https://developers.cloudflare.com/workers/static-assets/get-started/ e https://developers.cloudflare.com/workers/configuration/routing/custom-domains/

## Alternativa: Cloudflare Pages

1. Acesse **Workers & Pages** no Cloudflare e crie um novo projeto **Pages** conectado ao GitHub.
2. Escolha este repositório e autorize o acesso apenas a ele.
3. Configure:
   - Nome do projeto: `poupitaco-links`
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: deixe em branco
   - Build output directory: `public`
   - Root directory: deixe em branco (raiz do repositório)
4. Publique e confira o endereço `*.pages.dev` atribuído pelo Cloudflare.
5. No projeto, abra **Custom domains → Set up a custom domain**, informe `links.poupitaco.com.br` e confirme o registro DNS sugerido.
6. Aguarde a ativação do domínio e do HTTPS.

Documentação oficial: https://developers.cloudflare.com/pages/get-started/git-integration/ e https://developers.cloudflare.com/pages/configuration/custom-domains/

## Editar

- Os botões ficam em `public/index.html`. Duplique um bloco `link-card` e altere os textos, o URL e o ícone. Não exiba canais que ainda não estão ativos.
- A identidade visual fica em `public/assets/style-v2.css`.
- As imagens oficiais estão em `public/assets/`, em WebP com resolução responsiva. O logotipo marfim é a variante oficial da marca; o mascote permanece o mesmo.
- Fontes locais Nunito e DM Sans (SIL OFL), incluindo as licenças em `public/assets/fonts/`. Nenhum serviço de fontes externo.
- Cada commit na branch de produção dispara uma publicação pelo Cloudflare, desde que a integração Git esteja ativa.
- A página não usa bibliotecas externas, cookies, formulários ou rastreamento.

O repositório e a página publicada são públicos. Não inclua senhas, tokens ou outras credenciais no código. O convite do WhatsApp pode ser atualizado no HTML se for revogado ou substituído.

## Pré-visualização local

Na raiz do projeto, execute `python3 -m http.server 8000 --directory public` e acesse http://localhost:8000/.
