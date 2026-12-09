# Quiz — Quadro Pro do Eletricista

Funil de quiz com 40 telas, no mesmo modelo do QuizTDG: página estática única (`index.html`), sem build e **sem captura de lead**.

Ordem: **Capa → Genéricas → Dor → Desejo → Diagnóstico → Interesse → Pit (oferta)**.

Tudo o que você pode precisar mudar fica no bloco `QUIZ_CONFIG`, no topo do `index.html`. Os textos das telas ficam no array `SCREENS`, uma entrada por tela, na ordem do funil.

## Antes de rodar tráfego (pendências)

| # | O que falta | Onde |
|---|---|---|
| 1 | Link do checkout da Wiapy | `CHECKOUT_URL` |
| 2 | ID do Pixel da Meta desta oferta | `PIXEL_ID` |
| 3 | Arquivo do **Bônus 2** (tabela disjuntor × cabo em PDF) | Precisa existir antes de vender |
| 4 | Arquivo do **Bônus 3** (mensagem de WhatsApp) | Rascunho no fim deste README |
| 5 | Termos de uso, política de privacidade e e-mail de contato | `TERMS_URL`, `PRIVACY_URL`, `CONTACT_EMAIL` |
| 6 | Depoimentos reais, com permissão (opcional) | `DEPOIMENTOS`. Enquanto estiver vazio, o bloco não aparece |
| 7 | Order bumps (Tabela Digital, Kit Contrato + Proposta, Etiquetas de quadro) e upsell (Orça e Vai) | Configurar no checkout da Wiapy |

## O que mudei em relação ao briefing (e por quê)

- **Solar, carregador de carro elétrico e motor não aparecem como prontos.** No app publicado (quadro-pro.vercel.app), as categorias *Cargas*, *Solar e veicular*, *Conexões* e *Estrutura* da Mesa livre mostram "Em breve nesta categoria", e os modelos prontos são só 4: casa pequena, casa com ar-condicionado, apartamento e comércio pequeno. O quiz mostra apenas o que já funciona. Quando essas peças forem lançadas, dá para acrescentar.
- **Bônus 1** foi descrito como "modelos prontos residenciais e comerciais", sem bomba, solar e wallbox, pelo mesmo motivo.
- **A frase "perde até 6 em cada 10 serviços" foi retirada.** O número não tem fonte, e o briefing proíbe inventar números. A inserção de dor usa as respostas do próprio eletricista no lugar dele.
- **Sem "[Nome]"**: como o quiz não pede nome, o tratamento é "parceiro".
- **Depoimentos na tela de análise**: no lugar deles entram fatos reais do app. Os depoimentos aparecem sozinhos quando você preencher `DEPOIMENTOS`.
- **Os números do diagnóstico saem só das respostas.** "Orçamentos por mês" e "não viram serviço" vêm das perguntas 5 e 6. O gráfico de antes e depois é uma simulação de "+1 orçamento fechado por semana", marcada como "simulação, não é promessa".

### Atenção: escassez
O briefing pede "só hoje" no padrão das outras ofertas JC, então o quiz usa o contador de 15 minutos por sessão (`SCARCITY: "timer"`), igual ao QuizTDG. **Risco:** um contador que reinicia a cada visita é escassez simulada. Isso pode reprovar anúncio na Meta e é questionável pelo Código de Defesa do Consumidor. Para trocar por uma faixa "Preço de lançamento", sem contador, use `SCARCITY: "lancamento"`.

## Publicar na Vercel

1. Em vercel.com: **Add New → Project** e importe o repositório `opereiramkt/working`.
2. Em **Root Directory**, escolha `quiz-quadro-pro`. Em **Framework Preset**, deixe **Other**. Não tem comando de build.
3. Clique em **Deploy**. A partir daí, todo push publica automaticamente.
4. Na Meta, verifique o domínio novo no Gerenciador de Eventos.

## Eventos do Pixel

| Evento | Quando dispara |
|---|---|
| `PageView` | Ao abrir o quiz |
| `ViewContent` | No clique em "Começar o teste" (início do quiz) |
| `QuizStep` (personalizado) | Em cada tela, com `step` e `step_name` |
| `ViewOffer` (personalizado) | Ao chegar na página de oferta |
| `ViuOferta` (personalizado) | Quando o bloco de preço aparece na tela (uma vez) |
| `InitiateCheckout` | No clique do botão de compra (o único link para o checkout) |

Não existe evento de Lead, porque o quiz não captura dados. Se a Wiapy já dispara o `InitiateCheckout` com o mesmo pixel, mude `FIRE_INITIATE_CHECKOUT` para `false`, senão o evento conta em dobro.

**UTMs:** todos os parâmetros da URL de entrada (`utm_*`, `fbclid`, `src`, `sck` etc.) ficam guardados durante a sessão e são repassados ao link do checkout. É isso que mantém a Utmify rastreando.

## Botões

- Os botões do quiz e o botão fixo da oferta levam até o bloco de preço (`#oferta-box`).
- **Só o botão "Quero o Quadro Pro"**, dentro do bloco de preço, leva ao checkout. Por isso a métrica de InitiateCheckout fica limpa.

## Registro anônimo das respostas (opcional)

O quiz pode mandar cada tela vista e cada resposta para uma planilha do Google, **sem nome, telefone ou e-mail**. Vai só um código de sessão aleatório, as respostas, as UTMs e o tipo de aparelho.

1. Crie uma planilha nova no Google Sheets.
2. Vá em **Extensões → Apps Script**, apague o conteúdo e cole o código abaixo.
3. Salve e rode `configurarFunil` uma vez, autorizando quando pedir.
4. Clique em **Implantar → Nova implantação → App da Web**. Em "Executar como", escolha você; em "Quem pode acessar", escolha qualquer pessoa.
5. Cole a URL gerada em `WEBHOOK_URL`.

```javascript
const ETAPAS = [
  "inicio_quiz","tempo","servico","equipe","estado","ins_parceiro","dificuldade","orcamentos","fecham",
  "envio","freq_quadro","ins_conta","objecao","volta","perdeu","entende","identifica","ligacao","canva",
  "tempo_explica","situacoes","ins_dor","pesa","veria","ins_quadro","cobrar_mais","faria","visto","marca",
  "ins_pdf","indicacao","celular","ins_facil","tipo_quadro","ins_mesa","jc","loading","resultado",
  "interesse","oferta","viu_preco","checkout_click"
];
const CAB = ["data","sessao","etapa_n","etapa","resposta","utm_source","utm_medium","utm_campaign","utm_content","utm_term","device"];

function doPost(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sh = ss.getSheetByName("eventos") || ss.insertSheet("eventos");
  if (sh.getLastRow() === 0) sh.appendRow(CAB);
  const d = JSON.parse(e.postData.contents);
  sh.appendRow([new Date(), d.session_id, d.step_index, d.step_name, d.answer || "",
    d.utm_source || "", d.utm_medium || "", d.utm_campaign || "", d.utm_content || "", d.utm_term || "", d.device || ""]);
  return ContentService.createTextOutput("ok");
}

function configurarFunil() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const ev = ss.getSheetByName("eventos") || ss.insertSheet("eventos");
  if (ev.getLastRow() === 0) ev.appendRow(CAB);
  const f = ss.getSheetByName("funil") || ss.insertSheet("funil");
  f.clear();
  f.appendRow(["etapa","sessoes","% da anterior","% do inicio"]);
  ETAPAS.forEach((etapa, i) => {
    const r = i + 2;
    f.getRange(r, 1).setValue(etapa);
    f.getRange(r, 2).setFormula(`=IFERROR(COUNTUNIQUE(FILTER(eventos!B:B, eventos!D:D=A${r})),0)`);
    f.getRange(r, 3).setFormula(i === 0 ? "=1" : `=IFERROR(B${r}/B${r - 1},0)`);
    f.getRange(r, 4).setFormula(`=IFERROR(B${r}/B$2,0)`);
  });
  f.getRange("C2:D" + (ETAPAS.length + 1)).setNumberFormat("0.0%");
}
```

As respostas aparecem na aba `eventos` com o nome da etapa terminado em `_resposta`.

## Testar

- **Modo de teste:** abra com `?debug=1`. Um painel no canto mostra cada evento, e nada é enviado ao Pixel nem à planilha. O botão de compra não sai da página.
- **Ir direto para uma tela:** `?debug=1&step=39` abre a oferta. As telas vão de 0 a 39 e são preenchidas com respostas de exemplo.
- Faça um teste completo pelo celular com uma URL contendo UTMs e confira se elas chegam ao checkout.

## Imagens

Ficam todas em `img/` e são prints reais do app, tirados em 09/12/2026:

| Arquivo | O que mostra |
|---|---|
| `quadro-realista.webp` | Modelo "Casa com ar-condicionado" no editor |
| `mesa-livre.webp` | Mesa livre: medidor, disjuntor 2P, DPS, IDR e contator ligados com fio |
| `pdf-cliente.webp` / `pdf-topo.webp` | PDF real gerado pelo app, com marca de exemplo ("Sua Elétrica") |
| `tela-editor.webp` / `tela-enviar.webp` / `tela-inicio.webp` | Telas do app no celular |
| `modelos-prontos.webp` | Os 4 modelos prontos |

"Sua Elétrica", "(11) 90000-0000" e "Casa do Sr. Paulo" são dados de exemplo usados para gerar os prints, não clientes reais.

## Rascunho do Bônus 3: mensagem para mandar com o projeto

> Boa tarde, [nome do cliente]! Aqui é o [seu nome], da [sua empresa].
> Segue o projeto do seu quadro de distribuição, do jeito que vai ficar instalado: cada disjuntor com o nome do circuito (chuveiro, ar, tomadas, iluminação), com DR e DPS para proteger a casa e quem mora nela.
> No PDF também vai a lista de material, para você ver exatamente o que vai ser usado.
> O valor do serviço completo, com material e montagem, fica em R$ [valor]. Dá para começar [dia].
> Qualquer dúvida no projeto, é só me chamar aqui. Posso reservar a data para você?
