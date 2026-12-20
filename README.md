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
> Este documento também funciona como **manual de manutenção** para futuras alterações de **endereço físico e link do Google Maps** (Sede e Anexo), **telefones da Secretaria e Coordenação** (número exibido, botão copiar e WhatsApp) e **e-mail institucional**.

---

## Índice

1. [Sobre o Projeto](#sobre-o-projeto)
2. [Tecnologias Utilizadas](#tecnologias-utilizadas)
3. [Estrutura de Pastas e Arquivos](#estrutura-de-pastas-e-arquivos)
4. [Inventário de Imagens](#inventário-de-imagens)
5. [Guia de Manutenção](#guia-de-manutenção)
   - [1. Endereço e Link do Google Maps (Sede e Anexo)](#1-endereço-e-link-do-google-maps-sede-e-anexo)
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
| `#a11y-bar` | Barra de Acessibilidade | Atalho para o conteúdo principal e ajuste de tamanho da fonte (`A-`, `A`, `A+`). |
| `#inicio` / `#aviso-unidades` | Início e Aviso de Unidades | Banner da equipe diretiva e aviso diferenciando Sede Principal e Anexo (Ed. Infantil). |
| `#acesso-rapido` | Acesso Rápido | Cartões de navegação direta para as principais áreas da página. |
| `#sobre` | Sobre a Escola | História, abrangência de ensino, resumo da estrutura, IDEB e Grêmio Estudantil. |
| `#galeria-fotos` | Galeria de Fotos | Carrossel interativo com 17 registros de vivências estudantis e laboratórios. |
| `#premiacoes` | Indicadores e Premiações | Acesso ao IDEB (QEdu), modal da Galeria de Troféus (4 conquistas) e atividades extracurriculares. |
| `#ensino` | Modalidades de Ensino e BNCC | Cards com modais detalhados (Infantil, Fund. I, Fund. II e EJA) e abas da BNCC Geral e da Computação. |
| `#aee` | Atendimento Especializado (AEE) | Profissionais de apoio, material didático adaptado e acessibilidade arquitetônica. |
| `#estrutura` | Nossa Estrutura em Números | Indicadores (**20 computadores**, **12 kits de robótica**, **+800 livros**) e cards dos ambientes. |
| `#extracurricular` | Atividades Extracurriculares | Vitrine interativa: Esportes, Artes e Música, Dança e Cultura Popular, Eletrônica e Arduino. |
| `#contato` | Nosso Endereço | Seletor entre Sede Principal e Anexo, botão de copiar endereço e rota no Google Maps. |
| `#meios-comunicacao` | Meios de Comunicação | Cartões da **Secretaria** e **Coordenação** (ligação `tel:`, botão **Copiar** e link WhatsApp). |
| `#duvidas` | Dúvidas Frequentes (FAQ) | 7 perguntas sobre locais de aula, turnos, AEE, laboratórios, declarações, histórico e INEP. |

---

## Tecnologias Utilizadas

| Tecnologia | Arquivo / Origem | Função no Projeto |
| :--- | :--- | :--- |
| **HTML5** | `index.html` | Estrutura semântica, atributos ARIA, seções, FAQ e modais. |
| **CSS3** | `assets/css/estilos.css` (11,0 KB) | Estilos personalizados, animações, bordas e ajustes visuais. |
| **JavaScript** | `assets/js/script.js` (55,2 KB) | Alternância de unidades, galeria, carrosséis, modais, abas e funções de cópia. |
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
        │   └── edeja.jpg
        ├── EDFUND1/
        │   ├── edfund1.jpg
        │   └── edfund1detalhamento.jpg
        ├── EDFUND2/
        │   └── edfund2.jpg
        └── EDINFANTIL/
            └── edinfantil.jpg
```

### Função de Cada Diretório

| Caminho | Tipo | Finalidade |
| :--- | :--- | :--- |
| `index.html` | Arquivo | Documento principal contendo todo o HTML, estrutura da plataforma e meta tag de controle de indexação. |
| `robots.txt` | Arquivo | Diretivas para mecanismos de busca bloqueando o rastreamento do site e da pasta `Imagens/`. |
| `assets/css/estilos.css` | Folha de estilo | Regras visuais complementares ao Tailwind CSS. |
| `assets/js/script.js` | Script | Lógica interativa do site (unidades, contatos, galerias, modais e FAQ). |
| `Imagens/Icones/` | Pasta | Ícones em formato `.png` usados em botões, cards, listas e contatos. |
| `Imagens/Logo/` | Pasta | Logotipo oficial da escola (cabeçalho, seção de contato e favicon). |
| `Imagens/EquipeDiretiva/` | Pasta | Banner principal da equipe diretiva exibido na abertura do site. |
| `Imagens/Infraestrutura/` | Pasta | Imagens de banner dos laboratórios e da biblioteca. |
| `Imagens/Trofeus/` | Pasta | Imagens PNG exibidas no modal da Galeria de Troféus. |
| `Imagens/AtividadesEstudantis/` | Pasta | Sequência de 17 fotos das atividades dos alunos (galeria principal). |
| `Imagens/AtividadesExtraCurriculares/` | Pasta | Registros de oficinas e categorias extracurriculares (esportes, artes, dança e Arduino). |
| `Imagens/ImagensCapas/` | Pasta | Capas das modalidades de ensino e do AEE (`EDINFANTIL`, `EDFUND1`, `EDFUND2`, `EDEJA` e `AEE`). |

---

## Inventário de Imagens

> [!TIP]
> As extensões abaixo (`.jpg`, `.jpeg`, `.png`) refletem os tipos exibidos no Explorador de Arquivos (`Arquivo JPG`, `Arquivo JPEG`, `Arquivo PNG`) e foram validadas com os caminhos declarados no `index.html`.

### Infraestrutura (`Imagens/Infraestrutura/`)

| Arquivo | Formato | Tamanho | Modificação | Uso no Site |
| :--- | :---: | :---: | :---: | :--- |
| `labciencias.jpg` | JPG | 32,8 KB | 04/12/2026 | Card Laboratório de Ciências |
| `labinforob.jpg` | JPG | 72,2 KB | 30/11/2026 | Card Laboratório de Informática e Robótica |
| `biblioteca.jpg` | JPG | 62,4 KB | 22/11/2026 | Card Biblioteca (+800 Livros) |

### Troféus (`Imagens/Trofeus/`)

| Arquivo | Formato | Tamanho | Modificação | Observação |
| :--- | :---: | :---: | :---: | :--- |
| `trofeu1.png` | PNG | 212 KB | 23/11/2026 | Troféu 1 em destaque no modal |
| `trofeu2.png` | PNG | 169 KB | 23/11/2026 | Troféu 2 do carrossel |
| `trofeu3.png` | PNG | 196 KB | 23/11/2026 | Troféu 3 do carrossel |
| `trofeu4.png` | PNG | 189 KB | 23/11/2026 | Troféu 4 do carrossel |

### Atividades Extracurriculares (`Imagens/AtividadesExtraCurriculares/`)

| Arquivo | Formato | Tamanho | Modificação |
| :--- | :---: | :---: | :---: |
| `montagem-circuitos-prototipo-robo.jpeg` | JPEG | 111 KB | 04/12/2026 |
| `oficina-logica-programacao.jpeg` | JPEG | 88,3 KB | 30/11/2026 |
| `comemoracao-dia-da-bandeira.jpg` | JPG | 83,9 KB | 30/11/2026 |
| `consciencia-negra-danca.jpg` | JPG | 64,8 KB | 30/11/2026 |
| `consciencia-negra-percussao.jpg` | JPG | 89,8 KB | 30/11/2026 |
| `gincana-dia-do-estudante.jpg` | JPG | 105 KB | 30/11/2026 |
| `kits-robotica-componentes.jpeg` | JPEG | 63,3 KB | 12/10/2026 |
| `programacao-arduino-ide-leds.jpeg` | JPEG | 89,8 KB | 12/10/2026 |

### Capas, Logo e Equipe Diretiva *(caminhos extraídos do `index.html`)*

| Pasta | Arquivo | Uso no Site |
| :--- | :--- | :--- |
| `Imagens/Logo/` | `logo31demarco.png` | Favicon, cabeçalho e seção Meios de Comunicação |
| `Imagens/EquipeDiretiva/` | `equipediretiva.jpg` | Banner principal da seção `#inicio` |
| `Imagens/ImagensCapas/EDINFANTIL/` | `edinfantil.jpg` | Capa do card Educação Infantil 1 e 2 |
| `Imagens/ImagensCapas/EDFUND1/` | `edfund1.jpg` | Capa do card Ensino Fundamental I |
| `Imagens/ImagensCapas/EDFUND1/` | `edfund1detalhamento.jpg` | Imagem padrão do modal de detalhamento |
| `Imagens/ImagensCapas/EDFUND2/` | `edfund2.jpg` | Capa do card Ensino Fundamental II |
| `Imagens/ImagensCapas/EDEJA/` | `edeja.jpg` | Capa do card EJA |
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
<summary><strong>Ícones PNG referenciados no <code>index.html</code> (<code>Imagens/Icones/</code>)</strong></summary>

<br>

| Categoria | Arquivos `.png` referenciados |
| :--- | :--- |
| **Institucional e Ensino** | `institucional-escola.png`, `premiacoes-trofeu-medalha.png`, `gremio-estudantil.png`, `ensino-educacao-infantil.png`, `ensino-fundamental-1.png`, `ensino-fundamental-2.png`, `ensino-eja-jovens-adultos.png` |
| **AEE (Inclusão)** | `ee-acolhimento-inclusao.png`, `aee-cuidadores-apoio.png`, `aee-material-adaptado.png`, `aee-acessibilidade.png` |
| **Estrutura e Oficinas** | `estrutura-robotica.png`, `estrutura-ciencias.png`, `estrutura-biblioteca.png`, `extra-esportes.png`, `extra-artes-musica.png`, `extra-danca-cultura.png`, `circuito.png` |
| **Localização e Utilidade** | `endereco-pino-mapa.png`, `endereco-rua-busca.png`, `endereco-cep.png`, `endereco-referencia.png`, `mapa-localizacao.png`, `icone-check-lista.png`, `arquivo.png` |
| **Contato e Redes Sociais** | `contato-secretaria.png`, `contato-coordenacao.png`, `contato-telefone.png`, `contato-horario.png`, `social-whatsap.png`, `social-instagram.png` |

> Nota: a pasta `Imagens/Icones/` contém apenas arquivos `.png`. Mantenha a grafia exata de `social-whatsap.png` (com um único `p`), conforme referenciado no `index.html`.

</details>

---

## Guia de Manutenção

> [!TIP]
> Para localizar rapidamente qualquer trecho no VS Code ou no editor web do GitHub, pressione **`Ctrl + F`** e busque pelos identificadores (`id="..."`) ou valores atuais listados nas tabelas abaixo.

> [!IMPORTANT]
> As funções interativas de troca de unidade (`switchUnit`), cópia de endereço (`copyCurrentAddress`), cópia de telefone (`copyContactPhone`) e manipulação de links oficiais também interagem com o arquivo **`assets/js/script.js`**. Sempre revise o JavaScript ao alterar endereços, links do Maps ou telefones para que dados antigos não sejam reexibidos ou copiados.

---

### 1. Endereço e Link do Google Maps (Sede e Anexo)

Caso o **Anexo da Escola 31 de Março (Ed. Infantil 1 e 2)** ou a **Sede Principal** passem por mudança de local, atualize tanto o **endereço físico** quanto o **link do Google Maps** em todos os pontos mapeados abaixo.

#### Dados Atuais

| Unidade | Endereço Atual | Link do Google Maps |
| :--- | :--- | :--- |
| **Anexo (Ed. Infantil 1 e 2)** | R. Bela Vista, 451 — Brasília, Arapiraca - AL, CEP `57313-180` | Carregado dinamicamente via `assets/js/script.js` |
| **Sede Principal (Fund. 1, 2 e EJA)** | Rua Brasília, nº 455 — Bairro Brasília, Arapiraca - AL, CEP `57313-130` | `https://maps.app.goo.gl/93f4f5LR5EqnaCz46` |

#### Mapa de Pontos de Alteração

| Arquivo | Seção / Identificador | O que Alterar |
| :--- | :--- | :--- |
| `index.html` | `id="aviso-unidades"` | Texto do endereço do Anexo e/ou da Sede Principal no aviso superior. |
| `index.html` | `id="contato"` (`addr-*` e `map-card-title`) | Nome da unidade, rua, bairro/cidade, CEP, ponto de referência e acessibilidade da Sede (exibida inicialmente). |
| `index.html` | `id="btn-open-maps"` | Atributo `href` com o novo link do Google Maps da Sede Principal. |
| `index.html` | `id="duvidas"` (Pergunta 1) | Endereço citado na resposta sobre locais de aula da Ed. Infantil, Fundamental e EJA. |
| `assets/js/script.js` | `switchUnit` / `copyCurrentAddress` | Campos de endereço completo e **link do Google Maps** tanto de `sede` quanto de `anexo`. |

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
   - Preserve todos os atributos `id` e substitua apenas os valores internos quando a **Sede Principal** mudar:

   | Identificador (`id`) | Campo correspondente |
   | :--- | :--- |
   | `addr-name` | Nome oficial da unidade |
   | `addr-street` | Rua e número *(ajuste `addr-street-label` caso deixe de ser `Rua:`)* |
   | `addr-district` | Bairro e cidade/UF |
   | `addr-cep` | CEP |
   | `addr-ref` | Ponto de referência |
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
   - Pesquise por `switchUnit`, `copyCurrentAddress`, `451`, `455`, `57313-180`, `57313-130` e `maps.app.goo.gl`.
   - Substitua os campos de endereço e o link do Google Maps tanto do objeto/bloco da **Sede** quanto do **Anexo**.

#### Checklist de Validação

- [ ] Alternar entre os botões **Sede Principal** e **Anexo** exibe os novos endereços corretamente.
- [ ] Clicar em **COPIAR ENDEREÇO** copia o novo endereço em ambas as unidades.
- [ ] Clicar em **ACESSAR MAPS** abre a rota correta em ambas as unidades.
- [ ] O aviso superior (`#aviso-unidades`) e a Pergunta 1 do FAQ refletem os mesmos dados.

---

### 2. Telefones da Secretaria e Coordenação

Quando houver troca de responsável ou alteração de número na seção **Meios de Comunicação** (`id="meios-comunicacao"`), é necessário atualizar **o link de ligação (`tel:`)**, **o número exibido (utilizado pelo botão Copiar)** e **o link direto do WhatsApp (`wa.me`)**.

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
> **Não altere** os atributos `id="phone-text-secretaria"` nem `onclick="copyContactPhone('phone-text-secretaria', 'Secretaria', this)"` do botão **Copiar** — o script lê o número diretamente desse `id`.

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

#### Conferência no JavaScript (`assets/js/script.js`)

1. Abra `assets/js/script.js` e pesquise por `87331869`, `96602772`, `copyContactPhone`, `data-phone-link` e `data-official-link`.
2. Caso os números antigos estejam registrados ou sobrescritos pelo script, substitua todas as ocorrências pelos novos valores.

#### Checklist de Validação

- [ ] Clicar no telefone aciona o discador com o número atualizado.
- [ ] Clicar em **Copiar** e colar em um bloco de notas retorna o novo número.
- [ ] Clicar em **Conversar no Whatsapp** abre a conversa do novo contato da Secretaria/Coordenação.

---

### 3. E-mail Institucional

O e-mail institucional atual (`esc.31demarco@educacao.arapiraca.al.gov.br`) aparece em **6 ocorrências** no `index.html`, concentradas na seção **Dúvidas Frequentes** (`id="duvidas"`).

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
4. Pesquise o endereço antigo em `assets/js/script.js` para garantir que não haja referências residuais.
5. Teste os links e os dois botões **Copiar E-mail** nas perguntas 5 e 6 do FAQ.

---

## Regras de Manutenção de Imagens e GitHub Pages

O GitHub Pages roda em ambiente Linux, que diferencia **maiúsculas de minúsculas (*case-sensitive*)** e **acentos**.

| Regra | Orientação Prática |
| :--- | :--- |
| **Nomes e capitalização** | Mantenha exatamente o nome das pastas (`Imagens/Icones/`, `Imagens/Trofeus/`, `Imagens/ImagensCapas/` etc.). |
| **Extensões exatas** | Ao substituir uma imagem, preserve o nome e a extensão original (`.jpg`, `.jpeg` ou `.png`) ou atualize os caminhos no `index.html` e no `assets/js/script.js`. |
| **Ícones** | Os arquivos de `Imagens/Icones/` devem ser mantidos em formato `.png`. |
| **Desempenho** | Priorize imagens comprimidas para manter o carregamento leve em dispositivos móveis. |

> [!WARNING]
> **Divergência detectada — Pasta `Trofeus` x `Trofeús`:**
> No repositório/Windows, o diretório se chama **`Imagens/Trofeus/`** (sem acento), mas os atributos `src` do modal no `index.html` apontam para **`Imagens/Trofeús/`** (com acento em `ú`). No GitHub Pages, essa diferença impede o carregamento dos troféus. Corrija o caminho para `Imagens/Trofeus/` no `index.html` (e verifique também no `assets/js/script.js`).

> [!NOTE]
> **Arquivo com o mesmo nome em duas pastas:** `montagem-circuitos-prototipo-robo.jpeg` (111 KB) existe simultaneamente em `Imagens/AtividadesEstudantis/` e `Imagens/AtividadesExtraCurriculares/`. Ao atualizar essa foto em apenas uma das pastas, confirme se a outra também deve ser alterada.

---

## Controle de Indexação (`robots.txt` e `noindex`)

O projeto conta com duas configurações para orientar mecanismos de busca a não exibirem a página nem as imagens em resultados públicos de pesquisa:

| Recurso | Localização | Regra Aplicada |
| :--- | :--- | :--- |
| **`robots.txt`** | Raiz do repositório (`/robots.txt`) | `User-agent: *`, `Disallow: /` e `Disallow: /Imagens/` |
| **Meta tag `robots`** | `<head>` do `index.html` | `<meta name="robots" content="noindex, noimageindex" />` |

> [!NOTE]
> **Limitações técnicas:** `robots.txt` e `noindex, noimageindex` funcionam apenas como diretivas para buscadores que respeitam padrões da web. Eles **não bloqueiam o acesso humano direto** pelo link, **não impedem scrapers** de baixar imagens e **não ocultam arquivos** de um repositório público no GitHub. Além disso, se o site for hospedado em subpasta do GitHub Pages (`usuario.github.io/repositorio/`), apenas a meta tag no `index.html` é processada pelos buscadores.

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
