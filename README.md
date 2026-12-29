# Super Mario Bros. - O Filme

Exercício de estudo de front-end: uma página de divulgação do filme, com vídeo de fundo, sinopse e botão que abre o trailer em uma janela modal.

**Ver no ar:** https://eduribas1.github.io/projeto-mario/

Projeto feito apenas para fins de estudo. Super Mario e suas imagens pertencem aos respectivos donos (Nintendo e Illumination).

## O que foi praticado

- Vídeo em HTML como plano de fundo, com gradiente por cima
- Layout com Flexbox
- Janela modal aberta e fechada com JavaScript (`classList.toggle` e eventos de clique)
- Controle do trailer pelo atributo `src` do `iframe`, para o vídeo parar ao fechar
- Escrita de media queries

## Tecnologias

HTML, CSS, JavaScript, Google Fonts e player incorporado do YouTube.

## Estrutura de pastas

```
.
├── index.html
├── CSS/       reset, estilos e media queries
├── js/        abertura e fechamento do modal
├── Imagens/   logo, título, personagens e ícone
└── Video/     vídeo de fundo
```

## Como abrir

```bash
git clone https://github.com/EduRibas1/projeto-mario.git
```

Abra a pasta com um servidor local (por exemplo, a extensão Live Server do VS Code) e acesse o `index.html`. Abrir o arquivo direto no navegador também mostra a página, mas o player do YouTube pode não carregar.
