# Ícone da área de trabalho Strix

- **Intenção:** criar o ícone Windows pedido, reutilizando a identidade pixelada já existente.
- **Escopo:** um arquivo `strx.ico` na raiz do workspace; sem mudanças na interface ou nos contracts.
- **Restrições:** preservar o logo existente; gerar localmente, sem modelo local nem dependências novas.
- **Abordagens:** converter o PNG existente para ICO multi-resolução (escolhida); redesenhar SVG rasterizado (adicional); copiar PNG com outra extensão (inválido, porque não é ICO nativo).
- **Decisão:** ICO com 16, 32, 48, 64, 128 e 256 px, derivado diretamente de `strix/interface/viewer/frontend/public/logo.png`.
