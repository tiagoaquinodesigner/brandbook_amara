# Âmara · Brandbook interativo

Site estático (HTML + CSS + JS puro, sem build).

## Abrir localmente
Abra `index.html` no navegador, ou no VS Code use a extensão Live Server (botão direito > Open with Live Server).

## Publicar no Vercel
1. Pelo painel: vercel.com/new, arraste esta pasta (ou suba num repositório do GitHub e importe).
   Framework Preset: Other. Build Command e Output Directory: deixe vazios.
2. Pelo terminal: `npm i -g vercel`, depois `vercel` dentro desta pasta (`vercel --prod` para produção).

## Estrutura
- index.html  : página inteira (estilos e scripts embutidos)
- assets/     : logos (PNG transparente), padrão e fotos das aplicações
