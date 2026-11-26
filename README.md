# TMG Distribuidora de Águas e Bebidas

Site de uma página da TMG Distribuidora. O objetivo é gerar pedidos pelo WhatsApp.

- Para editar textos, telefone e fotos: veja [COMO-EDITAR.md](COMO-EDITAR.md).
- Site oficial: https://tmgdistribuidora.com.br (Hostinger, plano Premium, servidor no Brasil).
- Publicação na Hostinger: `npm run build`, compactar o conteúdo da pasta `dist` (inclui o `.htaccess`) e publicar no hPanel. Alterações na `main` ainda vão sozinhas só para a cópia na Vercel; o domínio oficial precisa ser republicado.

## Para quem desenvolve

- Astro + Tailwind CSS, GSAP (ScrollTrigger e SplitText) e Lenis.
- Conteúdo: `src/data/site.json`. Componentes: `src/components/`. Scripts: `src/scripts/`.
- `npm install` e depois `npm run dev` (desenvolvimento) ou `npm run build` (gera a pasta `dist`).
