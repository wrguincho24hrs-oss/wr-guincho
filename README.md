# WR Guincho – site one-page

Site estático (HTML + CSS + JS inline, sem dependências). Para publicar, basta enviar a pasta inteira para a hospedagem (Vercel, Netlify, Hostinger etc.).

## Antes de publicar – preencher
- **Domínio**: o site usa `https://wrguinchomanaus.com.br/` (endereço principal, sitemap, robots e dados para o Google). Se mudar de domínio, troque em `index.html`, `sitemap.xml` e `robots.txt`.
- **CEP**: 69097-305, já no JSON-LD (`postalCode`).
- **Coordenadas (opcional)**: para adicionar, inclua no JSON-LD do `index.html`, após `address`, um bloco `"geo": {"@type": "GeoCoordinates", "latitude": -3.0, "longitude": -60.0}` com os números do Google Maps (botão direito no local → copiar coordenadas).

## Fotos
As fotos reais estão em `fotos-originais/` (originais em JPG) e as versões otimizadas em WebP em `images/`.
**Não envie a pasta `fotos-originais/` para a hospedagem**; ela serve só para gerar as versões otimizadas de novo.
As imagens do site foram geradas a partir de `fotos-originais/placas-borradas/`, cópias com as **placas dos veículos borradas**. Ao trocar uma foto, borre as placas antes de publicar.

Para trocar uma foto, substitua o arquivo em `images/` mantendo o **mesmo nome**, formato **WebP** e a mesma proporção:
- Serviços: 800×600 (4:3)
- Galeria: `galeria-wr-guincho-01..11.webp` 900×1200 (3:4, ampliada) e `galeria-wr-guincho-01..11-thumb.webp` 450×600 (miniatura)
- Topo: `hero-guincho-manaus.webp` 1600×900, `hero-guincho-manaus-960.webp` 960×540 e `hero-guincho-manaus-mobile.webp` 1200×675 (celular, foto inteira acima do texto)
- Compartilhamento (WhatsApp/Facebook): `og-wr-guincho.jpg` 1200×630

O card de pane seca usa foto do guincho (não há foto específica desse serviço). Se tiver uma, troque o arquivo.
