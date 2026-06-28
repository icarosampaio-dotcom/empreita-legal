# Empreita Legal — Manual de Instruções

> **O preço justo da sua obra, sem achismo.**
> App para quem está fazendo uma reforma ou pequena construção e empreitou o serviço direto com o profissional.

---

## 1. O problema que o app resolve

Em pequenas obras é comum empreitar direto com o pedreiro/eletricista, que pede pagamento **por semana ou quinzena**. Como geralmente é o **contratante quem compra o material**, na hora do acerto surgem duas dúvidas:

1. **"Esse valor que ele está pedindo está justo?"** — sem conhecimento técnico, o contratante não sabe se está pagando caro ou barato.
2. **"E se ele receber o grosso e sumir?"** — o golpe mais comum é o profissional fazer as etapas rápidas e fáceis, receber boa parte do dinheiro, e abandonar nos acabamentos (rodapé, rejunte, louças, fechamento do quadro).

O Empreita Legal ataca os dois problemas usando **proporção material × mão de obra** das tabelas oficiais (SINAPI/SEINFRA) e um sistema de **avanço físico por etapas com pesos**.

---

## 2. Como o app pensa (a lógica por trás)

### Regimes: empreita ou diária
No cadastro você escolhe o **regime** de contratação:
- **Empreita** (preço fechado): o app avalia se o valor pedido é justo.
- **Diária** (pago por dia): o app **estima quantas diárias** o serviço exige (pela produtividade dos índices) e mede se o trabalhador está em **ritmo lento, normal ou rápido**, projetando quantas diárias ainda faltam e o custo final.

### Triangulação do valor justo (empreita)
Em vez de um valor único, o app cruza **métodos independentes** e usa o **consenso** (mediana):
1. **Avanço das etapas** (checklist ponderado);
2. **Dias trabalhados × produtividade** (índices oficiais → quanto deveria estar pronto);
3. **Material aplicado ÷ consumo** (quanto de área o material gasto cobre).

Se os três concordam, a estimativa é confiável; se divergem muito, o app **alerta** — costuma revelar algo a conferir (ex.: material aplicado não bate com o avanço declarado). O catálogo traz **mais de 20 serviços**, cada um com sua produtividade (un/dia).

### a) Avaliação do preço justo
Cada serviço tem, nas tabelas oficiais, um custo de **material** e um custo de **mão de obra** por unidade (m², ponto, etc.). A razão entre eles é estável:

- Reboco: muita mão de obra, pouco material → razão alta (~2,0×)
- Porcelanato: peça cara, menos mão de obra → razão baixa (~0,6×)

Como você sabe quanto gastou de material, o app **infere o tamanho do serviço** e calcula quanto a mão de obra **deveria** custar. Compara com o valor pedido e te dá o veredito.

### b) Simplificação — item de maior representatividade
Você **não** precisa cadastrar prego, cola, arame e cada item pequeno. O app avalia pelo **serviço/material principal** da etapa. Se tem reboco, chapisco e detalhes, ele avalia pelo reboco (o de maior peso).

### c) Acabamentos críticos — a trava anti-abandono
Cada serviço é dividido em **Execução** (o "grosso": rápido e fácil) e **Acabamentos críticos** (a parte difícil e final). Ao cadastrar, o app **pergunta o que está incluso** na empreita. Quando um acabamento difícil está incluso, seu peso é **majorado** por um fator de reforço — isso **minora** o valor liberado durante o grosso e **reserva mais dinheiro para o fim**.

| Serviço | Execução (grosso) | Acabamentos críticos (reservados p/ o fim) |
|---|---|---|
| Porcelanato | Regularização, assentamento | Recortes, rejunte, **rodapé**, soleiras e peitoris |
| Elétrica | Eletrodutos, enfiação | **Fechamento do quadro**, tomadas/espelhos, luminárias, testes |
| Hidráulica | Tubulação, colunas e ramais | **Louças e metais**, chuveiro, testes de estanqueidade |
| Pintura | Preparo, massa, lixamento | Demãos, **recortes**, portas e batentes, retoques |

> **Efeito real:** no porcelanato, o peso do *assentamento* (parte fácil) cai de **42% para 33%** quando rodapé e soleiras entram como inclusos. Esses pontos migram para o final — é o dinheiro que segura o profissional até terminar.

O valor liberável é sempre **% físico × valor total**. Assim o profissional só recebe o grosso do pagamento quando o quadro estiver fechado, o rejunte e o rodapé prontos — não dá pra "fazer o grosso e sumir".

### d) As duas barras
Na tela da empreita você vê duas barras:
- 🔧 **Serviço executado** (azul)
- 💰 **Já pago** (laranja)

**Regra de ouro:** enquanto a laranja não passar da azul, você está protegido. Se a laranja ultrapassar, o dinheiro está adiantado em relação ao trabalho.

### e) Retenção
O app já desconta uma **retenção** (padrão 5%, ajustável) do valor liberável, para ser paga só com tudo concluído. É o seu seguro final.

---

## 3. Passo a passo de uso

### Passo 1 — Cadastrar a empreita
Toque em **+** → dê um nome (ex: "Reboco da sala") → escolha o serviço.

Informe o tamanho de uma das duas formas:
- **Por medida:** digite a metragem/quantidade (ex: 45 m²).
- **Por material comprado:** se não sabe medir, digite quanto gastou de material e o app estima o tamanho sozinho.

Se já combinou um preço de mão de obra, informe (o app compara com a referência). Se não, deixe vazio e o app calcula um valor justo.

### Passo 2 — Marcar o avanço físico
Na tela da empreita, em **Avanço físico por etapa**, marque cada etapa como **Não feito / Em andamento / Concluído**, conforme o que **realmente** foi executado. Seja honesto: é isso que protege você.

### Passo 3 — Avaliar um pagamento
Quando o profissional pedir um valor, digite em **"Avaliar um pagamento"** e toque em **Avaliar**. O semáforo responde:

| | Significado | O que fazer |
|---|---|---|
| 🟢 **Condizente** | dentro do que já foi executado | Pode pagar |
| 🟡 **Atenção** | pequeno adiantamento | Pague com cautela, evite repetir |
| 🔴 **Acima do executado** | você pagaria mais do que foi feito | Segure — é o cenário de abandono |

O app ainda sugere **quanto liberar agora** e **quanto segurar** para quando a obra avançar.

### Passo 4 — Registrar o pagamento
Depois de liberar, registre o valor para o app manter o controle do total pago e atualizar as barras.

### Passo 5 — Foto de comprovação por etapa
Em cada etapa há o botão **📷 foto**: fotografe (ou escolha da galeria) o que foi feito. A imagem é comprimida e guardada no próprio aparelho, **offline**. Toque numa miniatura para ampliar ou remover. As fotos entram automaticamente no acerto.

### Passo 6 — Exportar o acerto em PDF
O botão **📄 Exportar acerto (PDF)** gera um documento com resumo financeiro, avanço por etapa, pagamentos, galeria de fotos e linhas de assinatura (contratante e profissional). Abre a impressão do navegador → escolha **Salvar como PDF** (ou compartilhe direto no celular).

### Painel da obra (acompanhamento)
A aba **📈 Painel** consolida **todas** as empreitas e responde de relance:
- **Falta pagar** até concluir (e o orçamento total de mão de obra);
- **Já pago** e **liberável agora**;
- **Falta executar** (em R$);
- **Obra executada × Obra paga** (duas barras gerais);
- **Alertas** das empreitas com pagamento adiantado;
- Lista por empreita (feito × pago × falta) e **histórico de pagamentos** com total.

Botão **Exportar relatório da obra (PDF)** gera um resumo de toda a obra para arquivar ou enviar.

---

## 4. Tabela de referência

Na aba **Tabela** você vê as composições usadas (amostra padrão SINAPI/SEINFRA, valores aproximados — Ceará ~2025), com custo de material, de mão de obra e a proporção entre eles.

> ⚠️ **Importante:** os preços são uma **amostra de referência** para demonstração. Use o resultado como um **termômetro**, não como laudo. Combine sempre por escrito, com o profissional, o escopo e a forma de pagamento.

---

## 5. Instalar no Android

O app é uma **PWA** (app web instalável): roda offline e fica com ícone na tela inicial. Hospede em um endereço `https` e, no Chrome do Android, use **⋮ → Instalar aplicativo**. Passo a passo detalhado (GitHub Pages, Netlify e geração de `.apk` via PWABuilder) em [INSTALAR-ANDROID.md](INSTALAR-ANDROID.md).

## 6. Detalhes técnicos do protótipo

- **App:** `index.html` + `manifest.json` + `sw.js` (service worker para uso offline) + ícones.
- **Dados:** ficam salvos no próprio navegador (localStorage). Nada vai para a internet.
- **Roadmap natural:** trocar a tabela embutida por **importação de planilha oficial** (link/CSV SINAPI/SEINFRA atualizado), histórico por foto de cada etapa, e exportação do acerto em PDF.

---

*Empreita Legal — protótipo. Desenvolvido como ferramenta de apoio à decisão para contratantes de pequenas obras.*
