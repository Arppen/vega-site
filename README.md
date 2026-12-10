# Vega — site

Site de apresentação da **Vega**, a colaboradora digital que assume as rotinas repetitivas da operação.

Página estática, sem etapa de build: `index.html` + imagens em `assets/`. As bibliotecas (GSAP, ScrollTrigger e three.js) vêm de CDN; o conteúdo aparece mesmo se elas não carregarem.

## Rodar localmente

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000. O guia de marca fica em http://localhost:8000/#marca.

## Publicação

O workflow `.github/workflows/pages.yml` publica no GitHub Pages a cada push na `main` (ou manualmente, em Actions).
Antes da primeira vez: **Settings → Pages → Source: GitHub Actions**.

## Estrutura

| Caminho | O que é |
| --- | --- |
| `index.html` | O site inteiro: estilos, conteúdo e scripts |
| `assets/vega-*.webp` | Poses da personagem (fundo transparente) |
| `assets/favicon.svg` | Ícone da aba |

## Pendências

- Formulário de contato ainda é demonstração: falta ligar ao WhatsApp, e-mail ou CRM.
- `window.VEGA_MODELO` (no `index.html`) aceita um modelo 3D `.glb`, se um dia houver.
