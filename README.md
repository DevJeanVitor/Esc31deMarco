# Escola Municipal 31 de Março — Site Institucional

<p align="left">
  <img src="https://cdn.simpleicons.org/html5" alt="HTML5" title="HTML5" height="36" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/css" alt="CSS3" title="CSS3" height="36" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/javascript" alt="JavaScript" title="JavaScript" height="36" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/tailwindcss" alt="Tailwind CSS" title="Tailwind CSS" height="36" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/github" alt="GitHub Pages" title="GitHub Pages" height="36" />
</p>

Plataforma institucional estática da **Escola Municipal 31 de Março** (**Arapiraca - AL** | Código INEP: `27017311`), desenvolvida para centralizar informações acadêmicas, estrutura escolar, atendimento inclusivo, localização das unidades e canais de atendimento à comunidade.

> [!NOTE]
> Este documento também funciona como **manual de manutenção** para futuras alterações de **endereço físico, ponto de referência e link do Google Maps** (Sede e Anexo), **telefones da Secretaria e Coordenação** (número exibido, botão copiar e WhatsApp) e **e-mail institucional**.

> [!TIP]
> Link para acessar o site: 
---

## Índice

1. [Sobre o Projeto](#sobre-o-projeto)
2. [Tecnologias Utilizadas](#tecnologias-utilizadas)
3. [Estrutura de Pastas e Arquivos](#estrutura-de-pastas-e-arquivos)
4. [Inventário de Imagens](#inventário-de-imagens)
5. [Guia de Manutenção](#guia-de-manutenção)
   - [1. Endereço, Ponto de Referência e Link do Google Maps (Sede e Anexo)](#1-endereço-ponto-de-referência-e-link-do-google-maps-sede-e-anexo)
   - [2. Telefones da Secretaria e Coordenação](#2-telefones-da-secretaria-e-coordenação)
   - [3. E-mail Institucional](#3-e-mail-institucional)
6. [Regras de Manutenção de Imagens e GitHub Pages](#regras-de-manutenção-de-imagens-e-github-pages)
7. [Controle de Indexação (robots.txt e noindex)](#controle-de-indexação-robotstxt-e-noindex)
8. [Execução Local e Publicação](#execução-local-e-publicação)
9. [Informações Institucionais](#informações-institucionais)

---

## Sobre o Projeto

### Resumo Institucional

| Campo | Informação |
| :--- | :--- |
| **Instituição** | Escola Municipal 31 de Março |
| **Município / UF** | Arapiraca - AL |
| **Código INEP** | `27017311` |
| **Unidades** | Sede Principal e Anexo Escola 31 de Março (Antigo João Paulo II) |
| **Etapas Atendidas** | Educação Infantil 1 e 2, Ensino Fundamental I e II, EJA e AEE |
| **Arquitetura** | Site estático em página única (`index.html`) |
| **Hospedagem** | GitHub Pages |

### Seções da Página (`index.html`)

| Âncora (`id`) | Seção | Conteúdo Principal |
| :--- | :--- | :--- |
| `#a11y-bar` | Barra de Acessibilidade | Atalho para o conteúdo principal e ajuste de tamanho da fonte (`A-`, `A`, `A+`, entre `85%` e `130%`). |
| `#inicio` / `#aviso-unidades` | Início e Aviso de Unidades | Banner da equipe diretiva e aviso diferenciando Sede Principal e Anexo (Ed. Infantil). |
| `#acesso-rapido` | Acesso Rápido | Cartões de navegação direta para as principais áreas da página. |
| `#sobre` | Sobre a Escola | História, abrangência de ensino, resumo da estrutura, IDEB e Grêmio Estudantil. |
| `#galeria-fotos` | Galeria de Fotos | Carrossel interativo com 17 registros de vivências estudantis e laboratórios (com suporte a deslize *touch*). |
| `#premiacoes` | Indicadores e Premiações | Acesso ao IDEB (QEdu), modal da Galeria de Troféus (4 conquistas) e atividades extracurriculares. |
| `#ensino` | Modalidades de Ensino e BNCC | Cards com modais detalhados (Infantil, Fund. I, Fund. II e EJA) e abas da BNCC Geral e da Computação. |
| `#aee` | Atendimento Especializado (AEE) | Profissionais de apoio, material didático adaptado e acessibilidade arquitetônica. |
| `#estrutura` | Nossa Estrutura em Números | Indicadores (**20 computadores**, **12 kits de robótica**, **+800 livros**) e carrossel dos ambientes. |
| `#extracurricular` | Atividades Extracurriculares | Vitrine interativa com 8 registros: Esportes, Artes e Música, Dança e Cultura Popular, Eletrônica e Arduino. |
| `#contato` | Nosso Endereço | Seletor entre Sede Principal e Anexo, botão de copiar endereço (padrão Uber/Google) e rota no Google Maps. |
| `#meios-comunicacao` | Meios de Comunicação | Cartões da **Secretaria** e **Coordenação** (ligação `tel:`, botão **Copiar** e link WhatsApp). |
| `#duvidas` | Dúvidas Frequentes (FAQ) | 7 perguntas em formato sanfona sobre locais de aula, turnos, AEE, laboratórios, declarações, histórico e INEP. |

---

## Tecnologias Utilizadas

| Tecnologia | Arquivo / Origem | Função no Projeto |
| :--- | :--- | :--- |
| **HTML5** | `index.html` | Estrutura semântica, atributos ARIA, seções, FAQ e modais. |
| **CSS3** | `assets/css/estilos.css` (11,0 KB) | Estilos personalizados, animações, bordas e ajustes visuais. |
| **JavaScript** | `assets/js/script.js` (55,2 KB) | Alternância de unidades (`unitsData`), galerias/carrosséis com *autoplay* e deslize *touch*, modais (`Esc` para fechar), abas BNCC, destaque automático do menu (`IntersectionObserver`), cópia para área de transferência, pré-carregamento em segundo plano e fallback automático de imagens/ícones SVG. |
| **Tailwind CSS** | CDN (`cdn.tailwindcss.com`) | Layout responsivo, espaçamentos e paleta institucional (`escola`). |
| **Google Fonts** | `Inter` (pesos 400 a 900) | Tipografia principal da interface. |
| **GitHub Pages** | Branch principal (`/(root)`) | Hospedagem estática e publicação contínua. |

---

## Estrutura de Pastas e Arquivos

```text
/
├── index.html
├── robots.txt
├── assets/
│   ├── css/
│   │   └── estilos.css
│   └── js/
│       └── script.js
└── Imagens/
    ├── Icones/                                      (arquivos .png)
    ├── Logo/
    │   └── logo31demarco.png
    ├── EquipeDiretiva/
    │   └── equipediretiva.jpg
    ├── Infraestrutura/
    │   ├── biblioteca.jpg
    │   ├── labciencias.jpg
    │   └── labinforob.jpg
    ├── Trofeus/
    │   ├── trofeu1.png
    │   ├── trofeu2.png
    │   ├── trofeu3.png
    │   └── trofeu4.png
    ├── AtividadesEstudantis/                        (17 imagens .jpg/.jpeg)
    ├── AtividadesExtraCurriculares/                 (8 imagens .jpg/.jpeg)
    └── ImagensCapas/
        ├── AEE/
        │   └── aee.jpg
        ├── EDEJA/
        │   ├── edeja.jpg
        │   └── edejadetalhamento.jpg
        ├── EDFUND1/
        │   ├── edfund1.jpg
        │   └── edfund1detalhamento.jpg
        ├── EDFUND2/
        │   ├── edfund2.jpg
        │   └── edfund2detalhamento.jpg
        └── EDINFANTIL/
            ├── edinfantil.jpg
            └── edinfantildetalhamento.jpg
```

### Função de Cada Diretório

| Caminho | Tipo | Finalidade |
| :--- | :--- | :--- |
| `index.html` | Arquivo | Documento principal contendo todo o HTML, estrutura da plataforma e meta tag de controle de indexação. |
| `robots.txt` | Arquivo | Diretivas para mecanismos de busca bloqueando o rastreamento do site e da pasta `Imagens/`. |
| `assets/css/estilos.css` | Folha de estilo | Regras visuais complementares ao Tailwind CSS. |
| `assets/js/script.js` | Script | Lógica interativa do site (unidades, galerias, modais, abas, FAQ, acessibilidade e fallbacks). |
| `Imagens/Icones/` | Pasta | Ícones em formato `.png` usados em botões, cards, listas, modais de ensino e contatos. |
| `Imagens/Logo/` | Pasta | Logotipo oficial da escola (cabeçalho, seção de contato e favicon). |
| `Imagens/EquipeDiretiva/` | Pasta | Banner principal da equipe diretiva exibido na abertura do site. |
| `Imagens/Infraestrutura/` | Pasta | Imagens de banner dos laboratórios e da biblioteca. |
| `Imagens/Trofeus/` | Pasta | Imagens PNG exibidas no modal da Galeria de Troféus. |
| `Imagens/AtividadesEstudantis/` | Pasta | Sequência de 17 fotos das atividades dos alunos (galeria principal). |
| `Imagens/AtividadesExtraCurriculares/` | Pasta | Registros de oficinas e categorias extracurriculares (esportes, artes, dança e Arduino). |
| `Imagens/ImagensCapas/` | Pasta | Capas dos cards e banners de detalhamento dos modais das modalidades de ensino e do AEE (`EDINFANTIL`, `EDFUND1`, `EDFUND2`, `EDEJA` e `AEE`). |

---

## Inventário de Imagens

> [!TIP]
> As extensões abaixo (`.jpg`, `.jpeg`, `.png`) refletem os tipos exibidos no Explorador de Arquivos (`Arquivo JPG`, `Arquivo JPEG`, `Arquivo PNG`) e foram validadas com os caminhos declarados no `index.html` e no `assets/js/script.js`.

### Infraestrutura (`Imagens/Infraestrutura/`)

| Arquivo | Formato | Tamanho | Modificação | Uso no Site |
| :--- | :---: | :---: | :---: | :--- |
| `labciencias.jpg` | JPG | 32,8 KB | 04/12/2026 | Card Laboratório de Ciências |
| `labinforob.jpg` | JPG | 72,2 KB | 30/11/2026 | Card Laboratório de Informática e Robótica |
| `biblioteca.jpg` | JPG | 62,4 KB | 22/11/2026 | Card Biblioteca (+800 Livros) |

### Troféus (`Imagens/Trofeus/`)

| Arquivo | Formato | Tamanho | Modificação | Título no Modal (`trophies`) |
| :--- | :---: | :---: | :---: | :--- |
| `trofeu1.png` | PNG | 212 KB | 23/11/2026 | I Festival Arapiraca em Movimento — Atletismo |
| `trofeu2.png` | PNG | 169 KB | 23/11/2026 | Taça Destaque Estudantil e Excelência Escolar |
| `trofeu3.png` | PNG | 196 KB | 23/11/2026 | XXI Jogos Escolares de Arapiraca — Tênis de Mesa |
| `trofeu4.png` | PNG | 189 KB | 23/11/2026 | Troféu Mérito Esportivo e Integração Escolar |

### Atividades Extracurriculares (`Imagens/AtividadesExtraCurriculares/`)

| Arquivo | Formato | Tamanho | Modificação | Categoria (`extraSlides`) |
| :--- | :---: | :---: | :---: | :--- |
| `gincana-dia-do-estudante.jpg` | JPG | 105 KB | 30/11/2026 | Esportes e Jogos Escolares |
| `consciencia-negra-percussao.jpg` | JPG | 89,8 KB | 30/11/2026 | Artes e Música |
| `consciencia-negra-danca.jpg` | JPG | 64,8 KB | 30/11/2026 | Dança e Cultura Popular |
| `comemoracao-dia-da-bandeira.jpg` | JPG | 83,9 KB | 30/11/2026 | Dança e Cultura Popular |
| `montagem-circuitos-prototipo-robo.jpeg` | JPEG | 111 KB | 04/12/2026 | Eletrônica e Arduino |
| `oficina-logica-programacao.jpeg` | JPEG | 88,3 KB | 30/11/2026 | Eletrônica e Arduino |
| `programacao-arduino-ide-leds.jpeg` | JPEG | 89,8 KB | 12/10/2026 | Eletrônica e Arduino |
| `kits-robotica-componentes.jpeg` | JPEG | 63,3 KB | 12/10/2026 | Eletrônica e Arduino |

### Capas, Logo e Equipe Diretiva *(extraídos do `index.html` e `assets/js/script.js`)*

| Pasta | Arquivo | Uso no Site |
| :--- | :--- | :--- |
| `Imagens/Logo/` | `logo31demarco.png` | Favicon, cabeçalho e seção Meios de Comunicação |
| `Imagens/EquipeDiretiva/` | `equipediretiva.jpg` | Banner principal da seção `#inicio` |
| `Imagens/ImagensCapas/EDINFANTIL/` | `edinfantil.jpg` | Capa do card Educação Infantil 1 e 2 |
| `Imagens/ImagensCapas/EDINFANTIL/` | `edinfantildetalhamento.jpg` | Banner do modal Educação Infantil 1 e 2 (`modalitiesData.infantil`) |
| `Imagens/ImagensCapas/EDFUND1/` | `edfund1.jpg` | Capa do card Ensino Fundamental I |
| `Imagens/ImagensCapas/EDFUND1/` | `edfund1detalhamento.jpg` | Banner do modal Ensino Fundamental I (`modalitiesData.fund1`) |
| `Imagens/ImagensCapas/EDFUND2/` | `edfund2.jpg` | Capa do card Ensino Fundamental II |
| `Imagens/ImagensCapas/EDFUND2/` | `edfund2detalhamento.jpg` | Banner do modal Ensino Fundamental II (`modalitiesData.fund2`) |
| `Imagens/ImagensCapas/EDEJA/` | `edeja.jpg` | Capa do card EJA |
| `Imagens/ImagensCapas/EDEJA/` | `edejadetalhamento.jpg` | Banner do modal EJA (`modalitiesData.eja`) |
| `Imagens/ImagensCapas/AEE/` | `aee.jpg` | Imagem principal da seção Atendimento Especializado (AEE) |

<details>
<summary><strong>Atividades Estudantis — Listar todos os 17 arquivos (<code>Imagens/AtividadesEstudantis/</code>)</strong></summary>

<br>

| # | Arquivo | Formato | Tamanho | Modificação |
| :---: | :--- | :---: | :---: | :---: |
| 1 | `montagem-circuitos-prototipo-robo.jpeg` | JPEG | 111 KB | 04/12/2026 |
| 2 | `oficina-colaborativa-simulacao-arduino.jpeg` | JPEG | 161 KB | 30/11/2026 |
| 3 | `aulas-coordenacao-motora.jpeg` | JPEG | 117 KB | 30/11/2026 |
| 4 | `aulas-dinamicas-kahoot.jpeg` | JPEG | 142 KB | 30/11/2026 |
| 5 | `aulas-digitacao.jpeg` | JPEG | 130 KB | 30/11/2026 |
| 6 | `aula-sobre-microscopio.jpeg` | JPEG | 149 KB | 30/11/2026 |
| 7 | `ato-civico-dia-da-bandeira.jpg` | JPG | 303 KB | 30/11/2026 |
| 8 | `momento-caee.jpg` | JPG | 181 KB | 30/11/2026 |
| 9 | `reuniao-interdisciplinar-melhoria-continua.jpeg` | JPEG | 148 KB | 30/11/2026 |
| 10 | `oficina-robotica-circuitos.jpeg` | JPEG | 269 KB | 30/11/2026 |
| 11 | `conselho-escolar.jpg` | JPG | 172 KB | 30/11/2026 |
| 12 | `momentos-acolhimento-inclusao-1.jpg` | JPG | 181 KB | 30/11/2026 |
| 13 | `plantao-pedagogico.jpg` | JPG | 141 KB | 30/11/2026 |
| 14 | `aulao-manda-bem-9ano.jpg` | JPG | 92,9 KB | 30/11/2026 |
| 15 | `momentos-acolhimento-inclusao-2.jpg` | JPG | 138 KB | 30/11/2026 |
| 16 | `aulas-programacao-blocos-codeorg.jpeg` | JPEG | 109 KB | 22/11/2026 |
| 17 | `programacao-setas-anos-iniciais.jpeg` | JPEG | 158 KB | 22/11/2026 |

</details>

<details>
<summary><strong>Ícones PNG referenciados no <code>index.html</code> e <code>assets/js/script.js</code> (<code>Imagens/Icones/</code>)</strong></summary>

<br>

| Categoria | Arquivos `.png` referenciados |
| :--- | :--- |
| **Institucional e Ensino** | `institucional-escola.png`, `premiacoes-trofeu-medalha.png`, `gremio-estudantil.png`, `ensino-educacao-infantil.png`, `ensino-fundamental-1.png`, `ensino-fundamental-2.png`, `ensino-eja-jovens-adultos.png` |
| **Modais de Ensino (`script.js`)** | `infantil-educar-cuidar.png`, `infantil-brincadeiras.png`, `infantil-contacao-historias.png`, `infantil-formas-blocos.png`, `raciocinio-logico.png`, `informatica-computador.png`, `socioemocional.png`, `eja-empregabilidade.png`, `eja-acolhimento.png`, `eja-otimizacao-tempo.png` |
| **AEE (Inclusão)** | `ee-acolhimento-inclusao.png`, `aee-cuidadores-apoio.png`, `aee-material-adaptado.png`, `aee-acessibilidade.png` |
| **Estrutura e Oficinas** | `estrutura-robotica.png`, `estrutura-ciencias.png`, `estrutura-biblioteca.png`, `extra-esportes.png`, `extra-artes-musica.png`, `extra-danca-cultura.png`, `circuito.png` |
| **Localização e Utilidade** | `endereco-pino-mapa.png`, `endereco-rua-busca.png`, `endereco-cep.png`, `endereco-referencia.png`, `mapa-localizacao.png`, `icone-check-lista.png`, `arquivo.png` |
| **Contato e Redes Sociais** | `contato-secretaria.png`, `contato-coordenacao.png`, `contato-telefone.png`, `contato-horario.png`, `social-whatsap.png`, `social-instagram.png` |

> Nota: a pasta `Imagens/Icones/` contém apenas arquivos `.png`. Mantenha a grafia exata de `social-whatsap.png` (com um único `p`), conforme referenciado no `index.html`. Caso algum ícone falhe ao carregar, `handleIconFallback` substitui automaticamente por um ícone SVG embutido (`SVG_ICONS`).

</details>

---

## Guia de Manutenção

> [!TIP]
> Para localizar rapidamente qualquer trecho no VS Code ou no editor web do GitHub, pressione **`Ctrl + F`** e busque pelos identificadores (`id="..."`), objetos (`unitsData`, `modalitiesData`) ou valores atuais listados nas tabelas abaixo.

> [!IMPORTANT]
> Os **endereços, ponto de referência e links do Google Maps** são controlados em conjunto pelo **`index.html`** e pelo objeto **`unitsData`** em **`assets/js/script.js`**. Já os **telefones** e o **e-mail institucional** ficam apenas no **`index.html`** (as funções de cópia no `script.js` leem os valores dinamicamente da página).

---

### 1. Endereço, Ponto de Referência e Link do Google Maps (Sede e Anexo)

Caso o **Anexo da Escola 31 de Março (Ed. Infantil 1 e 2)** ou a **Sede Principal** passem por mudança de local ou alteração no ponto de referência, atualize todos os pontos mapeados abaixo.

#### Dados Atuais

| Unidade | Endereço Atual | Campo Complementar Exibido | Texto de Cópia (`copyAddress`) | Link do Google Maps |
| :--- | :--- | :--- | :--- | :--- |
| **Sede Principal (Fund. 1, 2 e EJA)** | Rua Brasília, nº 455 — Brasília, Arapiraca - AL, CEP `57313-130` | **Ponto de referência:** `Antigo Auto Posto Bananeira` | `Rua Brasília, 455 - Brasília, Arapiraca - AL, 57313-130` | `https://maps.app.goo.gl/93f4f5LR5EqnaCz46` |
| **Anexo (Ed. Infantil 1 e 2)** | R. Bela Vista, 451 — Brasília, Arapiraca – AL, CEP `57313-180` | **Modalidades atendidas:** `Educação Infantil 1 e 2 (4 e 5 anos)` | `Rua Bela Vista, 451 - Brasília, Arapiraca - AL, 57313-180` | `https://maps.app.goo.gl/wEMswdiZuTFbxRam6` |

#### Mapa de Pontos de Alteração

| Arquivo | Seção / Identificador | O que Alterar |
| :--- | :--- | :--- |
| `index.html` | `id="aviso-unidades"` | Texto do endereço do Anexo e/ou da Sede Principal no aviso superior. |
| `index.html` | `id="contato"` (`addr-*` e `map-card-title`) | Nome da unidade, rua, bairro/cidade, CEP, **ponto de referência** (`id="addr-ref"`) e acessibilidade da Sede (exibida inicialmente). |
| `index.html` | `id="btn-open-maps"` | Atributo `href` com o novo link do Google Maps da Sede Principal. |
| `index.html` | `id="duvidas"` (Pergunta 1) | Endereço citado na resposta sobre locais de aula da Ed. Infantil, Fundamental e EJA. |
| `assets/js/script.js` | `unitsData.sede` e `unitsData.anexo` | Propriedades `name`, `streetLabel`, `street`, `district`, `cep`, `extraLabel`, `ref`, `access`, `copyAddress`, `cardTitle` e `mapLink`. |
| `assets/js/script.js` | `modalitiesData.infantil.desc` | Endereço do Anexo citado no texto descritivo do modal da Educação Infantil (`R. Bela Vista, 451`). |

#### Passo a Passo

1. **Obter o novo link do Google Maps:**
   - Acesse o Google Maps, pesquise o endereço atualizado da unidade e clique em **Compartilhar** -> **Copiar link** (ex.: `https://maps.app.goo.gl/...`).

2. **Atualizar o aviso inicial no `index.html`:**
   - Pesquise por `id="aviso-unidades"` e edite o texto correspondente:
     ```html
     <!-- Anexo (Ed. Infantil 1 e 2) -->
     <strong class="block text-escola-navy font-extrabold">Anexo Escola 31 de Março — Antigo João Paulo II (Ed. Infantil 1 e 2)</strong>
     <span class="text-slate-700 text-xs sm:text-sm">R. Bela Vista, 451 – Brasília, Arapiraca – AL, CEP 57313-180.</span>

     <!-- Sede Principal (Fund. 1, Fund. 2 e EJA) -->
     <strong class="block text-escola-navy font-extrabold">Sede Principal (Fund. 1, Fund. 2 e EJA)</strong>
     <span class="text-slate-700 text-xs sm:text-sm">Rua Brasília, nº 455 — Bairro Brasília, Arapiraca - AL, CEP 57313-130.</span>
     ```

3. **Atualizar a seção "Nosso Endereço" no `index.html` (`id="contato"`):**
   - Preserve todos os atributos `id` e substitua apenas os valores internos quando a **Sede Principal** ou o **ponto de referência** mudar:

   | Identificador (`id`) | Campo correspondente |
   | :--- | :--- |
   | `addr-name` | Nome oficial da unidade |
   | `addr-street` | Rua e número *(ajuste `addr-street-label` caso deixe de ser `Rua:`)* |
   | `addr-district` | Bairro e cidade/UF |
   | `addr-cep` | CEP |
   | `addr-ref` | Ponto de referência *(atual: `Antigo Auto Posto Bananeira`)* |
   | `addr-access` | Informação de acessibilidade |
   | `map-card-title` | Título do cartão lateral de rota |

   - Atualize o botão **Acessar Maps** (`id="btn-open-maps"`):
     ```html
     <a
       id="btn-open-maps"
       href="COLE_AQUI_O_NOVO_LINK_DO_GOOGLE_MAPS"
       target="_blank"
       rel="noopener noreferrer"
       ...
     >
     ```

4. **Atualizar a resposta nas Dúvidas Frequentes (`index.html`):**
   - Pesquise por `1. Onde funcionam as turmas da Educação Infantil e do Ensino Fundamental?` dentro de `id="duvidas"` e corrija o endereço descrito no texto.

5. **Atualizar os dados dinâmicos em `assets/js/script.js`:**
   - Localize o objeto `const unitsData = { ... }` e edite os blocos `sede` e/ou `anexo`:
     ```js
     sede: {
       ...
       street: 'Brasília, nº 455',
       district: 'Brasília — Arapiraca - AL',
       cep: '57313-130',
       ref: 'Antigo Auto Posto Bananeira',
       copyAddress: 'Rua Brasília, 455 - Brasília, Arapiraca - AL, 57313-130',
       mapLink: '[https://maps.app.goo.gl/93f4f5LR5EqnaCz46](https://maps.app.goo.gl/93f4f5LR5EqnaCz46)'
     },
     anexo: {
       ...
       street: 'R. Bela Vista, 451',
       district: 'Brasília, Arapiraca – AL',
       cep: '57313-180',
       ref: 'Educação Infantil 1 e 2 (4 e 5 anos)',
       copyAddress: 'Rua Bela Vista, 451 - Brasília, Arapiraca - AL, 57313-180',
       mapLink: '[https://maps.app.goo.gl/wEMswdiZuTFbxRam6](https://maps.app.goo.gl/wEMswdiZuTFbxRam6)'
     }
     ```
   - Caso o endereço do **Anexo** mude, pesquise também por `R. Bela Vista, 451` em `modalitiesData.infantil.desc` no `assets/js/script.js` e atualize a menção no texto do modal.

> [!NOTE]
> Ao carregar a página, a seção `#contato` exibe inicialmente o HTML estático da Sede; ao alternar entre **Anexo** e **Sede Principal**, `switchUnit()` sobrescreve os campos usando `unitsData`. Por isso, mantenha o campo **`id="addr-ref"`** no `index.html` igual a **`unitsData.sede.ref`** (`Antigo Auto Posto Bananeira`) no `script.js`.

#### Checklist de Validação

- [ ] Ao abrir a página (sem clicar nas abas), o endereço e o ponto de referência da Sede já aparecem atualizados.
- [ ] Alternar entre os botões **Sede Principal** e **Anexo** exibe os dados corretos em ambas as unidades.
- [ ] Clicar em **COPIAR ENDEREÇO** copia o texto atualizado de `copyAddress` em ambas as unidades.
- [ ] Clicar em **ACESSAR MAPS** abre a rota correta em ambas as unidades.
- [ ] O aviso superior (`#aviso-unidades`), o modal da Educação Infantil (`modalitiesData.infantil`) e a Pergunta 1 do FAQ refletem os mesmos dados.

---

### 2. Telefones da Secretaria e Coordenação

Quando houver troca de responsável ou alteração de número na seção **Meios de Comunicação** (`id="meios-comunicacao"`), atualize **o link de ligação (`tel:`)**, **o número exibido (utilizado pelo botão Copiar)** e **o link direto do WhatsApp (`wa.me`)** no `index.html`.

#### Referência Atual (`index.html`)

| Setor | `id` do texto (lido pelo botão Copiar) | Número Visível | Link de Ligação (`tel:`) | Link do WhatsApp (`wa.me`) |
| :--- | :--- | :--- | :--- | :--- |
| **Secretaria** | `phone-text-secretaria` | `(82) 9 8733-1869` | `tel:+5582987331869` | `https://wa.me/+5582987331869` |
| **Coordenação** | `phone-text-coordenacao` | `(82) 9 9660-2772` | `tel:+5582996602772` | `https://wa.me/+5582996602772` |

#### Padrão de Formatação

| Local | Formato Obrigatório | Exemplo |
| :--- | :--- | :--- |
| **Links `tel:` e `https://wa.me/`** | `+55` + DDD + dígitos, sem espaços, parênteses ou hífens | `+5582999990000` |
| **Texto visível / Botão Copiar** | Formato legível com DDD e espaçamento | `(82) 9 9999-0000` |

#### Passo a Passo — Secretaria

1. No `index.html`, localize `id="meios-comunicacao"` e o bloco **`SECRETARIA`**.
2. Altere o `href` de ligação (`data-phone-link="secretaria"`) e o texto dentro de `id="phone-text-secretaria"`:
   ```html
   <a href="tel:+55829NOVONUMERO" data-phone-link="secretaria" ...>
     <img src="Imagens/Icones/contato-telefone.png" alt="Telefone" ... />
     <span id="phone-text-secretaria">(82) 9 XXXX-XXXX</span>
   </a>
   ```
3. Atualize o `href` do botão **Conversar no Whatsapp** (`id="link-whatsapp-secretaria"`):
   ```html
   <a
     id="link-whatsapp-secretaria"
     href="[https://wa.me/+55829NOVONUMERO](https://wa.me/+55829NOVONUMERO)"
     target="_blank"
     rel="noopener noreferrer"
     data-official-link="whatsapp-secretaria"
     ...
   >
   ```

> [!WARNING]
> **Não altere** os atributos `id="phone-text-secretaria"` nem `onclick="copyContactPhone('phone-text-secretaria', 'Secretaria', this)"` do botão **Copiar** — o `assets/js/script.js` lê o número diretamente desse `id` (nenhum telefone é fixado no JavaScript).

#### Passo a Passo — Coordenação

1. Ainda em `id="meios-comunicacao"`, localize o bloco **`COORDENAÇÃO`**.
2. Altere o `href` de ligação (`data-phone-link="coordenacao"`) e o texto dentro de `id="phone-text-coordenacao"`:
   ```html
   <a href="tel:+55829NOVONUMERO" data-phone-link="coordenacao" ...>
     <img src="Imagens/Icones/contato-telefone.png" alt="Telefone" ... />
     <span id="phone-text-coordenacao">(82) 9 XXXX-XXXX</span>
   </a>
   ```
3. Atualize o `href` do botão **Conversar no Whatsapp** (`id="link-whatsapp-coordenacao"`):
   ```html
   <a
     id="link-whatsapp-coordenacao"
     href="[https://wa.me/+55829NOVONUMERO](https://wa.me/+55829NOVONUMERO)"
     target="_blank"
     rel="noopener noreferrer"
     data-official-link="whatsapp-coordenacao"
     ...
   >
   ```

> [!WARNING]
> **Não altere** os atributos `id="phone-text-coordenacao"` nem `onclick="copyContactPhone('phone-text-coordenacao', 'Coordenação', this)"` do botão **Copiar**.

#### Checklist de Validação

- [ ] Clicar no telefone aciona o discador com o número atualizado.
- [ ] Clicar em **Copiar** exibe `Copiado ✓` e cola o novo número corretamente.
- [ ] Clicar em **Conversar no Whatsapp** abre a conversa do novo contato da Secretaria/Coordenação.

---

### 3. E-mail Institucional

O e-mail institucional atual (`esc.31demarco@educacao.arapiraca.al.gov.br`) aparece em **6 ocorrências** no `index.html`, concentradas na seção **Dúvidas Frequentes** (`id="duvidas"`). Ele **não** está armazenado no `assets/js/script.js`.

#### Mapeamento das Ocorrências (`index.html`)

| Pergunta no FAQ | Trechos que contêm o e-mail | Ocorrências |
| :--- | :--- | :---: |
| **5.** *Como solicitar Declarações...* | `href="mailto:..."`, texto visível do link e `copyTextValue('...', ...)` | 3 |
| **6.** *Qual é o prazo para solicitação e entrega do Histórico Escolar?* | `href="mailto:..."`, texto visível do link e `copyTextValue('...', ...)` | 3 |

#### Passo a Passo

1. Abra o arquivo `index.html` e pressione **`Ctrl + H`** (Localizar e Substituir).
2. Preencha os campos:
   - **Localizar:** `esc.31demarco@educacao.arapiraca.al.gov.br`
   - **Substituir:** *novo e-mail institucional da escola*
3. Confirme a substituição das **6 ocorrências** (atualiza simultaneamente o link `mailto:`, o texto exibido e o valor passado ao botão **Copiar E-mail**):
   ```html
   <a href="mailto:NOVO_EMAIL_DA_ESCOLA">NOVO_EMAIL_DA_ESCOLA</a>
   <button onclick="copyTextValue('NOVO_EMAIL_DA_ESCOLA', 'E-mail institucional copiado!')">
     Copiar E-mail
   </button>
   ```
4. Teste os links `mailto:` e os dois botões **Copiar E-mail** nas perguntas 5 e 6 do FAQ.

---

## Regras de Manutenção de Imagens e GitHub Pages

O GitHub Pages roda em ambiente Linux, que diferencia **maiúsculas de minúsculas (*case-sensitive*)** e **acentos**.

| Regra | Orientação Prática |
| :--- | :--- |
| **Nomes e capitalização** | Mantenha exatamente o nome das pastas (`Imagens/Icones/`, `Imagens/Trofeus/`, `Imagens/ImagensCapas/` etc.). |
| **Extensões exatas** | Ao substituir uma imagem, preserve o nome e a extensão original (`.jpg`, `.jpeg` ou `.png`) ou atualize os caminhos no `index.html` e no `assets/js/script.js`. |
| **Ícones** | Os arquivos de `Imagens/Icones/` devem ser mantidos em formato `.png`. |
| **Fallback automático (`script.js`)** | A função `getAltMediaPaths` tenta automaticamente alternativas (`.jpg` ↔ `.jpeg`, `Trofeús/` -> `Trofeus/` e `gremio-estudantil.png` -> `.png.png`). Em último caso, `handleIconFallback` renderiza um ícone SVG (`SVG_ICONS`) e `handlePhotoFallback` exibe um banner institucional em SVG. |
| **Desempenho** | Priorize imagens comprimidas para manter o carregamento leve em dispositivos móveis. O `script.js` realiza pré-carregamento em segundo plano (`scheduleBackgroundPreload`), respeitando o modo de economia de dados (`saveData`). |

> [!WARNING]
> **Divergência detectada — Pasta `Trofeus` x `Trofeús`:**
> No repositório/Windows, o diretório se chama **`Imagens/Trofeus/`** (sem acento), mas o array `trophies` no `assets/js/script.js` (e eventuais `src` no `index.html`) ainda aponta para **`Imagens/Trofeús/`** (com acento em `ú`). Embora `getAltMediaPaths` faça o fallback automático para `Trofeus/`, corrigir diretamente para `Imagens/Trofeus/` no `index.html` e no `assets/js/script.js` elimina requisições `404` desnecessárias no GitHub Pages.

> [!NOTE]
> **Arquivo com o mesmo nome em duas pastas:** `montagem-circuitos-prototipo-robo.jpeg` (111 KB) existe simultaneamente em `Imagens/AtividadesEstudantis/` e `Imagens/AtividadesExtraCurriculares/`. Ao atualizar essa foto em apenas uma das pastas, confirme se a outra também deve ser alterada.

---

## Controle de Indexação (robots.txt e noindex)

O projeto inclui diretivas para orientar mecanismos de busca (como Google e Bing) a não listarem a página nem as imagens nos resultados públicos de pesquisa.

| Recurso | Localização | Regra Aplicada |
| :--- | :--- | :--- |
| **`robots.txt`** | Raiz do repositório (`/robots.txt`) | `User-agent: *`, `Disallow: /` e `Disallow: /Imagens/` |
| **Meta tag `robots`** | `<head>` do `index.html` | `<meta name="robots" content="noindex, noimageindex" />` |

> [!NOTE]
> **Limitações técnicas:** `robots.txt` e `noindex, noimageindex` funcionam apenas como diretivas para buscadores que respeitam padrões da web. Eles **não bloqueiam o acesso humano direto** pelo link, **não impedem scrapers mal-intencionados** de baixar imagens e **não ocultam arquivos** em repositórios públicos do GitHub. Se o site for hospedado em subpasta do GitHub Pages (`usuario.github.io/repositorio/`), apenas a meta tag no `index.html` é considerada pelos buscadores.

---

## Execução Local e Publicação

### Executar Localmente

| Método | Como Fazer |
| :--- | :--- |
| **Simples (Navegador)** | Abra o arquivo `index.html` diretamente no navegador (Chrome, Edge ou Firefox). |
| **Recomendado (VS Code)** | Abra a pasta do projeto no VS Code e execute com a extensão **Live Server** (`Go Live`). |

### Configurar GitHub Pages *(apenas na primeira publicação)*

1. No repositório do GitHub, acesse **Settings** -> **Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch principal (ex.: `main`) e a pasta **`/ (root)`**.
4. Clique em **Save** e aguarde a geração do link público.

### Enviar Atualizações

| Método | Passos |
| :--- | :--- |
| **GitHub Web (navegador)** | Abra `index.html` ou `assets/js/script.js` -> clique em **Edit this file** -> realize a alteração -> clique em **Commit changes...** descrevendo o ajuste. |
| **Git (terminal)** | Execute os comandos abaixo na raiz do repositório: |

```bash
git status
git add .
git commit -m "Atualiza informacoes de contato e endereco"
git push
```

> [!TIP]
> Após enviar o commit, o GitHub Pages republica o site automaticamente em poucos minutos. Caso a página continue exibindo a versão anterior, pressione **`Ctrl + F5`** para recarregar sem cache.

---

## Informações Institucionais

| Campo | Registro |
| :--- | :--- |
| **Escola** | Escola Municipal 31 de Março |
| **Código INEP** | `27017311` |
| **Localidade** | Arapiraca - AL |
| **Ano no Rodapé** | © 2026 Escola Municipal 31 de Março — Todos os direitos reservados. |
