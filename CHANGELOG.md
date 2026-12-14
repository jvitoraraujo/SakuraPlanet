# Changelog

## 1.6.5 — Dezembro de 2026

### Blogger
- **Paginação numerada repetia páginas:** na página inicial, o tema montava os links como `/?updated-max=...`, mas a raiz do blog ignora esse parâmetro e sempre mostra a primeira página. Agora usa `/search?updated-max=...`, como o próprio Blogger faz. Marcadores e busca já usavam o endereço correto.
- A quantidade de posts por página passou a ser detectada sozinha (parâmetro `max-results` da URL ou contagem de posts exibidos), sem precisar coincidir com o valor `perPage` do script. O valor continua como último recurso.
- Gadget espaçador `HTML4` removido de novo do XML (reapareceu no layout salvo do Blogger).

## 1.6.4 — Dezembro de 2026

### Tumblr
- Cadeia de reblogs: quando o Tumblr não informa o nome do autor de um item (`{Username}` vazio), o item mostrava o avatar do próprio blog e nenhum nome. Agora um script completa nome, link e avatar com a conta de origem do post (`data-root` e `data-parent` no `<article>`). Se o avatar não carregar, ele é ocultado em vez de mostrar o do próprio blog.

## 1.6.3 — Dezembro de 2026

### Tumblr
- Avatares de reblog (linha "↻ nome" e cabeçalho de cada item da cadeia) passam a usar o endereço público de avatar do Tumblr (`api.tumblr.com/v2/blog/<nome>.tumblr.com/avatar/24`), indexado pelo nome da conta que foi reblogada. A variável de retrato do tema fica como alternativa se a imagem falhar.

## 1.6.2 — Dezembro de 2026

### Tumblr
- Em posts reblogados, a indicação "↻ nome" agora mostra o avatar da conta de origem (18 px, circular, com borda rosa) antes do nome, ambos com link para o blog.

## 1.6.1 — Dezembro de 2026

### Tumblr
- Removido o widget **Parceiros** da sidebar, com o CSS correspondente.

## 1.6.0 — Dezembro de 2026

### Tumblr (revisão com base na documentação oficial)
- **Menu superior centralizado:** a regra `#menu { margin: .6em 0 0 }` zerava as margens laterais automáticas do contêiner e deixava o menu colado à esquerda em telas largas.
- **Reblogs corretos:** o tema só exibia `{Body}`, o que faz posts reblogados perderem o conteúdo da cadeia. Todos os tipos de post (texto, foto, fotos, link, áudio, vídeo e pergunta) agora usam o padrão oficial `{block:NotReblog}` e `{block:RebloggedFrom}{block:Reblogs}`, com avatar e nome de quem reblogou.
- **Posts de link:** `target="{Target}"` gerava o atributo duplicado `target="target="_blank""`. Agora usa `{Target}` como manda a documentação.
- **Áudio:** `{AudioPlayerBlack}` (descontinuado) trocado por `{AudioEmbed}` e `{AudioPlayer}`.
- **Fotos:** usa `{PhotoURL-1280}` no lugar de `{PhotoURL-HighRes}`, que pode vir vazio quando a foto não tem alta resolução.
- **Paginação numerada nativa** (`{block:JumpPagination}`), sem adivinhar URLs; o JavaScript só acrescenta os atalhos "1 …" e "… N".
- **Navegação entre posts** (`{block:PermalinkPagination}`) nas páginas de post.
- **Títulos:** os posts usam `<h2>`; a página tem um único `<h1>`.
- **Seguindo:** o código segue a documentação. O widget só aparece quando o Tumblr informa blogs seguidos.
- `og:image` na página inicial, `prefers-reduced-motion` e miniaturas com tamanho definido.

## 1.5.0 — Dezembro de 2026

### Tumblr
- **"Bem-vindos" acima de "Busca"** na sidebar.
- **Conteúdo do "Bem-vindos" centralizado:** texto, imagens, ícones e listas de links colados na descrição ficam centralizados. Listas viram uma linha de links que quebra para a seguinte, e itens com a classe `menuattitude` aparecem como pílulas.
- **Visual mais Tumblr:** cabeçalho em cada post com avatar do blog e nome, indicação de reblog ("↻ nome"), botões nativos de reblog e curtir (`{ReblogButton}` e `{LikeButton}`), tags como etiquetas arredondadas, aspas decorativas nas citações, zoom suave nas fotos e sombra ao passar o mouse sobre o post.

## 1.4.2 — Dezembro de 2026

### Tumblr
- **Cabeçalho nítido:** o tema esticava a imagem até 1020 px, o que borrava as variações menores (como o cabeçalho compacto, de 839 px). Agora a imagem é exibida no tamanho natural, centralizada, e só encolhe em telas menores. As dimensões fixas 1024×417 do HTML foram removidas.
- **Blocos do Tumblr equilibrados:** ao remover o widget de redes sociais da sidebar, os blocos `{block:IndexPage}`, `{block:IfDisplayFollowing}` e `{block:Following}` ficaram sem abertura, deixando seus fechamentos soltos. Os blocos foram restaurados.
- Removidos o CSS e as opções (`Facebook URL`, `X URL`, `Instagram URL`) do widget social que deixou de existir no tema.

## 1.4.1 — Dezembro de 2026

### Tumblr
- Duas variações de cabeçalho em `assets/header-tumblr/`: `header-tumblr-compacto.png` (logo + ilustração em 839×244 px, cerca de 43% mais baixa que o banner original) e `header-tumblr-so-logo.png` (só o brasão e o título, 613×244 px).
- O cabeçalho do tema Tumblr agora usa o tamanho natural da imagem (sem esticar) e centraliza, e aceita qualquer uma das variações.
- Removidas manchas de pixels quase invisíveis que existiam no arquivo original da logo.

## 1.4.0 — Dezembro de 2026

### Novo
- **Tema para Tumblr** (`tumblr/sakura-planet-tumblr.html`), baseado no Fluid, da Pixel Union, e reescrito na identidade do Sakura Planet: mesmos tokens de cor, fontes, menu em pílulas com versão suspensa no celular, paginação numerada, cartões e sidebar alinhados e ícones sociais.
- Layout responsivo (o original usava `viewport` fixo de 1000 px).

### Removido do tema original
- jQuery 1.7.1 em `http://`, Modernizr, CSS e JS hospedados em `static.tumblr.com`, widgets de Twitter, Flickr e Instagram, botão de compartilhar do Google+, código de conversão do Google Ads da Pixel Union e o script de personalização da Pixel Union.
- Google Analytics antigo (`ga.js`), substituído por GA4 opcional.

### Corrigido
- Compartilhamento: Twitter passou a X (`x.com/intent/post`) e o Facebook usa o endereço atual de compartilhamento.
- Atributo `title` do link de arquivo, que estava sem `=` no original.
- Todos os recursos externos em `https`.

## 1.3.0 — Dezembro de 2026

### Base
- Atualização feita a partir do XML exportado do Blogger com as suas alterações: novo link do designer no rodapé, novos links das redes sociais e ícones sociais em imagem.

### Correções
- Ícones sociais: removidos os eventos `onmouseover` e `onmouseout` antigos (usavam `filters.alpha`, que gera erro de JavaScript nos navegadores atuais). O efeito agora é CSS (`.sp-social-icons`).
- Gadget espaçador `HTML4` reapareceu no layout salvo do Blogger e foi removido de novo. O espaço continua feito por CSS.
- O link do designer no rodapé ganhou `rel="noopener"`.
- Imagens sem `alt` nos comentários, na barrinha dos posts e nos parceiros.
- A regra `.borderimage`, usada nas imagens de parceiros, não existia mais; foi recriada na paleta.
- Revertida a alteração da versão 1.2.2 na origem da barra de navegação: o valor `http://localhost:80` é o formato padrão de todo export do Blogger e não é um erro do tema.

### Desempenho
- Imagens de parceiros, ícones sociais e "Leia mais" com `loading="lazy"`.
- Ícones sociais servidos em 70 px e exibidos em 35 px (nítidos em telas de alta densidade).
- Paginação numerada guarda o total de postagens por 10 minutos (`sessionStorage`), evitando uma requisição ao feed em cada página.
- Transições dos parceiros limitadas a `opacity` (antes `all`).
- No celular, imagens de posts antigos com altura fixa em linha passam a manter a proporção.

## 1.3.0 — Novembro de 2026

### Ícones sociais
- Ícones refeitos em CSS/SVG (sem imagens externas), no mesmo estilo circular: círculo Rosa 600, símbolo branco e hover Azul 700.
- O pássaro do Twitter foi trocado pelo **X**, e o link passou a ser `x.com/SccPlanet`.
- Removido o ícone do Google+, que não existe mais, e incluído o Instagram.
- Os ícones usam as variáveis da paleta (`--sp-rosa-600`, `--sp-azul-700`) e têm `aria-label`.
- **Conferir:** o link do Instagram (`instagram.com/sccplanet`) foi presumido a partir do padrão dos outros perfis.

## 1.2.4 — Novembro de 2026

### Correções
- Cartão em branco na sidebar do celular: vinha dos gadgets de anúncio (`AdSense1` e `HTML9 – Publicidade`), que ficavam como cartão vazio quando o anúncio não carregava. Agora eles só aparecem como cartão quando há anúncio; sem anúncio ficam recolhidos.
- O recolhimento usa altura zero, e não `display:none`, para que o AdSense continue conseguindo preencher o espaço.

## 1.2.3 — Novembro de 2026

### Correções
- Removido o gadget HTML4, um gadget vazio com `<br />` usado só como espaçador abaixo do menu. No celular ele aparecia como um cartão em branco junto aos gadgets da sidebar.
- O espaço entre o menu e o corpo do blog agora é feito por CSS (`.main-inner`), igual no computador e no celular.
- Os gadgets técnicos sem conteúdo visível (botão de voltar ao topo e script do AddToAny) não geram mais cartões vazios na sidebar. O botão continua funcionando.

## 1.2.2 — Novembro de 2026

### Revisão do arquivo exportado do Blogger
- Incorporadas as alterações feitas no Blogger: nova imagem do cabeçalho (1024×417, `logo-sakura-planet-2026.png`) e cores dos links do gadget alinhadas à paleta (`#1175a4`).
- Corrigida a origem da barra de navegação, que o export deixou como `localhost` em vez de `https://www.blogger.com`.
- A logo do cabeçalho passou a usar as dimensões reais da imagem configurada (`data:width` e `data:height`), e não mais 1100×430 fixos.
- Adicionado `rel="noopener"` ao link de feed.
- Mantidas as normalizações feitas pelo Blogger (`version='1'`, estilos `shrinkToFit`, tags autofechadas).

## 1.2.1 — Novembro de 2026

### Celular
- **Logo realmente responsiva.** O banner era um `background-image` com altura mínima fixa de 430 px e largura de 1100 px, por isso não encolhia. O cabeçalho agora usa uma `<img>` real, que escala com a tela (até 340 px de largura em telas de até 480 px).
- O título e a descrição do blog continuam no HTML, ocultos visualmente (acessibilidade e SEO).
- Removidos os limites de altura da versão 1.2.0, que não surtiam efeito.

## 1.2.0 — Novembro de 2026

### Celular
- Margens negativas do cabeçalho removidas no celular.
- Menu de pílulas substituído por um **menu suspenso** (botão "☰ Menu") em telas de até 860 px. Fecha ao tocar num item, fora do menu ou com Esc.
- Sem JavaScript, o menu continua em pílulas.

## 1.1.0 — Novembro de 2026

### Layout
- Sidebar alinhada à área de posts: mesmo topo, mesmo espaçamento (`--sp-gap`) e mesmo raio e sombra de cartão.
- A data do post deixou de flutuar sobre o cartão e não desloca mais o primeiro post.
- Colunas reescritas com flexbox: posts flexíveis e sidebar de 300 px; abaixo de 860 px, a sidebar vai para baixo dos posts.

### Celular
- O celular passou a usar o mesmo layout do site, no lugar do modelo simplificado do Blogger.
- Viewport único (`width=device-width`) e script de reserva que troca `?m=1` por `?m=0`.
- Menu em duas colunas, paginação compacta, comentários e rodapé empilhados.
- Imagens, iframes e tabelas dentro de posts e widgets limitados à largura da tela.
- Cabeçalho (logo) sem a versão de texto simplificada.

## 1.0.0 — Novembro de 2026

### Identidade visual
- Paleta rosa, azul e branco centralizada em variáveis CSS (`--sp-*`).
- Removidas as cores fora da identidade: verde, amarelo, roxo, magenta, bege e vermelho escuro.
- Menu em pílulas rosa sólidas, com hover azul.
- Títulos da sidebar em rosa sólido, sem a imagem do Imgur.
- Posts, citações, comentários, rodapé e botão de voltar ao topo recoloridos.
- Tipografia unificada: Trebuchet no texto e Sofia, Playball e Cookie nos títulos.
- Logo recolorida para a paleta, com a ilustração intacta.

### Novo
- Paginação numerada própria, com alternativa nativa do Blogger.
- Botão de voltar ao topo em JavaScript puro.

### Correções
- CSS inválido: regra quebrada em `.content-inner`, chave solta, comentários `//`, `font-style: bold` e `font: century gothic`.
- Condicional de navegação com dois `<b:else/>` seguidos.
- Link "Leia mais" com `<a>` aninhado.
- Atributo `async` sem valor no `<script>`, que quebrava a leitura do XML.

### Desempenho e segurança
- Removido jQuery 1.3.2 em `http://`.
- Script do AdSense carregado uma vez, com o parâmetro `client`.
- Três chamadas de fontes unidas numa só.
- Links e imagens migrados para `https` e para `sakuraplanetscc.blogspot.com`.
- Removidos o botão do Google+, o bloqueio do botão direito do mouse e o CSS morto (qTip, Photobucket).
- `rel="noopener"` em links externos com `target="_blank"`.

### Conteúdo
- Rodapé com ano automático.
- Texto da sidebar atualizado para "há mais de 15 anos".
