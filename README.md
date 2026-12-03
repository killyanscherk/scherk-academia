# Scherk Academia

Site estático para GitHub Pages. A página inicial fica em `index.html`. Para rodar localmente, abra esse arquivo no navegador.

## Publicar novidades

- **Vídeo de apresentação**. Adicione o MP4 à pasta `assets/` ou hospede-o em uma URL pública compatível com a tag de vídeo HTML. Preencha `videoUrl` em `site.js`, por exemplo `'./assets/apresentacao.mp4'`. O player substitui a foto e a indicação de vídeo em breve. Para legendas, inclua uma faixa WebVTT no elemento de vídeo dentro de `#video-template`.
- **Máquinas novas**. Edite a seção `#novidades` no HTML. Substitua a imagem e o texto provisório por fotos, nomes e descrições dos equipamentos divulgados.
- **Identidade visual**. Cores, fontes e regras seguem o manual da marca (dez/2026): branco, Azul Scherk `#1C4FD1`, Amarelo Sol `#FFCE2E` e Azul Noite `#10224A` para texto; títulos em Fraunces, texto em DM Sans. O logo é a assinatura do fundador, em `assets/assinatura-azul.webp` e `assets/assinatura-amarela.webp`. O site anterior está guardado na tag `site-antigo-2026-12-03` e no branch `backup/site-antigo`.
- **Fotos**. As imagens e o logo ficam na pasta `assets/`. Para atualizar uma foto, substitua o arquivo ou ajuste seu caminho no HTML. A imagem da abertura também aparece no pôster do vídeo e nas metatags de compartilhamento.

## Migração do domínio

Configure o domínio personalizado no GitHub Pages antes de alterar o DNS. Use as instruções de DNS exibidas pelo GitHub e confirme o HTTPS. Preserve o caminho `/historia` e `/passelivre` na migração. Este repositório inclui páginas que encaminham esses caminhos para as seções equivalentes.
