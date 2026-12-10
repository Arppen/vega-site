# Vega — site

Site de apresentação da **Vega**, a colaboradora digital que assume as rotinas repetitivas da operação.

Página estática, sem etapa de build: `index.html` + imagens em `assets/`. GSAP e ScrollTrigger vêm de CDN; o three.js só é carregado se houver um modelo 3D configurado. O conteúdo aparece mesmo se as bibliotecas não carregarem.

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
| `assets/vega-compartilhar.png` | Imagem de compartilhamento (Open Graph), 1200 × 630 |
| `assets/favicon.svg` | Ícone da aba |

## Configuração

No começo do script, no fim do `index.html`:

```js
window.VEGA_MODELO = '';                              // modelo 3D .glb opcional
window.VEGA_CONTATO = {whatsapp: '', endpoint: ''};   // destino do formulário de diagnóstico
```

O formulário escolhe o comportamento pelo que estiver preenchido:

| Configuração | Comportamento |
| --- | --- |
| Os dois vazios (hoje) | **Demonstração.** Aviso antes dos campos e botão "Testar envio (demonstração)". Valida os campos e não envia nada. |
| `whatsapp: '55DDDNUMERO'` | Botão "Revisar e abrir no WhatsApp": mostra a mensagem para revisar e abre o WhatsApp. Ela só é enviada quando a pessoa toca em enviar lá. |
| `endpoint: 'https://…'` | Envia um `POST` em JSON (`nome`, `empresa`, `email`, `whatsapp`, `rotina`, `mensagem`, `origem`). Mostra o progresso, bloqueia envio duplicado e mantém os dados se der erro. Tem prioridade sobre o WhatsApp. |

O endpoint precisa aceitar requisições do domínio do site (CORS).

## Pendências

- Formulário de contato em demonstração: falta um destino autorizado (número oficial de WhatsApp, ou um endpoint de CRM/automação).
