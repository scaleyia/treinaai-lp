# TreinaAI — Landing Page (guia rápido)

Página única, sem build, pronta pra subir. Feita pra tráfego pago (Meta Ads) com
conversão = **clique no botão → WhatsApp** (número do bot `553374007072`).

Arquivo principal: **`index.html`** (é só isso que precisa pra funcionar).

---

## 1) Ver no seu computador
Dá dois cliques no `index.html` — abre no navegador. Não precisa de nada instalado.

## 2) Publicar de graça (recomendado: Vercel)

**Opção A — arrastar e soltar (mais fácil, sem terminal):**
1. Entre em https://vercel.com e faça login.
2. Clique em **Add New → Project → Deploy** e, quando pedir, **arraste a pasta `landing`** inteira.
3. Pronto: sai um link tipo `treinaai.vercel.app`.

**Opção B — pelo terminal:**
```bash
cd "landing"
npx vercel        # segue as perguntas; depois: npx vercel --prod
```

Serve igual em **Netlify** (arrasta a pasta em app.netlify.com/drop) ou qualquer hospedagem estática.

---

## 3) O que AINDA falta preencher (importante antes de anunciar)

| Item | Onde | Por quê |
|---|---|---|
| **Meta Pixel** | Fim do `index.html`, onde diz `SEU_PIXEL_ID` (bloco comentado) | Sem o Pixel a Meta não otimiza o anúncio nem mede conversão. Os botões já disparam o evento `Lead`. |
| **Imagem social** (`og-image.jpg`) | Colocar um arquivo `og-image.jpg` (1200×630) na pasta | É a imagem que aparece quando o link é compartilhado. |
| **Página de Privacidade e Termos** | Links `/privacidade` e `/termos` no rodapé | Obrigatório pra rodar anúncio (Meta exige) e pra LGPD. Ainda não existem. |
| **E-mail do DPO** | Rodapé: `privacidade@treinaai.com` | Só funciona se o domínio `treinaai.com` existir e receber e-mail. Confirmar ou trocar. |
| **Autorização de imagem/depoimentos** | Seção "Resultados" | Já incluí "resultados individuais variam". Tenha autorização assinada de uso dos depoimentos. |

## 4) Como saber qual botão converteu
Cada botão manda uma mensagem levemente diferente pro WhatsApp (ex.: "vim do site",
"quero o plano anual"). Assim, olhando as conversas que chegam, você sabe de onde veio o lead.

## 5) Trocar o número do WhatsApp ou textos
Tudo fica no comecinho do `<script>` no fim do `index.html`, na parte **CONFIG**:
`WHATSAPP` (número) e `MSGS` (mensagens de cada botão). É só editar ali.
