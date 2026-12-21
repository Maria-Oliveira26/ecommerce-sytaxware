# Syntaxware

Landing page responsiva de uma loja de tênis e sneakers. O projeto apresenta o banner principal da coleção Krypton One, categorias por estilo, uma grade editorial de produtos e o rodapé completo da loja.

> Projeto desenvolvido com HTML e CSS puros, sem framework ou dependências externas além das fontes carregadas pelo Google Fonts.

## Sumário

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Layout responsivo](#layout-responsivo)
- [Personalização](#personalização)
- [Imagens e recursos](#imagens-e-recursos)
- [Status do projeto](#status-do-projeto)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## Visão geral

A Syntaxware é uma interface estática criada para representar um e-commerce de calçados. A página inclui:

- Cabeçalho fixo com logotipo e navegação;
- Menu lateral responsivo em telas menores;
- Banner hero com chamadas para ação;
- Quatro categorias de produtos;
- Grade visual de destaques;
- Newsletter e links para redes sociais;
- Navegação institucional e comercial no rodapé.

## Funcionalidades

- Navegação para Masculino, Feminino e Outlet;
- Área de acesso rápido para lojas, sobre, conta, ajuda e carrinho;
- Menu mobile controlado por checkbox, sem JavaScript;
- Banner principal adaptado para desktop e dispositivos móveis;
- Categorias em cartões: Casual, Esporte, Moderno e Futurista;
- Grade editorial com destaque para o modelo Krypton One;
- Formulário visual de inscrição para newsletter;
- Links de redes sociais com Instagram, WhatsApp, TikTok e Facebook;
- Rodapé organizado por categoria e loja.

## Tecnologias utilizadas

| Tecnologia | Uso |
| --- | --- |
| HTML5 | Estrutura semântica da página |
| CSS3 | Estilos, grid, responsividade e animações |
| Google Fonts | Fontes Ubuntu, Outfit e Young Serif |
| SVG | Logotipo e ícones da interface |
| JPG | Imagens dos banners e cards de produtos |

O projeto não utiliza JavaScript, nenhum gerenciador de pacotes e nenhuma ferramenta de build.

## Estrutura do projeto

```text
ecommerce-sytaxware/
├── css/
│   ├── components/
│   │   ├── footer.css
│   │   ├── header.css
│   │   ├── hero.css
│   │   ├── product-category.css
│   │   └── product-grid.css
│   ├── base.css
│   ├── reset.css
│   └── variables.css
├── images/
│   ├── banners/
│   │   ├── hero.jpg
│   │   └── hero-mobile.jpg
│   ├── icons/
│   │   ├── Logo.svg
│   │   ├── bag.svg
│   │   ├── facebook.svg
│   │   ├── hamburguer.svg
│   │   ├── help.svg
│   │   ├── instagram.svg
│   │   ├── tiktok.svg
│   │   └── user.svg
│   └── products/
│       ├── card_imagem.jpg
│       ├── casual.jpg
│       ├── esporte.jpg
│       ├── futurista-grid.jpg
│       ├── futurista.jpg
│       ├── modelo-feminino.jpg
│       ├── moderno-grid.jpg
│       ├── moderno.jpg
│       ├── preto-branco-grid.jpg
│       └── roxo-verde-grid.jpg
├── index.html
└── README.md
```

## Como executar

Como o projeto não possui dependências, ele pode ser aberto diretamente no navegador.

1. Clone o repositório:

```bash
git clone https://github.com/Maria-Oliveira26/ecommerce-syntaxware.git
```

2. Entre na pasta:

```bash
cd ecommerce-sytaxware
```

3. Abra o arquivo `index.html` no navegador.

Para uma experiência local semelhante a um servidor web, use a extensão Live Server no VS Code ou execute um servidor estático com Python:

```bash
python -m http.server 5500
```

Depois, acesse `http://localhost:5500`.

## Layout responsivo

O CSS possui ajustes nos principais breakpoints:

| Largura | Comportamento |
| --- | --- |
| Até 1280px | Cabeçalho ocupa mais largura e navegação vira menu lateral |
| Até 1000px | Conteúdo do rodapé passa a ser exibido em coluna |
| Até 768px | Hero usa a imagem mobile, conteúdo é centralizado e grade vira layout de duas colunas |
| Até 500px | Cartões de categoria ocupam 100% da largura disponível |

A navegação móvel usa a combinação `checkbox + label` em CSS, dispensando JavaScript.

## Personalização

### Fontes e variáveis

As fontes são carregadas em `css/variables.css` e a variável principal é aplicada em `css/base.css`.

```css
--fonte-principal: 'Ubuntu', sans-serif;
```

Para alterar as cores, tipografia ou dimensões globais, edite primeiro os arquivos dentro de `css/` antes de duplicar valores nos componentes.

### Conteúdo

- Links e textos do cabeçalho: `index.html`;
- Banner principal: `css/components/hero.css`;
- Categorias: `css/components/product-category.css`;
- Grade de produtos: `css/components/product-grid.css`;
- Rodapé: `css/components/footer.css`;

### Imagens

Substitua os arquivos de `images/banners`, `images/icons` ou `images/products` mantendo o mesmo nome e extensão, ou atualize os caminhos correspondentes no HTML e CSS.

## Imagens e recursos

- Banner desktop: `images/banners/hero.jpg`
- Banner mobile: `images/banners/hero-mobile.jpg`
- Marca e ícones: `images/icons/`
- Categorias e grade: `images/products/`

## Status do projeto

O projeto está funcional como protótipo visual estático.

Os links de navegação, categorias, redes sociais e ações dos botões utilizam `#` e ainda não estão conectados a páginas ou serviços reais. Os formulários e a interação do carrinho também são representações visuais e não possuem integração com backend.

Observação: `index.html` referencia `css/layout.css`, mas este arquivo não existe na estrutura atual. Como o restante dos estilos não depende dele, a página continua visualmente utilizável, porém o arquivo pode ser criado ou removido da referência em uma manutenção futura.

## Contribuindo

Contribuições são bem-vindas.

1. Faça um fork do projeto;
2. Crie uma branch para sua alteração:

```bash
git checkout -b feature/minha-melhoria
```

3. Realize as alterações e teste a página em desktop e mobile;
4. Faça o commit:

```bash
git commit -m "Adiciona minha melhoria"
```

5. Abra um Pull Request.

## Licença

Este projeto ainda não declara uma licença oficial. Solicite autorização antes de redistribuir ou utilizar comercialmente o conteúdo e as imagens.