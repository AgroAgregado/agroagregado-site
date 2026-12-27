# AgroAgregado — site estático

Site institucional e blog da AgroAgregado, pronto para publicar de graça no
Cloudflare Pages a partir do GitHub. Sem domínio comprado, sem hospedagem paga
e sem anúncios de terceiros.

- **Página:** `index.html` (página única: Início, Equipe, Serviços, Trabalhos,
  Publicações, Artigos, Agro hoje, Contato)
- **Imagens:** `assets/` (logo, foto do Feliciano no trigo, foto do Paulo no algodão)
- **Painel de edição:** `admin/` (Decap CMS, login com a conta do GitHub)
- **Artigos editáveis:** `content/artigos/` · **Publicações:** `content/publicacoes/`

O painel **Agro hoje** busca os dados no navegador de quem abre a página:
dólar (USD/BRL e USD/Kz, com gráfico de 7/15/30 dias) na AwesomeAPI pública,
clima de Piracicaba, Campinas, Luanda, Huambo e Kuito na Open-Meteo, e
manchetes por RSS. Se alguma fonte falhar, a página mostra aviso e links
diretos — nunca números inventados.

## Publicar (uma única vez)

### 1. Criar o repositório no GitHub

1. Entra em [github.com/new](https://github.com/new) com a conta **AgroAgregado**.
2. Nome do repositório: **`agroagregado-site`** · visibilidade: **Public**
   (público é o que permite o plano gratuito funcionar sem complicações;
   o que fica público é o código e os textos do site, não senhas).
3. **Não** marques "Add a README" — o repositório tem de nascer vazio.
4. Clica em **Create repository**.
5. Na página seguinte, clica em **uploading an existing file** e arrasta
   **todo o conteúdo desta pasta** (index.html, assets, admin, content e este
   README) para a área de upload. Confirma com **Commit changes**.

> Atenção: arrasta o *conteúdo* da pasta, não a pasta inteira — o
> `index.html` tem de ficar na raiz do repositório.

### 2. Ligar ao Cloudflare Pages

1. Entra em [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages**
   → **Create** → separador **Pages** → **Connect to Git**.
2. Autoriza o GitHub e escolhe o repositório **`AgroAgregado/agroagregado-site`**.
3. Nome do projeto: **`agroagregado`** (é isto que define o endereço
   `agroagregado.pages.dev`; se estiver ocupado, usa `agroagregado-consultoria`).
4. Definições de build:
   - **Framework preset:** `None`
   - **Build command:** *(vazio)*
   - **Build output directory:** `/`
5. **Save and Deploy**. Em cerca de um minuto o site fica no ar em
   `https://agroagregado.pages.dev`.

A partir daí, cada alteração guardada no GitHub (incluindo as feitas pelo
painel `/admin`) republica o site automaticamente.

## Login do painel de edição

O painel fica em `https://agroagregado.pages.dev/admin/` e entra-se com a
conta do GitHub. Visitantes não veem botão nenhum e não conseguem alterar
nada — só quem tem acesso de escrita ao repositório edita.

- **Para o Paulo também editar:** no GitHub, repositório → **Settings** →
  **Collaborators** → **Add people** → convidar a conta do Paulo. Ele aceita
  o convite e passa a entrar no `/admin` com o login dele.
- Se o login do Decap falhar com erro de autenticação, é o proxy público de
  login que está indisponível. Nesse caso, as alternativas gratuitas são
  publicar um pequeno Worker de autenticação OAuth na Cloudflare (o
  `decap-proxy` / `sveltia-cms-auth`) e acrescentar `base_url` e
  `auth_endpoint` em `admin/config.yml`. Até lá, dá para editar os ficheiros
  diretamente no GitHub (botão do lápis), que republica igual.

## Editar o conteúdo

- **Artigos e publicações novos:** pelo painel `/admin` (cria ficheiros em
  `content/artigos/` e `content/publicacoes/`). Nota honesta: nesta primeira
  versão estática, os artigos em destaque estão escritos no `index.html`;
  os ficheiros de `content/` são o arquivo editável e a base para ligar a
  listagem automática numa próxima versão. Para um artigo novo aparecer já
  na página, acrescenta um bloco `<details>` na secção Artigos do
  `index.html` (ou pede essa ligação automática).
- **Textos, fotos e serviços:** editar `index.html` e `assets/` no GitHub.
- **Nunca** coloques senhas, chaves ou dados de clientes no repositório.

## Domínio próprio (quando houver orçamento)

Cloudflare Pages → projeto → **Custom domains** → adicionar o domínio
comprado (ex.: `agroagregado.com.br`). Não é preciso reconstruir nada.
