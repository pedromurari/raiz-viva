# Projeto: Raiz Viva — Saboaria Artesanal (marca da Camila)

## Marca (confirmada)
- Nome: **Raiz Viva — Saboaria Artesanal** · Instagram: **@saboariaraizviva**
- Logo: "Raiz Viva" em script marrom + duas folhas verdes em cima + raízes embaixo (`01-assets/logo/`; só temos versão sobre fundo kraft, falta PNG transparente).
- Identidade: fundo **papel kraft**, ilustrações de ervas a traço, cor de destaque varia por sabonete.
  - Kraft `#E9D6B4` · Marrom raiz `#4A2C1A` · Verde musgo `#2E4A2B` · Açafrão `#B8741A` · Terracota `#9E3B26`
  - Títulos: sans condensada bold (tipo Oswald) · Taglines: script manuscrita · Texto: sans simples
- Assinatura: "Feito à mão. Inspirado na natureza. Criado com carinho."
- Catálogo completo e cuidados de texto: `01-assets/PRODUTOS.md`. Carro-chefe da virada: **Xô Uruca**.

## Quem é
- **Camila** (Mila Murari), mãe do usuário. Saboaria artesanal, mora em **Peruíbe/SP**.
- Instagram atual: **Ateliê Mila Murari** → vai ser renomeado para a marca nova.
- Já tem: estrutura de produção, produtos prontos e fotos.
- Uma LP antiga foi feita na Lovable e se perdeu — começamos do zero aqui.

## Oferta atual (dez/2026 → início de 2027)
- **Kits de fim de ano / virada** de sabonetes artesanais.
- Conceito central: **"Xô Uruca" — tirar a uruca do ano** (escreve-se sempre "Xô Uruca"; "choruca" foi erro de transcrição, a Camila corrigiu em 03/12). Banho de limpeza/descarrego pra entrar no Ano Novo leve. Ritual da virada.
- Público: **Litoral Sul de SP** — Peruíbe, Itanhaém, Mongaguá, Praia Grande, Santos (e região). Venda/entrega local.
- Estética: praia, virada de ano, ervas, leveza, branco/natural.

## Argumentos de venda
- Sabonete **artesanal** com **ervas naturais** — mil vezes mais saudável.
- Sabonete de mercado ≈ **detergente** (tensoativos sintéticos, ressecam a pele).
- Feito à mão, em pequenos lotes, por alguém da região.
- Cuidado: não fazer alegação médica/terapêutica (Anvisa) — falar de ritual, sensação, ingredientes.

## Entregas
1. **Landing page de venda** da oferta de fim de ano → `02-landing-page/index.html` (HTML estático, sem build). Kits, preços, sabonetes, WhatsApp e prazo ficam no bloco `CONFIG`/`KIT`/`SABONETES` no `<script>` do fim do arquivo. Fotos em `02-landing-page/img/` (por enquanto recortadas dos cards; trocar pelas reais com o mesmo nome). Preview: `.claude/launch.json` → "landing-page" (porta 4321).
   - **No ar:** https://raiz-viva-eight.vercel.app · GitHub `pedromurari/raiz-viva` (branch `main`, push = deploy automático). Vercel time "Pedro's projects"; `vercel.json` na raiz aponta `outputDirectory: 02-landing-page`. O conector Vercel daqui só lê (criar projeto dá 403).
2. **Instagram**: renomear perfil + bio + linha de posts da marca nova → `03-instagram/`
3. **Vídeos animados** (conteúdo e anúncio) no mesmo estilo dos vídeos do projeto IDM: áudio da Camila + fotos dos sabonetes animadas + fotos de praia → `04-videos/`

## Pastas
- `01-assets/fotos-produtos` — fotos dos sabonetes/kits
- `01-assets/fotos-praia-lifestyle` — praia, mar, ervas, virada
- `01-assets/logo` — logo/identidade
- `01-assets/audios-camila` — áudios dela para os vídeos

## Próximos passos (combinado em 02/12)
1. Camila já viu o site e vai mandar: ajustes de informação, fotos reais dos produtos, combos/kits definitivos.
2. Com isso: atualizar a LP (KIT/CONFIG + trocar fotos em `02-landing-page/img/`).
3. Escrever os roteiros (copies) dos vídeos para a Camila gravar o áudio.
4. Montar o agente editor que anima os vídeos (áudio dela + fotos dos sabonetes + praia), no estilo dos vídeos do projeto IDM.

## Pendências (aguardando o usuário)
- Fotos reais dos produtos (os cards parecem montagens; pra LP/anúncio foto real converte melhor)
- Logo em PNG transparente (ou arquivo original)
- Preço do Kit Xô Uruca (definido o kit em 03/12: ver `01-assets/KIT-XO-URUCA.md`)
- Fotos dos produtos
- Forma de compra: WhatsApp (13) 99696-1688 já no site; falta definir frete/retirada por cidade
- Prazo limite pra pedido/entrega antes do dia 31
- Logo / cores, se já existirem
- Áudios da Camila
