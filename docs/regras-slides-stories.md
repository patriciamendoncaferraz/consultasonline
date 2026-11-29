# Regras dos slides para stories (@consultasonlinept)

Regras tiradas do canvas **Histórias: série da gripe** (https://claude.ai/artifact/8QLkSBYte9fYXe7tfR5EbQ).
Usa-as sempre que pedires uma nova série de stories, para ficarem todas iguais.

> **Como pedir:** "Faz uma série de stories sobre <TEMA>, segue `docs/regras-slides-stories.md`."

---

## 1. Formato e organização

- **Ferramenta:** canvas do tipo **Design** (um canvas novo por série, com o nome da série, p. ex. "Histórias: série da gripe").
- **Tamanho:** 1080 × 1920 px (9:16), raiz fixa com `overflow: hidden`.
- **6 stories por dia/parte.** Cada dia/parte fica numa linha do canvas.
- **Disposição no canvas:** 80 px entre stories na mesma linha (x = 0, 1160, 2320, 3480, 4640, 5800). 2440 px entre linhas (y = 0, 2440, 4880…).
- **Título de cada linha:** uma nota `title1` 300 px acima da linha, com `maxW: 6880`, p. ex. `Dia 1 · Parte 1 (O que nunca faço)`.
- **Nomes dos ficheiros:** `Main.dc.html`, `historia-2.dc.html` … `historia-6.dc.html` (parte 1); `parte2-1.dc.html` … `parte2-6.dc.html`; `parte3-1…6`, etc.
- **Título de cada artboard:** `<Parte> · <Função>`, p. ex. `Parte 2 · Sondagem`, `História 4 · Comenta FEBRE`.
- `lang="pt-PT"` em todos os ficheiros.

## 2. Zonas seguras (obrigatório)

O conteúdo vive num contentor com **`padding: 280px 90px 300px`** (topo, laterais, fundo), em `flex-direction: column`:

- **Topo 280 px livre:** barra de progresso, nome e foto do perfil do Instagram.
- **Fundo 300 px livre:** caixa de resposta/reações.
- Nos slides com **sticker** (sondagem, perguntas, link), deixa um espaço vazio de **300 px** (ou 360 px nos ganchos com foto) onde a Patrícia coloca o sticker no Instagram. **Não desenhes o sticker**, deixa o espaço e uma frase a apontar para ele ("Responde aqui em baixo").

## 3. Cores

| Token | Hex | Uso |
|---|---|---|
| Azul-escuro (fundo principal) | `#1E3142` | Fundo da maioria dos slides, caixas de texto sobre foto ou sobre teal |
| Teal (acento) | `#5F9EA4` | Fundo alternado, etiquetas sobre azul-escuro, botões tipo pílula, ícones |
| Quase-preto | `#0F1A24` | Etiquetas e texto pequeno **sobre teal**, texto dentro do botão teal |
| Branco | `#FFFFFF` | Títulos e texto principal |
| Branco 85% | `rgba(255,255,255,0.85)` | Notas de rodapé/aviso |
| Branco 10% | `rgba(255,255,255,0.1)` | Caixa secundária sobre azul-escuro |
| Quase-preto 85% | `rgba(15,26,36,0.85)` | Faixa de texto pequena sobre foto |

**Alternância:** a série alterna fundos azul-escuro e teal. Na prática: gancho = foto; sondagem e "guia" = teal; informação = azul-escuro; urgência = teal com caixa azul-escura.

Sem gradientes, sem emojis, sem sombras (exceto na capa do guia).

## 4. Tipografia

Google Fonts no `<helmet>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&amp;family=Inter:wght@400;500;600&amp;display=swap" rel="stylesheet">
```

| Elemento | Fonte | Peso | Tamanho | Outros |
|---|---|---|---|---|
| Etiqueta (kicker) em MAIÚSCULAS | Montserrat | 700 | 34 px | `letter-spacing: 0.16em` |
| Título principal (slide só texto) | Montserrat | 800 | 92–104 px | `line-height: 1.06; text-wrap: balance` |
| Título em caixa sobre foto | Montserrat | 800 | 76–84 px | idem |
| Título em caixa CTA (comenta/guia) | Montserrat | 800 | 64 px | idem |
| Texto de apoio | Inter | 400 | 40–44 px | `line-height: 1.4; text-wrap: pretty` |
| Itens de lista | Inter | 600 | 46 px | `line-height: 1.3` |
| Frase que aponta para o sticker | Inter | 600 | 30–32 px | |
| Nota de rodapé / aviso | Inter | 400 | 30–32 px | branco 85% |
| Número de destaque (112) | Montserrat | 800 | 120 px | teal |
| Botão pílula | Montserrat | 800 | 40 px | |

Quanto mais longo o título, menor o tamanho dentro do intervalo (104 px para ≤ 6 palavras, 92 px para frases maiores).

## 5. Componentes

- **Etiqueta (kicker):** primeira linha do slide, em maiúsculas, teal sobre azul-escuro, `#0F1A24` sobre teal. Exemplos: `PERGUNTA RÁPIDA`, `SABIAS QUE`, `DICA DE MÉDICA`, `JÁ SAIU`, `GUIA GRATUITO`, `NÃO ESPERES`, `PERGUNTA À MÉDICA`, `EU VOU AO MÉDICO QUANDO`, `SÉRIE <TEMA> · PARTE N`.
- **Espaçamento:** 56 px entre etiqueta e título; 48 px entre título e texto de apoio; espaçadores `flex: 1 1 auto` para empurrar blocos para o fundo/centro.
- **Caixa de texto:** `background: #1E3142; border-radius: 36px; padding: 44px 52px;` (40px 48px nas caixas CTA), gap 10–16 px.
- **Botão pílula:** `padding: 26px 44px; border-radius: 999px; background: #5F9EA4; color: #0F1A24;` alinhado à esquerda, no fundo do slide. Texto: "Vê o reel a seguir".
- **Lista com visto:** SVG inline de visto (stroke `#5F9EA4`, `stroke-width 2.6`, 52 px, `aria-hidden="true"`), gap 24 px, 48 px entre itens.
- **Capa do guia (mockup do PDF):** retângulo A4 (420×594 ou 360×509), fundo teal, borda `4px solid rgba(255,255,255,0.7)`, `border-radius: 16–18px`, sombra `0 30px 60px rgba(15,26,36,0.35)`, `rotate(-3deg)`, com etiqueta "GUIA GRATUITO", título do guia e "Dra. Patrícia Ferraz · Médica".
- **Foto:** foto da Dra. Patrícia em ecrã inteiro (`position: absolute; inset 0; object-fit: cover`), carregada como upload do canvas (`/_blob/<id>`), `alt="Dra. Patrícia Ferraz"`. O texto vai numa caixa azul-escura no fundo.

## 6. Sequência das 6 stories de cada dia

| # | Função | Fundo | Conteúdo | Sticker |
|---|---|---|---|---|
| 1 | **Gancho** | Foto + caixa azul-escura em baixo | Pergunta curta e pessoal ("Constipada esta semana?") + "Conta-me aqui em baixo." Nas partes 2+, etiqueta `SÉRIE <TEMA> · PARTE N` e ligação à parte anterior ("Ontem: … Hoje: …") | Caixa de resposta (espaço 360 px) |
| 2 | **Sondagem** | Teal | `PERGUNTA RÁPIDA` + pergunta de sim/não + "Responde aqui em baixo" | Sondagem (espaço 300 px) |
| 3 | **Informação** | Azul-escuro | `SABIAS QUE` / `DICA DE MÉDICA` / `EU VOU AO MÉDICO QUANDO` + título-mensagem + 1–2 frases (ou lista com vistos) | — |
| 4 | **Reforço / CTA** | Teal ou azul-escuro | Guia gratuito ("Comenta <PALAVRA> no reel e envio-te o PDF por mensagem"), outra dica, ou sinais de urgência (112 / SNS 24: 808 24 24 24) | — |
| 5 | **Reel / consulta** | Azul-escuro ou foto | `JÁ SAIU` + título do reel + pílula "Vê o reel a seguir"; ou foto + "Fala com uma médica sem sair de casa." + "Toca no link aqui em baixo" | Link (espaço 300 px) quando for consulta |
| 6 | **Fecho** | Teal, azul-escuro ou foto | Teaser da parte seguinte ("**Amanhã, parte N:** …"), caixa de perguntas (`PERGUNTA À MÉDICA` + aviso "Respostas gerais, não substituem uma consulta."), ou CTA final da série | Perguntas / link |

## 7. Texto e tom

- **Português de Portugal**, tratamento por **tu**, primeira pessoa da médica ("Respondo nas histórias", "envio-te").
- Frases curtas. Um título = uma ideia. Máximo ~2 frases de apoio por slide.
- Linguagem simples, sem jargão; quando houver termo técnico, explicar logo.
- Informação médica correta e prudente. Sempre que houver sinais de alarme, indicar **112** e **SNS 24 (808 24 24 24)**.
- Nas caixas de perguntas, incluir o aviso: "Respostas gerais, não substituem uma consulta."
- Sem números ou estatísticas inventadas; o que faltar fica como `[PLACEHOLDER]`.
- Palavra-chave do guia em MAIÚSCULAS e igual em todos os slides da série (p. ex. FEBRE).

## 8. Esqueleto de um slide

```html
<!doctype html>
<html lang="pt-PT">
<head>
<meta charset="utf-8">
<title>Parte N · Função</title>
<script src="./support.js"></script>
</head>
<body>
<x-dc>
<helmet>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&amp;family=Inter:wght@400;500;600&amp;display=swap" rel="stylesheet">
<style>
body{margin:0}
a{color:#FFFFFF}a:hover{color:#EAF3F4}
</style>
</helmet>
<div style="width: 1080px; height: 1920px; box-sizing: border-box; position: relative; overflow: hidden; background: #1E3142; font-family: Inter, sans-serif; color: #FFFFFF">
<!-- (opcional) foto: <img src="/_blob/<id>" alt="Dra. Patrícia Ferraz" style="position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; object-fit: cover"> -->
<div style="position: absolute; left: 0; top: 0; width: 1080px; height: 1920px; box-sizing: border-box; padding: 280px 90px 300px; display: flex; flex-direction: column">

<p style="margin: 0; font-family: Montserrat, sans-serif; font-weight: 700; font-size: 34px; letter-spacing: 0.16em; color: #5F9EA4">SABIAS QUE</p>
<div style="height: 56px"></div>
<h1 style="margin: 0; font-family: Montserrat, sans-serif; font-weight: 800; font-size: 104px; line-height: 1.06; color: #FFFFFF; text-wrap: balance">Título-mensagem.</h1>
<div style="height: 48px"></div>
<p style="margin: 0; font-size: 42px; line-height: 1.4; color: #FFFFFF; text-wrap: pretty">Uma ou duas frases de apoio.</p>
<div style="flex: 1 1 auto"></div>
<span style="align-self: flex-start; padding: 26px 44px; border-radius: 999px; background: #5F9EA4; color: #0F1A24; font-family: Montserrat, sans-serif; font-weight: 800; font-size: 40px">Vê o reel a seguir</span>

</div>
</div>
</x-dc>
<script type="text/x-dc" data-dc-script data-props='{"$preview":{"width":1080,"height":1920}}'>
class Component extends DCLogic {
renderVals() { return {}; }
}
</script>
</body>
</html>
```

## 9. Fotos

As fotos da Dra. Patrícia são uploads do canvas da gripe e só funcionam dentro desse canvas. Num canvas novo, envia a foto outra vez (ou pede para copiar os uploads do canvas da gripe). Usa foto **só** nos slides de gancho e de consulta/fecho, nunca em slides com muito texto.

## 10. Checklist antes de entregar

- [ ] 6 slides por dia, 1080×1920, na ordem gancho → sondagem → informação → reforço → reel/consulta → fecho
- [ ] Nada nos 280 px de cima nem nos 300 px de baixo
- [ ] Espaço vazio para cada sticker + frase a apontar para ele
- [ ] Só as cores e fontes da tabela; fundos alternam azul-escuro / teal
- [ ] pt-PT, "tu", frases curtas, sem emojis
- [ ] Sinais de alarme com 112 / SNS 24 quando aplicável
- [ ] Notas `title1` por cima de cada linha do canvas
