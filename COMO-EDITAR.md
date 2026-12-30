# Manual do site e da organização HymenopteraLab-MZUSP

Este manual reúne tudo o que foi montado no GitHub do laboratório e explica, passo a passo, como editar cada parte do site. Ele fica no próprio repositório do site (`COMO-EDITAR.md`) e não aparece no site publicado.

- **Site:** https://hymenopteralab-mzusp.github.io
- **Repositório do site:** https://github.com/HymenopteraLab-MZUSP/hymenopteralab-mzusp.github.io
- **Organização:** https://github.com/HymenopteraLab-MZUSP

## Sumário

1. [O que existe hoje](#1-o-que-existe-hoje)
2. [Como editar no GitHub (o básico)](#2-como-editar-no-github-o-básico)
3. [O cabeçalho dos arquivos (front matter) e os erros mais comuns](#3-o-cabeçalho-dos-arquivos-front-matter-e-os-erros-mais-comuns)
4. [Mapa do site: qual arquivo edita cada seção](#4-mapa-do-site-qual-arquivo-edita-cada-seção)
5. [Identidade visual: título, logo, ícone, imagem do topo, cores, fontes, menu, rodapé](#5-identidade-visual)
6. [Apresentação](#6-apresentação)
7. [Pesquisa (linhas de pesquisa)](#7-pesquisa)
8. [Expedições de campo](#8-expedições-de-campo)
9. [Coleção (destaques, gráficos e dados)](#9-coleção)
10. [Produtos: publicações e repositórios](#10-produtos-publicações-e-repositórios)
11. [Equipe](#11-equipe)
12. [Financiamento](#12-financiamento)
13. [Notícias, "Na mídia" e Instagram](#13-notícias-na-mídia-e-instagram)
14. [Contato](#14-contato)
15. [Versão em inglês](#15-versão-em-inglês)
16. [O que se atualiza sozinho](#16-o-que-se-atualiza-sozinho)
17. [A organização no GitHub: repositórios do laboratório](#17-a-organização-no-github)
18. [Problemas comuns e soluções](#18-problemas-comuns-e-soluções)
19. [Histórico do que foi feito](#19-histórico-do-que-foi-feito)
20. [Pendências conhecidas](#20-pendências-conhecidas)

---

## 1. O que existe hoje

| Item | Onde | Para quê |
| --- | --- | --- |
| Organização `HymenopteraLab-MZUSP` | github.com/HymenopteraLab-MZUSP | Reúne protocolos, scripts, pipelines, dados e o site do laboratório |
| Perfil da organização | repositório `.github`, arquivo `profile/README.md` | Texto que aparece na página inicial da organização |
| Regras de uso | repositório `.github`, arquivo `CONTRIBUTING.md` | Como criar repositórios, topics obrigatórios, financiamento, dados, DOI |
| Modelo de repositório | `template-hymenopteralab` | Ponto de partida de todo repositório novo (README, licenças, CITATION.cff, pastas) |
| POPs da coleção | `pops-hymenoptera-mzusp` | Os 20 procedimentos operacionais padrão da Coleção de Hymenoptera |
| Site | `hymenopteralab-mzusp.github.io` | O site bilíngue (português e inglês) do laboratório |

O site foi feito com o modelo [Lab Website Template](https://github.com/greenelab/lab-website-template) (Greene Lab), adaptado para o laboratório: textos em português e inglês, equipe por categorias, coleção, expedições, publicações automáticas pelo ORCID, cores e logo do laboratório.

**Cada item do menu tem a sua própria página**, em português e em inglês, e essas páginas não abrem outras: pessoas, notícias e expedições aparecem inteiras na página do seu tópico. A página inicial traz a apresentação do laboratório, os números e destaques da coleção e as notícias mais recentes. Os endereços antigos das expedições redirecionam para a página Expedições.

---

## 2. Como editar no GitHub (o básico)

Tudo se faz pelo navegador, no repositório do site.

### Editar um arquivo existente

1. Abra o arquivo (por exemplo, `funding/index.md`).
2. Clique no lápis (**Edit this file**), no canto superior direito do conteúdo.
3. Faça a alteração.
4. Clique em **Commit changes…** e depois em **Commit changes** de novo.

### Enviar arquivos (fotos, pacotes de atualização)

1. Entre na pasta de destino (por exemplo, `images/equipe/`).
2. Clique em **Add file → Upload files**.
3. Arraste os arquivos. **Também dá para arrastar pastas inteiras**: o GitHub mantém a estrutura, cria as pastas que não existem e substitui os arquivos com o mesmo nome.
4. Clique em **Commit changes**.

### Criar um arquivo novo (ou uma pasta nova)

1. Clique em **Add file → Create new file**.
2. No nome, digite o caminho completo. A barra `/` cria a pasta: `expedicoes/nova-expedicao/index.md`.
3. Cole o conteúdo e clique em **Commit changes**.

O GitHub não guarda pastas vazias: uma pasta só passa a existir quando há um arquivo dentro dela.

### Apagar um arquivo

Abra o arquivo, clique nos três pontos (**…**) no canto superior direito e escolha **Delete file**. Depois, **Commit changes**.

### Quanto tempo demora

Depois de cada alteração, o site é reconstruído sozinho em **2 a 5 minutos**. Acompanhe na aba **Actions** do repositório:

- círculo amarelo: em andamento;
- ✓ verde: publicado;
- ✗ vermelho: erro (veja a [seção 18](#18-problemas-comuns-e-soluções)).

Para ver a versão nova, recarregue a página ignorando o cache do navegador: **Ctrl + Shift + R** (Windows/Linux) ou **Cmd + Shift + R** (Mac).

### Desfazer uma alteração

Abra o arquivo e clique em **History**. Escolha a versão anterior, abra-a (**View file**), copie o conteúdo e cole por cima da versão atual, com **Edit → Commit changes**.

---

## 3. O cabeçalho dos arquivos (front matter) e os erros mais comuns

Quase todos os arquivos `.md` do site começam com um cabeçalho entre duas linhas `---`. Ele é escrito em YAML:

```yaml
---
title: Financiamento
nav:
  order: 4
  tooltip: Projetos e bolsas
---
```

Regras que evitam a maioria dos erros:

- **Recuo com espaços, nunca com Tab.** Itens dentro de outro levam dois espaços (`  order: 4`).
- **Use aspas** quando o texto tiver dois-pontos seguido de espaço (`: `), começar com `*`, `[`, `{`, `#`, `@` ou `-`, ou contiver `#`. Exemplo: `title: "Revisão de Alfaria: métodos integrativos"`.
- **Números que começam com zero ou só com dígitos longos**, como o Lattes, vão entre aspas: `lattes: "3315430116303083"`.
- **Não use links em Markdown dentro do cabeçalho.** Errado: `orcid: [0000-0002-...](https://orcid.org/...)`. Certo: `orcid: 0000-0002-8792-7719`.
- **Listas** começam com `- ` (hífen e espaço), alinhadas:

```yaml
aliases:
  - G. P. Camacho
  - Gabriela P. Camacho
```

- Linhas que começam com `#` dentro do cabeçalho são comentários (não aparecem no site).

Abaixo do segundo `---` vem o texto da página, em Markdown:

| Para | Escreva |
| --- | --- |
| itálico | `*Ectatomma*` |
| negrito | `**texto**` |
| link | `[texto](https://endereço)` |
| título de seção | `## Título` (e `### Subtítulo`) |
| lista | `- item` |
| tabela | linhas com `|`, como nas páginas Financiamento e Notícias |

Trechos entre `{% ... %}` são comandos do site (botões, seções, galerias). Copie-os como estão e não apague as chaves nem os sinais de porcentagem.

---

## 4. Mapa do site: qual arquivo edita cada seção

Cada página é um arquivo `index.md` dentro de uma pasta. O nome da pasta é o endereço da página: `team/index.md` aparece em `/team/`.

| Página | Texto em português | Texto em inglês | Dados e imagens |
| --- | --- | --- | --- |
| Página inicial (apresentação, números e destaques da coleção, últimas notícias) | `index.md` | `en/index.md` | `_data/colecao.yaml`, `_posts/` |
| Pesquisa | `research/index.md` | `en/research/index.md` | blocos `<div class="bloco">` no próprio arquivo |
| Expedições | `expedicoes/index.md` | `en/expeditions/index.md` | `_data/expedicoes.yaml`, `images/expedicoes/<nome>/` |
| Coleção | `colecao/index.md` | `en/collection/index.md` | `_data/colecao.yaml` |
| Financiamento | `funding/index.md` | `en/funding/index.md` | três listas no próprio arquivo |
| Equipe | `team/index.md` | `en/team/index.md` | `_members/`, `_data/team_sections.yaml`, `_data/types.yaml`, `_data/group_photos.yaml`, `images/equipe/`, `images/grupo/` |
| Publicações e produtos | `projects/index.md` | `en/projects/index.md` | `_data/orcid.yaml`, `_data/sources.yaml` |
| Notícias e Na mídia | `blog/index.md` | `en/news/index.md` | `_posts/`, `images/noticias/`, `_data/midia.yaml` |
| Contato | `contact/index.md` | `en/contact/index.md` |  |

| Outros | Onde |
| --- | --- |
| Menu | `_data/menu.yaml` |
| Subtítulo, botões fixos | `_data/strings.yaml` |
| Título, descrição, links do rodapé | `_config.yaml` |
| Cores e fontes | `_styles/-theme.scss` |
| Caixas de Pesquisa, colunas de Contato, item ativo do menu | `_styles/paginas.scss` |

As pastas `expedicoes/<nome>/` e `en/expeditions/<nome>/` só guardam redirecionamentos de endereços antigos. Não acrescente conteúdo nelas.

Arquivos que **não** devem ser editados à mão: `_data/citations.yaml` (gerado pelo ORCID), a pasta `_cite/`, a pasta `.github/workflows/` e os arquivos `Gemfile`/`Gemfile.lock`.

---

## 5. Identidade visual

### 5.1 Nome do site e subtítulo

- **Nome** (aparece no topo, na aba do navegador e nos buscadores): `title:` em `_config.yaml`.
- **Subtítulo** que aparece embaixo do nome, no topo: `subtitle:` em **`_data/strings.yaml`**, uma vez em `pt-BR:` e outra em `en:`. O `subtitle:` de `_config.yaml` só é usado se o de `strings.yaml` estiver vazio, por isso é o de `strings.yaml` que vale.
- **Descrição** usada pelo Google e em pré-visualizações de links: `description:` em `_config.yaml`.

### 5.2 Logo do topo

- O topo mostra `images/logo.png` (o logo circular do laboratório, com fundo transparente fora do círculo).
- Para trocar, envie outra imagem com o mesmo nome, `logo.png`, para `images/`. De preferência quadrada, com fundo transparente, com cerca de 400 × 400 px.
- A ordem de preferência é: `logo.png`; se não existir, `logo.svg`; se não existir, `logo.jpg`. Para usar o `logo.svg`, apague o `logo.png`. Atenção: um SVG que contém uma imagem embutida pode ficar muito pesado (o `logo.svg` atual tem 1,7 MB), o que deixa todas as páginas lentas.
- **Tamanho do logo:** no começo de `_styles/header.scss`:
  - `$logo: 56px;` nas páginas internas;
  - `$logo-big: 140px;` na página inicial.
- Para esconder o nome ao lado do logo, acrescente `logo-text: false` em `_config.yaml`.

### 5.3 Ícone da aba do navegador

- É o arquivo `images/icon.png` (hoje, o logo do laboratório em 256 × 256 px).
- Para trocar, envie outro `icon.png`, quadrado, para `images/`.
- O navegador guarda o ícone por bastante tempo. Se não mudar, feche e abra a aba, ou teste numa janela anônima.

### 5.4 Imagem do topo e do rodapé

- Arquivo: `images/background.jpg` (hoje, a foto de Guilherme Ide da formiga com a formiguinha laranja).
- Para trocar, envie outra imagem com o mesmo nome para `images/`. Funciona melhor uma imagem **panorâmica**, com cerca de 2400 × 800 px: nas páginas internas o topo é uma faixa baixa, que mostra só uma tira horizontal da foto.
- Para usar imagens diferentes no topo e no rodapé, troque `header:` e `footer:` em `_config.yaml`. Uma página pode ter topo próprio com `header: images/outra.jpg` no cabeçalho dela.
- **Parte da foto que aparece na faixa:** em `_styles/background.scss`, `background-position: 50% 70%;`. O primeiro número é a posição horizontal e o segundo, a vertical (0% = topo da foto, 100% = base).
- **Escurecimento sobre a foto** (para o texto ficar legível): em `_styles/background.scss`, a linha `background: linear-gradient(90deg, #1d1a15d9 0%, #1d1a15b3 50%, #1d1a159e 100%);`. Os dois últimos caracteres de cada cor são a opacidade, em hexadecimal: `d9` ≈ 85%, `b3` ≈ 70%, `9e` ≈ 62%, `80` = 50%, `66` = 40%. Valores menores deixam a foto mais clara, mas o menu pode ficar difícil de ler.
- **Crédito da foto** (no rodapé): `photo_credit:` em `_data/strings.yaml`, em português e em inglês. Para tirar o crédito, apague as duas linhas.
- O site acrescenta automaticamente um código ao endereço da imagem a cada atualização, para o navegador não mostrar a imagem antiga guardada no cache.

**Capa da página inicial.** A página inicial mostra a mesma `images/background.jpg` grande e sem escurecer, com o logo e o nome do laboratório sobre a área clara à direita. Ela aparece por causa de `capa: true` no cabeçalho de `index.md` e de `en/index.md`; o nome do laboratório é o `capa_titulo:`.

- Ao trocar a foto, prefira uma com área clara e vazia no alto à direita, senão o texto fica ilegível. O ideal são 2400 px de largura ou mais.
- Altura da foto, parte que aparece (`object-position`) e posição do texto: `_styles/capa.scss`.
- Se o topo das outras páginas usar outra foto, deixe `header:` em `_config.yaml` para elas e ponha `header: images/nome.jpg` no cabeçalho das duas páginas iniciais.

### 5.5 Cores

As cores ficam em `_styles/-theme.scss`, em dois blocos: modo claro (`[data-dark="false"]`) e modo escuro (`[data-dark="true"]`). A paleta foi tirada do logo.

| Variável | Para que serve | Modo claro | Modo escuro |
| --- | --- | --- | --- |
| `--primary` | links, botões, item do menu ao passar o mouse | `#4a5a54` cinza-esverdeado (vespa) | `#f9cb6b` âmbar |
| `--secondary` | fundo das etiquetas (tags) | `#f7d78e` amarelo-claro (formiga) | `#4f5246` oliva escuro |
| `--strong` | títulos, negritos, nomes nos cartões, títulos de publicações | `#4b2906` marrom do logo | `#f7d78e` amarelo-claro |
| `--text` | texto comum | `#26271f` quase-preto oliva | `#f1efe6` creme |
| `--background` | fundo da página | `#ffffff` branco | `#1d1a15` marrom quase preto |
| `--background-alt` | fundo de caixas e seções alternadas | `#edefe4` (fundo do círculo do logo) | `#26221b` |
| `--light-gray` | bordas e linhas | `#d9dccf` | `#3a362d` |
| `--gray` | textos secundários (função, datas) | `#65695b` | `#a7a38c` |
| `--dark-gray` | detalhes | `#4f5246` | `#c9c6b2` |

Cuidados:

- Texto precisa de contraste com o fundo. Ferramenta para conferir: https://webaim.org/resources/contrastchecker/ (mínimo 4,5:1 para texto comum).
- Âmbar ou amarelo **nunca** como cor de texto sobre fundo branco (contraste muito baixo); só como fundo de etiquetas e botões.
- O botão de idioma tem cor própria (âmbar), definida em `_styles/header.scss`, no bloco `nav > a.lang-switch`.

### 5.6 Fontes

Em `_styles/-theme.scss`, no bloco `:root`:

```scss
--title: "Literata", serif;      // nome do site no topo
--heading: "Literata", serif;    // títulos, menu e botões
--body: "Noto Sans", sans-serif; // texto
--code: "Roboto Mono", monospace;
```

- Qualquer fonte do [Google Fonts](https://fonts.google.com) funciona: troque o nome entre aspas e o site carrega a fonte sozinho.
- A fonte escolhida precisa ter os pesos usados pelo site (200, 400, 500 e 600, definidos logo abaixo em `--thin`, `--regular`, `--semi-bold`, `--bold`). Se algum peso não existir na fonte, nenhuma fonte carrega. Literata e Noto Sans têm todos.
- Evite fontes com mais de um espaço no nome (por exemplo, "Source Sans 3"): o site monta o endereço do Google Fonts trocando só o primeiro espaço.

### 5.7 Menu

- O menu fica em `_data/menu.yaml`, com uma lista para `pt-BR:` e outra para `en:`. Cada item tem:
  - `url:` o endereço da página, entre barras (por exemplo, `/team/`);
  - `label:` o texto que aparece no menu.
- A ordem do arquivo é a ordem do menu. A página aberta aparece sublinhada.
- Para tirar um item do menu, apague as duas linhas dele (a página continua existindo no endereço dela).
- Para uma página nova, crie `eventos/index.md` com o cabeçalho abaixo e acrescente o item em `_data/menu.yaml`. Faça o mesmo na versão em inglês (`en/events/index.md`, com `lang: en` e `translation: /eventos/`).

```yaml
---
title: Eventos
translation: /en/events/
---

# Eventos
```

### 5.8 Botão de idioma

- Texto do botão: `switch_label:` em `_data/strings.yaml` ("English" nas páginas em português, "Português" nas em inglês).
- O botão só aparece nas páginas que têm `translation:` no cabeçalho (ver [seção 15](#15-versão-em-inglês)).
- Aparência: `_styles/header.scss`, bloco `nav > a.lang-switch`.

### 5.9 Rodapé

- **Ícones de links** (e-mail, GitHub, ORCID): bloco `links:` em `_config.yaml`. Para acrescentar, use os tipos de `_data/types.yaml`, como `instagram: hymenopteralab`, `twitter:`, `youtube:`.
- **Crédito da foto:** `photo_credit:` em `_data/strings.yaml`.
- **Botão de modo escuro:** fica no canto do rodapé. O site abre no modo claro e lembra a escolha de cada visitante no navegador dele.

### 5.10 Imagem de compartilhamento

Quando alguém compartilha o link do site (WhatsApp, redes sociais), aparece a imagem `images/share.jpg`. Para trocar, envie outra com o mesmo nome (ideal: 1200 × 630 px).

---

## 6. Apresentação

O primeiro parágrafo de `index.md` e de `en/index.md`, logo abaixo da capa, é o texto de apresentação do laboratório.

Depois dele vêm os números e os destaques da coleção (dados em `_data/colecao.yaml`, ver [seção 9](#9-coleção)) e os títulos das três notícias mais recentes, que entram sozinhos a partir de `_posts/`. Para mudar a quantidade, altere `limit=3` em `index.md` e em `en/index.md`.

---

## 7. Pesquisa

Página Pesquisa: `research/index.md` (e `en/research/index.md`, em inglês). A página tem duas partes: os **temas de pesquisa** e **Como trabalhamos: visão e políticas**. Cada tema é uma caixa:

```markdown
<div class="bloco" markdown="1">
{% include pesquisa-imagem.html tema="taxonomia" %}

### Título do tema

Uma ou duas frases sobre o tema.
</div>
```

- **O que entra:** temas amplos e duradouros. Projetos específicos, com título e processo, ficam na página Financiamento.
- **Visão e políticas:** o parágrafo e as quatro caixas abaixo do título `## Como trabalhamos` (em inglês, `## How we work`). Ao mudar uma política, mude nas duas línguas.
- **Novo tema:** copie um bloco inteiro (do `<div` ao `</div>`) e cole antes do `</div>` final do grupo.
- **Remover:** apague o bloco inteiro.
- **Imagem do tema:** a linha `{% include pesquisa-imagem.html tema="taxonomia" %}` no início do bloco mostra a figura descrita em `_data/pesquisa_imagens.yaml` (arquivo em `images/pesquisa/`, legenda, fonte, DOI e licença, nas duas línguas). Se o tema não estiver nesse arquivo, a caixa aparece sem imagem.
- **Foto do próprio laboratório:** no `_data/pesquisa_imagens.yaml`, use `link` e `link_en` (uma página do site) no lugar de `doi` e `licenca`, como no tema `inventarios`.
- **Licença das figuras:** use só figuras de artigos com licença que permita (CC BY, CC0 ou CC BY-NC-ND) e mantenha a fonte e a licença na legenda. Com CC BY-NC-ND a figura tem de aparecer inteira, sem recorte. Nas demais, peça autorização à revista.
- As caixas se ajustam sozinhas em colunas (uma coluna no celular).

---

## 8. Expedições de campo

As expedições aparecem em cartões na página Expedições (`expedicoes/index.md` e `en/expeditions/index.md`): foto de capa, título, local, período e resumo. Os cartões não abrem outra página. As mais recentes aparecem primeiro.

### Dados: `_data/expedicoes.yaml`

Um bloco por expedição, com os textos nas duas línguas:

```yaml
- fotos: chapada-diamantina         # nome da pasta em images/expedicoes/
  ano_mes: "2024-07"                # para ordenar, no formato AAAA-MM
  titulo: "Expedição à Chapada Diamantina"
  titulo_en: "Chapada Diamantina Expedition"
  local: "Chapada Diamantina, Bahia"
  local_en: "Chapada Diamantina, Bahia, Brazil"
  periodo: "julho de 2024"
  periodo_en: "July 2024"
  resumo: "Uma ou duas frases."
  resumo_en: "One or two sentences."
```

- **Nova expedição:** copie um bloco, cole e altere. A ordem no arquivo não importa: o site ordena por `ano_mes`.
- Recuo de dois espaços nas linhas abaixo do `-`; textos com dois-pontos entre aspas.

### Foto de capa

- Envie para `images/expedicoes/<nome>/` uma foto chamada **`capa.jpg`**. Sem ela, a capa é a primeira foto da pasta em ordem alfabética; sem nenhuma foto, aparece uma imagem neutra.
- Reduza antes de enviar: cerca de 1600 px no lado maior e menos de 500 KB.
- **Crédito:** `credito: Nome de quem fotografou` no bloco da expedição. Aparece abaixo da foto como "Foto: Nome". É opcional.
- Para mostrar mais fotos de uma expedição, publique uma notícia (seção 13) com as fotos no texto.

---

## 9. Coleção

Página Coleção: `colecao/index.md` (e `en/collection/index.md`, em inglês), mais `_data/colecao.yaml`.

A página tem: apresentação, fotos, galeria do AntWeb, mapa, três gráficos, acesso aos dados, como citar, catálogos de material-tipo e informações sobre visitas e empréstimos.

### Números, destaques e gráficos

Tudo fica em `_data/colecao.yaml`, com os textos nas duas línguas. Os números e os destaques aparecem na página inicial; os gráficos, na página Coleção.

- `numeros:` os números grandes da página inicial (`valor`, `valor_en`, `nome`, `nome_en`).
- `destaques:` os cartões (`titulo`, `texto` e as versões `_en`). Para acrescentar, copie um bloco inteiro. Itálico: `*Vulcanidris*`.
- `graficos:` os dados dos três gráficos (`tipos`, `familias`, `decadas`). Mude só o número depois de `n:`, sem ponto de milhar; o tamanho das barras se ajusta sozinho.
- O total de exemplares montados não é conhecido e não deve aparecer. O número de tipos de formigas (5.765) vem do catálogo de 2025.
- Os números não se atualizam sozinhos. As fontes estão anotadas no próprio arquivo.

### Fotos do AntWeb e mapa

- Galeria da página Coleção: lista `galeria_antweb:` em `_data/colecao.yaml`. Para trocar uma foto, envie `images/colecao/antweb/<codigo>.jpg` (código do exemplar em minúsculas) e altere a linha.
- Fotos do AntWeb têm licença CC BY 4.0: mantenha sempre o fotógrafo, o AntWeb e o código. Nos cartões da página inicial, use `foto_autor`, `foto_codigo` e, se quiser, `foto_legenda`.
- O mapa ("De onde vêm as formigas") é um desenho pronto, `_includes/colecao-mapa-svg.html`, feito com os registros do MZSP no AntWeb consultados pelo GBIF em 28/12/2026. Ele não se atualiza sozinho. As barras ao lado ficam em `antweb_paises` e `antweb_estados`.

### Fotos da coleção

Envie para `images/colecao/` com exatamente estes nomes; as que não existem simplesmente não aparecem:

- alto da página Coleção: `gavetas.jpg` (horizontal) e `exemplar.jpg` (vertical ou quadrada);
- cartões da página inicial (horizontais, cerca de 1200 × 800 px): `vulcanidris.jpg`, `borgmeier-kempf.jpg`, `tipos-formigas.jpg`, `vespas.jpg`, `abelhas.jpg`, `parasitoides.jpg`.

As legendas das fotos do alto ficam em `fotos:`, no mesmo arquivo.

### Botões de download dos dados (GBIF, SiBBr, speciesLink)

Em `_data/colecao.yaml`, preencha `link:` de cada base quando o conjunto de dados estiver publicado:

```yaml
dados:
  - nome: GBIF
    nome_en: GBIF
    icon: fa-solid fa-earth-americas
    link: "https://www.gbif.org/dataset/xxxxxxxx"
```

- Botões com `link: ""` não aparecem. Enquanto nenhum tiver link, aparece o aviso "Os links para o conjunto de dados publicado serão acrescentados aqui em breve".
- Para acrescentar outra base, copie um bloco (do `- nome:` até o `link:`). Ícones: https://fontawesome.com/search?ic=free (use o nome completo, como `fa-solid fa-database`).

### Catálogos de material-tipo

Também em `_data/colecao.yaml`, na lista `catalogos:`, com `titulo`, `ref` (autores, revista, ano) e `link`.

### Textos

Apresentação, "Como citar" e "Visitas, empréstimos e envio de material" ficam em `colecao/index.md` (e em `en/collection/index.md`).

---

## 10. Produtos: publicações e repositórios

Página Publicações e produtos: `projects/index.md` (e `en/projects/index.md`, em inglês). Tem três partes: os artigos em destaque, a lista de publicações e "Protocolos, códigos e dados" (`#produtos`), com os repositórios da organização.

### 10.1 Publicações (automáticas, pelo ORCID)

- A lista vem do ORCID das pessoas listadas em `_data/orcid.yaml`. Hoje, só o da Gabi:

```yaml
- orcid: 0000-0002-8792-7719 # Gabriela Procópio Camacho
```

- Para incluir as publicações de outra pessoa, acrescente uma linha `- orcid: 0000-...`. Publicações repetidas entre pessoas (mesmo DOI) aparecem uma vez só.
- A lista se atualiza **toda segunda-feira** e a cada alteração no site. Uma publicação nova no ORCID aparece no site na próxima atualização.
- **Nunca edite `_data/citations.yaml`**: ele é refeito a cada atualização.

### 10.2 Corrigir, completar ou esconder uma publicação (`_data/sources.yaml`)

Em `_data/sources.yaml`, cada bloco começa com o identificador da publicação. É o código que aparece embaixo dela na lista de publicações (por exemplo, `doi:10.1016/j.cub.2025.03.023`). O que você escrever substitui o que veio do ORCID; o resto continua automático.

Se o arquivo terminar com `[]`, apague essa linha antes de acrescentar o primeiro bloco.

**Itálico no título** (nomes de espécies): use `<i>…</i>` e aspas:

```yaml
- id: doi:10.xxxx/xxxxx
  title: "<i>Vulcanidris cratensis</i>, a new fossil ant from the Crato Formation"
```

**Esconder um registro** (por exemplo, duplicatas vindas do Web of Science, sem título):

```yaml
- id: "wosuid:ZOOREC:ZOOR15301004097"
  remove: true

- id: "wosuid:WOS:000948800900140"
  remove: true
```

**Acrescentar uma publicação que não está no ORCID** (pelo DOI):

```yaml
- id: doi:10.xxxx/xxxxx
```

**Imagem, etiquetas e botões de dados e código** numa publicação:

```yaml
- id: doi:10.xxxx/xxxxx
  image: images/publicacoes/nome.jpg
  tags:
    - formicidae
  buttons:
    - type: data
      link: https://doi.org/10.5281/zenodo.xxxxxxx
    - type: source
      link: https://github.com/HymenopteraLab-MZUSP/analise-xxxx
```

**Lista de autores manual** (raramente necessário; ao incluir `authors`, é preciso listar todos):

```yaml
  authors:
    - Autor A
    - Gabriela P. Camacho
    - Autor C
```

Para resolver na origem, também dá para corrigir, juntar ou apagar obras diretamente no perfil do ORCID.

### 10.3 Nomes do laboratório em negrito (automático)

- Nas listas de autores, os nomes de quem tem arquivo em `_members/` (membros atuais, colaboradores, coorientados e egressos) aparecem **em negrito** automaticamente.
- São reconhecidas as formas completas e abreviadas: "Gabriela Procópio Camacho", "Gabriela P. Camacho", "G. P. Camacho", "GP Camacho", "G. Procópio Camacho", "Gabriela Camacho", "G. Camacho". Acentos e partículas (de, da, dos) são ignorados.
- **Alguém assina de outro jeito:** acrescente a forma em `aliases:` no arquivo da pessoa em `_members/`.
- **Destaque indevido** (um coautor de fora com o mesmo sobrenome e a mesma inicial): acrescente `highlight: false` no arquivo do membro com aquele nome. A pessoa deixa de ser destacada.
- Código responsável: `_plugins/highlight.rb` (não precisa ser editado).

### 10.4 Em destaque (`_data/publicacoes_destaque.yaml`)

Os artigos no alto da página Publicações vêm de `_data/publicacoes_destaque.yaml`, em português e inglês. Para trocar um artigo, copie um bloco e altere os campos. Três ou quatro artigos bastam.

- Cada artigo mostra uma **imagem** (`imagem`, `alt`, `alt_en`) ou, se não houver, um **número grande** (`numero`, `unidade`).
- Use só figuras com licença aberta, com `licenca` e `licenca_link`, ou fotos do próprio laboratório, com `credito: "Foto: Nome"`. Figuras CC BY-NC-ND entram inteiras, sem recorte.
- `texto` é uma explicação curta, para quem não é da área.

### 10.5 Todos os repositórios (automático)

- Lista sozinha todos os repositórios **públicos** da organização, com seus *topics* como etiquetas clicáveis.
- Repositórios privados não aparecem. Para aparecer, torne o repositório público (**Settings → General → Danger Zone → Change visibility**).
- Clique numa etiqueta para filtrar a lista.

---

## 11. Equipe

Página Equipe: `team/index.md` (e `en/team/index.md`, em inglês), uma pessoa por arquivo em `_members/` e as categorias em `_data/team_sections.yaml`.

### 11.1 O arquivo de cada pessoa

Exemplo completo (`_members/nome-sobrenome.md`):

```yaml
---
name: Nome Sobrenome
image: images/equipe/nome-sobrenome.jpg
role: mestrado
description: Mestrado — revisão taxonômica de Ectatomma
description_en: MSc — taxonomic revision of Ectatomma
affiliation: Museu de Zoologia da USP
aliases:
  - N. Sobrenome
links:
  email: nome@usp.br
  lattes: "0000000000000000"
  orcid: 0000-0000-0000-0000
  google-scholar: XXXXXXXXXXXX
  scopus: "00000000000"
  researcherid: X-0000-0000
  researchgate: Nome-Sobrenome
  bv-fapesp: 000000/nome-sobrenome
grupo: formigas
projeto: 'Título do projeto, com *gêneros* em itálico.'
projeto_en: 'Project title in English.'
bolsa: 'mestrado FAPESP, processo [0000/00000-0](https://bv.fapesp.br/pt/bolsas/000000/).'
bolsa_en: 'FAPESP MSc fellowship, grant [0000/00000-0](https://bv.fapesp.br/en/bolsas/000000/).'
coorientador: Nome Sobrenome
bio: Uma ou duas frases de perfil.
bio_en: The same profile in English.
---

**Projeto:** título do projeto.

**Bolsa:** modalidade, agência e processo.

---

<div lang="en" markdown="1">

**Project:** project title.

**Fellowship:** type, agency and grant number.

</div>
```

| Campo | O que é |
| --- | --- |
| `name` | Nome como aparece no site |
| `image` | Foto (envie para `images/equipe/`) |
| `role` | Categoria na seção Equipe (tabela abaixo) |
| `description` / `description_en` | Linha abaixo do nome no cartão. Sem ela, aparece o nome da categoria |
| `affiliation` | Instituição (guardada no arquivo; não aparece no cartão) |
| `aliases` | Outras formas do nome nas publicações (para o negrito automático) |
| `links` | E-mail, Lattes (só os números, entre aspas), ORCID, Google Scholar (o código `user=` do endereço do perfil), Scopus (o número `authorId=`), ResearcherID, ResearchGate (o final do endereço, depois de `/profile/`) e BV FAPESP (o final do endereço, depois de `/pesquisador/`). Também se pode colar o endereço inteiro (`https://...`). Aparecem nesta ordem, só os preenchidos. E-mail: publique só com a concordância da pessoa |
| `grupo` | Etiqueta da ficha: `formigas`, `vespas`, `abelhas`, `colecao` ou `genomica` (lista em `_data/grupos_estudo.yaml`) |
| `projeto`, `bolsa` / `_en` | Projeto e bolsa, mostrados na ficha. Escreva entre aspas simples |
| `coorientador` | Opcional |
| `foto_posicao` | Opcional: ajusta o recorte da foto, por exemplo `72% 30%` (horizontal e vertical) |
| `bio` / `bio_en` | Perfil curto, mostrado só para quem não tem `projeto`. Use `*itálico*` para gêneros |
| `highlight: false` | Opcional: não destacar a pessoa nas publicações |

- Não há mais página individual: o que aparece no site é a ficha (foto, nome, função, grupo, projeto, bolsa, coorientação e links). O texto abaixo do cabeçalho do arquivo fica guardado, mas não é mostrado; pode ficar como registro.
- **Fotos:** em pé ou quadradas, rosto centralizado ou um pouco acima do centro, com pelo menos 800 px no lado maior (e no máximo uns 1200, para a página abrir rápido). Na ficha, a foto ocupa toda a coluna da esquerda; no celular, a largura toda. O nome do arquivo deve ser exatamente o do campo `image:` (atenção a maiúsculas e à extensão `.jpg` × `.jpeg`). Sem foto, aparece um avatar neutro.

### 11.2 Categorias (`role`)

| `role` | Categoria |
| --- | --- |
| `principal-investigator` | Pesquisadora principal |
| `gerente` | Gerente de coleções |
| `pesquisador` | Pesquisadores |
| `postdoc` | Pós-doutorado |
| `phd` | Doutorado |
| `mestrado` | Mestrado |
| `undergrad` | Iniciação científica |
| `extensao` | Extensão |
| `tecnico` | Treinamento técnico |
| `colaborador` | Colaboradores |
| `coorientacao` | Coorientações |
| `egresso-posdoc` | Egressos → Pós-doutorado |
| `egresso-doutorado` | Egressos → Doutorado |
| `egresso-mestrado` | Egressos → Mestrado |
| `egresso-tcc` | Egressos → Trabalho de conclusão de curso |
| `egresso-ic` | Egressos → Iniciação científica |
| `egresso-estagio` | Egressos → Estágio e outras orientações |
| `ex-membro` | Egressos → Outros |
| `egresso-colaborador` | Egressos → Colaboradores |

- **Coorientações e egressos** aparecem como lista simples, um abaixo do outro: nome, função (`description`) e ícones dos links acadêmicos, sem foto e sem caixa.
- **Formato de cada categoria**, em `_data/team_sections.yaml`:
  - sem nada: cartão com foto e perfil;
  - `list: true`: lista simples, sem foto e sem caixa;
  - `compact: true`: cartão sem foto.
  Para trocar o formato de uma categoria, mude ou apague essa linha no bloco dela. O estilo da lista fica no fim de `_includes/team-sections.html`, nas linhas que começam com `.member-list`.
- **Ordem e nomes das categorias:** `_data/team_sections.yaml`. Mudar a ordem dos blocos muda a ordem na página. Categorias sem ninguém não aparecem.
- **Nova categoria:** acrescente um bloco em `team_sections.yaml` (`role`, `pt`, `en`) e outro em `_data/types.yaml` com o mesmo nome (`description`, `description_en`, `icon`).
- Dentro de cada categoria, a ordem é alfabética pelo nome do arquivo.

### 11.3 Quando alguém sai do laboratório

Não apague o arquivo. Troque o `role` para a categoria de egresso (por exemplo, `mestrado` → `egresso-mestrado`) e ajuste `description` (por exemplo, `Mestrado, 2026 — MZUSP`). Assim a pessoa continua no histórico e os nomes dela seguem em negrito nas publicações.

O site mostra só egressos de 2022 em diante. Os anteriores (Brianna Santamaria, Júlio Chaul e Weslly Franco) ficam com `role: egresso-anterior`, que não aparece na página.

### 11.4 Pessoa nova

1. Envie a foto para `images/equipe/` como `nome-sobrenome.jpg`.
2. Em `_members/`, **Add file → Create new file**, nome `nome-sobrenome.md`.
3. Cole o modelo da 11.1 e preencha.

### 11.5 Fotos do grupo (uma por ano)

- Ficam no fim da seção Equipe, da mais recente para a mais antiga.
- Envie a foto para `images/grupo/` como `2026.jpg`, `2025.jpg` etc. Um ano só aparece no site depois que a foto dele é enviada.
- Em `_data/group_photos.yaml`, cada ano tem:

```yaml
- year: 2026
  image: images/grupo/2026.jpg
  date: "12 de dezembro de 2026"
  date_en: "12 December 2026"
  caption: Equipe do Laboratório de Hymenoptera no MZUSP.
  caption_en: The Hymenoptera Laboratory team at MZUSP.
```

- `date` é opcional (deixe `""`). Para tirar um ano, apague o bloco dele.

### 11.6 Textos da seção

A introdução, a seção "Venha trabalhar conosco" (um bloco por nível, com o que mandar no e-mail e as bolsas) e o título "Fotos do grupo" ficam na página Equipe: `team/index.md` (e `en/team/index.md`, em inglês). Os cartões não abrem página própria: mostram foto, nome, função, descrição e os botões de Lattes, ORCID etc.

---

## 12. Financiamento

Página Financiamento: `funding/index.md` (e `en/funding/index.md`, em inglês). São três listas, cada uma com um subtítulo `###`. Cada item é uma linha do arquivo, começando com `- `; o `<br>` quebra a linha no site.

1. **Projetos coordenados:**
   `- **Título do projeto**<br>FAPESP — Jovem Pesquisador · Coordenação: Nome · Processo [2023/12809-0](https://bv.fapesp.br/pt/auxilios/116201/)`
2. **Bolsas:**
   `- **Nome do bolsista**: Título do projeto<br>FAPESP — Mestrado · Processo [2025/15702-8](https://bv.fapesp.br/pt/bolsas/233624/)`
3. **Outros projetos de que participo:**
   `- **Título do projeto**<br>Financiador e modalidade · Coordenação: Nome · Colaboradora · Processo [número](link)`

- Para acrescentar, copie uma linha parecida e altere. Partes que não se aplicam (sem processo, sem coordenação) podem ser apagadas, junto com o `·` antes delas.
- Itálico em nomes científicos: `*Ectatomma*`.
- **Link para a Biblioteca Virtual da FAPESP:** o número do processo aponta para a página do projeto na BV. O endereço tem um número interno da BV, diferente do número do processo:
  - auxílios: `https://bv.fapesp.br/pt/auxilios/116201/`
  - bolsas: `https://bv.fapesp.br/pt/bolsas/230748/`
  - para achar o número, busque o processo em https://bv.fapesp.br e copie o endereço da página;
  - na versão em inglês, troque `/pt/` por `/en/`.
- Sem link, apague a parte "· Processo …".
- O aviso da FAPESP ("As opiniões, hipóteses e conclusões…") fica no fim da seção e não deve ser removido.

---

## 13. Notícias, "Na mídia" e Instagram

Página Notícias: `blog/index.md` (e `en/news/index.md`, em inglês). As notícias aparecem inteiras, uma abaixo da outra, da mais recente para a mais antiga, sem página própria. Abaixo delas fica "Na mídia", que abre ao clicar.

### 13.1 Nova notícia

1. Se tiver imagem, envie para `images/noticias/` (horizontal, cerca de 1200 × 800 px).
2. Em `_posts/`, **Add file → Create new file**, com o nome `AAAA-MM-DD-titulo-curto.md` (a data no nome é a data da notícia; letras minúsculas, sem acentos, com hífens).
3. Conteúdo:

```yaml
---
title: "Defesa de mestrado de Nome Sobrenome"
image: images/noticias/titulo-curto.jpg
credito: Nome de quem fotografou   # opcional
---

Texto da notícia. Aparece inteiro no site, então prefira textos curtos (um ou dois parágrafos).
```

- `image:` é opcional.
- As notícias podem ser escritas só em português: a versão em inglês mostra a mesma lista.
- Links dentro da notícia devem ser externos (outros sites) ou para páginas do site, como `[Publicações](/projects/)`.
- Para mostrar só as notícias mais recentes, troque `{% include noticias-lista.html %}` por `{% include noticias-lista.html limit=5 %}`.

### 13.2 "Na mídia": `_data/midia.yaml`

Aparece como lista (título com link, veículo, país e data). Um bloco por matéria; coloque as mais recentes no topo:

```yaml
- data: "24/04/2025"
  veiculo: "Jornal da USP"
  pais: "Brasil"
  pais_en: "Brazil"
  titulo: "Título da matéria"
  link: "https://endereço-da-matéria"
```

A mesma lista aparece nas duas línguas (o título fica no idioma original da matéria).

### 13.3 Instagram

O link para o perfil [@hymenopteralab](https://www.instagram.com/hymenopteralab/) fica no texto de introdução da seção Notícias.

---

## 14. Contato

Página Contato: `contact/index.md` (e `en/contact/index.md`, em inglês): e-mail, endereço e mapa, em duas colunas (uma no celular).

- **Mapa:** `{% include map.html query="Museu de Zoologia da USP, Avenida Nazaré, 481, Ipiranga, São Paulo" title="..." %}`. O `query` é o que se digitaria na busca do Google Maps.

---

## 15. Versão em inglês

- Cada página tem um arquivo em cada língua (tabela da [seção 4](#4-mapa-do-site-qual-arquivo-edita-cada-seção)). O cabeçalho da versão em português tem `translation:` com o endereço da versão em inglês, e o da versão em inglês tem `lang: en` e `translation:` com o endereço da versão em português. O botão de idioma leva de uma para a outra.
- **Ao mudar o texto de uma página, mude também a outra língua.**
- **Equipe:** cada pessoa tem um arquivo só, com `bio_en`, `description_en` e o texto em inglês dentro de `<div lang="en" markdown="1">`.
- **Expedições e Na mídia:** os campos `_en` nos arquivos de `_data/`.
- **Textos fixos da interface** (subtítulo, botão de idioma, crédito da foto, modo escuro): `_data/strings.yaml`, uma seção `pt-BR:` e outra `en:`.
- **Notícias:** podem ficar só em português.

---

## 16. O que se atualiza sozinho

O repositório tem rotinas automáticas (pasta `.github/workflows/`, não editar):

| Rotina | Quando roda | O que faz |
| --- | --- | --- |
| **on-push** | a cada alteração | atualiza as publicações pelo ORCID e reconstrói o site |
| **on-schedule** | toda segunda-feira | atualiza as publicações |
| **on-pages** / **pages build and deployment** | após cada construção | publica o site |

Para forçar uma atualização das publicações sem editar nada: aba **Actions → On push to main → Run workflow → Run workflow**.

Também são automáticos: a lista de repositórios públicos, o negrito dos nomes do laboratório nas publicações, as capas e a ordem das expedições, a ordem das notícias e das fotos do grupo.

---

## 17. A organização no GitHub

As regras completas estão em `CONTRIBUTING.md`, no repositório `.github` da organização. Resumo:

1. **Criar repositório** a partir do `template-hymenopteralab` (**Use this template → Create a new repository**), sempre com dono `HymenopteraLab-MZUSP`.
2. **Nome** com prefixo: `pop-`/`protocolo-`, `pipeline-`, `analise-`, `dados-`, `ensino-` (minúsculas e hífens).
3. **Visibilidade:** começa privado; torna-se público ao publicar o trabalho. Só os públicos aparecem no site.
4. **Topics obrigatórios** (engrenagem ao lado de **About**):
   - tipo: `protocolo`, `pipeline`, `analise`, `dados` ou `ensino`;
   - responsável: `nome-sobrenome`;
   - financiamento, um por processo, sem barras: `fapesp-2023-12809-0`, `capes`, `cnpq-123456-2024-0`;
   - tema (opcional): `formicidae`, `uce`, `biogeografia`…
5. **README e CITATION.cff** preenchidos, com a seção Financiamento e a frase exigida pela FAPESP.
6. **Dados:** nada acima de 50 MB; dados brutos em SRA, GenBank, Zenodo ou Dryad; nunca senhas, dados pessoais ou coordenadas precisas de espécies ameaçadas; SisGen quando houver acesso ao patrimônio genético.
7. **Versões e DOI:** ao submeter artigo ou depositar tese, criar um *release* (`v1.0.0`); a integração com o Zenodo gera o DOI.
8. **Ao sair do laboratório:** o repositório fica na organização, com a autoria registrada.

Os topics de financiamento viram etiquetas na lista de repositórios do site: clicar em `fapesp-2023-12809-0` mostra tudo o que foi produzido com o projeto Jovem Pesquisador, útil para relatórios.

---

## 18. Problemas comuns e soluções

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| ✗ vermelho na aba Actions (build-site) | erro de digitação no cabeçalho de algum arquivo | Clique no ✗ → no passo que falhou, procure a linha com `Error`. Ela costuma citar o arquivo e a linha. Corrija (veja a [seção 3](#3-o-cabeçalho-dos-arquivos-front-matter-e-os-erros-mais-comuns)) |
| Erro citando `Invalid syntax for include tag` | um `{% include ... %}` com colchetes ou filtros nos parâmetros | Copie o `include` de um exemplo que funciona; os parâmetros aceitam só texto entre aspas ou nomes simples |
| Alterei e nada mudou | site ainda construindo, ou cache do navegador | Espere o ✓ verde em Actions e recarregue com Ctrl + Shift + R, ou teste numa janela anônima |
| Imagem não aparece | nome ou pasta diferente do que está no arquivo | Confira maiúsculas, acentos e a extensão (`.jpg` × `.JPG` × `.jpeg`) |
| Publicação nova do ORCID não apareceu | a atualização é semanal | Actions → On push to main → Run workflow |
| Publicação com título vazio ("[no title info]") | obra no ORCID sem DOI (importada do Web of Science, por exemplo) | `remove: true` em `_data/sources.yaml` (seção 10.2) ou corrija no ORCID |
| Pessoa em negrito por engano nas publicações | mesmo sobrenome e inicial | `highlight: false` no arquivo do membro (seção 10.3) |
| Repositório não aparece em Produtos | repositório privado | Torne-o público |
| Página nova sem botão de idioma | falta `translation:` | Acrescente `translation:` nas duas versões (seção 15) |
| Página aparece em branco ou com "placeholder" logo depois de publicar | primeira publicação ainda propagando | Espere alguns minutos e recarregue |
| Fonte nova não carregou | a fonte não tem algum dos pesos 200, 400, 500, 600 | Escolha outra fonte ou ajuste os pesos em `-theme.scss` |

---

## 19. Histórico do que foi feito

1. **POPs no GitHub:** os 20 POPs da Coleção de Hymenoptera viraram arquivos individuais no repositório `pops-hymenoptera-mzusp`.
2. **Organização:** perfil (`.github/profile/README.md`), regras de uso (`CONTRIBUTING.md`) e repositório-modelo `template-hymenopteralab`, com convenções de nomes, topics de financiamento, licenças e citação.
3. **Site:** criado a partir do Lab Website Template, publicado em GitHub Pages, bilíngue (português e inglês), com publicações automáticas pelo ORCID.
4. **Conteúdo:**
   - linhas de pesquisa em caixas com imagem;
   - publicações na página Produtos, sem imagens;
   - repositórios automáticos com filtro por topic;
   - equipe por categorias, com perfis, links acadêmicos (Lattes, ORCID, Google Scholar, ResearcherID), coorientações, egressos e fotos do grupo;
   - financiamento com links para a BV FAPESP e outros projetos;
   - notícias com imagens, defesas, a tabela "Na mídia" (20 matérias) e o Instagram;
   - contato com mapa.
5. **Correções de construção:** a sintaxe de `include` nos cartões da equipe e o cabeçalho do perfil da Gabi.
6. **Identidade visual:** paleta tirada do logo (cinza-esverdeado, marrom nos títulos e negritos, âmbar nos destaques), fontes Literata e Noto Sans, logo e ícone do laboratório, botão de idioma destacado.
7. **Publicações:** itálico manual nos títulos, remoção de registros vazios e negrito automático dos nomes do laboratório.
8. **Coleção:** página nova com o painel do Power BI, acesso aos dados, citação, catálogos de tipos e visitas.
9. **Colaboradores:** perfis de Anderson Lepeco e Rafael dos Santos Woloski.
10. **Expedições:** seção na página Pesquisa e páginas para Tulu-Tuloi II, Chapada Diamantina, Lagoa do Cassó e Bioparque Serra Negra.
11. **Topo e equipe:** foto de Guilherme Ide no topo, com camada escura e crédito no rodapé; fotos dos cartões da equipe corrigidas.
12. **Página única (dez/2026):** o site virou uma página só em cada língua, no estilo do site do MASTO, com menu de âncoras. Pessoas, notícias e expedições deixaram de ter páginas próprias; expedições e "Na mídia" passaram para `_data/expedicoes.yaml` e `_data/midia.yaml`; o menu, para `_data/menu.yaml`; os endereços antigos redirecionam para as seções.
13. **Listas (dez/2026):** as tabelas de Financiamento e de "Na mídia" viraram listas de texto.
14. **Uma página por item do menu (dez/2026):** a página única foi dividida; cada tópico do menu tem a sua página, sem páginas subsequentes.
15. **Coleção (dez/2026):** números, destaques do acervo e gráficos no lugar do painel do Power BI.
16. **Página inicial (dez/2026):** ganhou os números e destaques da coleção e as últimas notícias.
17. **Capa (dez/2026):** foto de Guilherme Ide em destaque na página inicial, com o logo e o nome do laboratório.
18. **Pesquisa (dez/2026):** temas amplos no lugar dos projetos específicos, com imagens, e a seção "Como trabalhamos: visão e políticas".
19. **Links da equipe (dez/2026):** e-mail, Lattes, ORCID, Google Scholar, Scopus, ResearcherID, ResearchGate e BV FAPESP com o nome de cada base (`_includes/member-links.html`).
20. **Fichas da equipe (dez/2026):** duas por linha, com foto grande, projeto, bolsa, coorientação e grupo estudado; estilos em `_styles/equipe.scss`.
21. **Publicações em destaque (dez/2026):** quatro artigos no alto da página Publicações, com explicação para o público geral.
22. **Venha trabalhar conosco (dez/2026):** seção na página Equipe, com um bloco para cada nível.
23. **Coleção mais visual (dez/2026):** fotos do AntWeb e mapa de origem das formigas na página inicial e na Coleção; número de tipos corrigido e total de montados retirado.

---

## 20. Pendências conhecidas

- **Fotos:**
  - membros sem foto;
  - fotos do grupo por ano (`images/grupo/`);
  - imagens das notícias (`images/noticias/`);
  - fotos de capa das expedições (`capa.jpg`);
  - fotos da coleção (`images/colecao/`, nomes na seção 9).
- **Expedições:** resumos de Chapada Diamantina, Bioparque Serra Negra, Lagoa do Cassó e Flona Caxiuanã em `_data/expedicoes.yaml`.
- **Coleção:** links do conjunto de dados no GBIF, SiBBr e speciesLink em `_data/colecao.yaml`.
- **Produtos:** os dois registros sem título do Web of Science (`wosuid:...`), a serem escondidos em `_data/sources.yaml` ou corrigidos no ORCID.
- **Equipe:**
  - título do projeto de pós-doutorado de Otávio Guilherme Morais da Silva;
  - conferir o título do mestrado de Henrique Pereira Moleiro com o Lattes;
  - Lattes, ORCID ou Google Scholar de quem ainda não tem;
  - conferir o perfil de Anderson Lepeco, montado a partir de fontes públicas.
- **Na mídia:** conferir os links do El País e do El Debate, que não puderam ser verificados.
- **Financiamento:** número do processo do projeto PRPI-USP (deixado sem número).
- **Repositório:** os exemplos do modelo original (`_members/jane-smith.md`, `john-doe.md`, `sarah-johnson.md` e os três `_posts/…example-post…`) estão escondidos do site e podem ser apagados.

Documentação completa do modelo original, em inglês: https://greene-lab.gitbook.io/lab-website-template-docs
