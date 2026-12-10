# Portfólio Lucas Ventura

Portfólio pessoal com apresentação, projetos, stack, trajetória e contato. Site estático em HTML, CSS e JS puro, sem framework.

## O que tem no site

Sobre, projetos públicos, experiências profissionais, stack, trajetória e contato. O layout tem partículas na abertura, animações de entrada e menu mobile.

## Tecnologias

HTML, CSS e JavaScript. Fontes Sora e Space Grotesk via Google Fonts.

Stack citada no conteúdo: Vue 3, Vuetify, TypeScript, Next.js, Node, PHP, Java e React Native.

## Como rodar

Só abrir o `index.html` no navegador. Ou subir um servidor local simples:

```
cd my-portfolio-lv
python3 -m http.server 8000
```

Depois acesse http://localhost:8000

## Estrutura

```
index.html
styles.css
script.js
robots.txt
sitemap.xml
assets/avatar.jpg
assets/projects/
```

As capturas dos projetos ficam em `assets/projects/`, em WebP e proporção 16:10. Atualize o texto alternativo ao substituir uma imagem. Para APIs e projetos sem captura, use uma descrição visual do fluxo no card. As experiências profissionais ficam em `#projetos-profissionais`, com menções aos trabalhos cujos repositórios são privados.

## Antes de publicar

O formulário de contato depende de um e-mail. Enquanto `CONTACT_EMAIL` estiver
vazio no fim do `script.js`, o formulário mostra um aviso em vez de enviar
algo para lugar nenhum. Preencha esse valor (e só esse) para ativar.

A URL canônica, Open Graph e sitemap estão apontados para
`https://lucasventuraportfolio.vercel.app/`. Se o domínio mudar, atualize as
meta tags do `<head>`, o `robots.txt` e o `sitemap.xml`.

## Contato

GitHub: https://github.com/LucasVentura52
