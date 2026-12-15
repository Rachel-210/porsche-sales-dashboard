# 🏎️ Porsche Sales Dashboard

Dashboard interativa em HTML para explorar uma base educacional com 100 registros de vendas Porsche.

- 🌐 **Dashboard:** https://rachel-210.github.io/porsche-sales-dashboard/

---

## 🎯 Perguntas de negócio

1. **💰 Quais modelos concentram o maior valor registrado?**  
   O gráfico classifica os oito modelos com maior soma dos preços registrados. Isso ajuda a identificar quais modelos representam maior valor financeiro na base, sem confundir quantidade de unidades com valor total.

2. **💳 Quais métodos de pagamento aparecem mais?**  
   O gráfico conta os registros por método de pagamento. Ele ajuda a observar as formas de pagamento mais frequentes e comparar a participação de cada uma.

3. **📍 Em quais estados há maior volume de vendas?**  
   O gráfico mostra os dez estados com maior quantidade de registros. Esse recorte ajuda a perceber onde a base concentra mais vendas.

> 🔄 *As três visualizações e os indicadores do topo são recalculados dinamicamente quando qualquer filtro é alterado.*

---

## 🎛️ Filtros e indicadores

A dashboard possui filtros interativos por **modelo Porsche**, **estado**, **ano do veículo**, **método de pagamento** e **status da entrega**.

Os indicadores de topo (KPIs) são:
- 📊 **Vendas / registros:** quantidade de linhas após a aplicação dos filtros.
- 💵 **Valor bruto registrado:** soma de `SalesPriceSanitized` nos registros filtrados.
- 🧾 **Ticket médio registrado:** valor bruto registrado dividido pela quantidade de registros.
- ✅ **Entregas concluídas:** quantidade de registros cujo status sanitizado é `Delivered`.

### ⚠️ Atenção à interpretação financeira

O indicador de valor é a soma dos preços informados na base e **não deve ser interpretado como dinheiro efetivamente recebido**. A base inclui registros cancelados e registros ainda não entregues. O filtro de status permite separar esses casos.

---

## 🧹 Tratamento da base

- **Arquivo de origem:** `8683bed0-cc33-4e06-bca9-04db9c31f9e2.xlsx`, aba `Sanitized`.
- **Estrutura original:** 100 registros e 21 colunas, com campos originais e sanitizados. 

Para esta dashboard, foram selecionados somente os seguintes **6 campos sanitizados**:

| Campo utilizado | Uso na dashboard |
| :--- | :--- |
| `PorscheModelSanitized` | Nome do modelo e filtro de modelo |
| `ModelYearSanitized` | Ano do veículo e filtro de ano |
| `SalesPriceSanitized` | Indicadores financeiros e gráfico por modelo |
| `PayMethodSanitized` | Gráfico e filtro de método de pagamento |
| `StateSanitized` | Gráfico e filtro por estado |
| `DeliveryStatusSanitized` | Indicador de entregas e filtro de status |

- **Padronização e privacidade:** O preço e o ano foram convertidos para valores numéricos antes da geração do HTML, e o estado foi padronizado em siglas maiúsculas. Foram embutidos no HTML apenas esses seis campos; nomes de clientes, nomes de vendedores e colunas cruas não foram incluídos.
- **📅 Tratamento das datas:** `SaleDateSanitized` contém 24 registros com o valor `INVALID`. Por esse motivo, a dashboard não apresenta gráfico de vendas por mês ou por data. O campo `ModelYearSanitized` representa o **ano do veículo**, e não deve ser confundido com o ano em que a venda ocorreu.

---

## 💬 Prompt utilizado — versão final

> Crie uma dashboard de análise de vendas Porsche em um único arquivo `index.html`, com HTML, CSS e JavaScript, sem dependências externas. Use somente os campos sanitizados `PorscheModelSanitized`, `ModelYearSanitized`, `SalesPriceSanitized`, `PayMethodSanitized`, `StateSanitized` e `DeliveryStatusSanitized`. Não inclua nomes de clientes, nomes de vendedores ou colunas originais.
>
> A dashboard deve ter visual escuro e sofisticado inspirado em uma apresentação automotiva premium, com preto/grafite, branco/prata e vermelho como cor de destaque; tipografia sans-serif; layout responsivo; e filtros interativos por modelo, estado, ano do veículo, método de pagamento e status da entrega.
>
> Responda a estas três perguntas com gráficos: (1) quais modelos concentram o maior valor registrado; (2) quais métodos de pagamento aparecem mais; (3) em quais estados há maior volume de vendas. Inclua indicadores de quantidade de registros, soma dos preços, ticket médio e entregas concluídas. Todos os indicadores e gráficos precisam atualizar com os filtros e deve existir um botão para limpar todos os filtros.
>
> Trate a soma dos preços como valor bruto registrado, não como dinheiro recebido, pois os status incluem cancelamentos e entregas pendentes. Não use as datas para análise temporal, já que há 24 registros `INVALID`. Inclua na página uma nota explicando essas limitações. Todo o código e os dados necessários devem ficar dentro do próprio HTML.

### ✨ Refinamentos aplicados

- O filtro de ano foi identificado explicitamente como **ano do veículo**, para não ser confundido com a data da venda.
- A análise temporal foi retirada depois de identificar 24 datas `INVALID`.
- Os dados pessoais foram removidos do conjunto embutido no HTML.
- O valor financeiro foi nomeado como **valor bruto registrado**, com uma observação sobre registros cancelados e não entregues.
- O escopo foi mantido em três perguntas de negócio, com filtros compartilhados para permitir a exploração do mesmo recorte.

---

## 🛠️ Ferramenta utilizada

Foi utilizado o **ChatGPT nesta conversa** para inspecionar a planilha, definir as perguntas e gerar o HTML e este README. Não foi utilizado o Canvas nem um agente com skill própria.

---

## 🌐 Como publicar no GitHub Pages

1. Entre no GitHub e crie um repositório público chamado `porsche-sales-dashboard` (ou outro nome curto, em minúsculas e sem acentos).
2. Envie `index.html` e `README.md` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Quando o GitHub Pages publicar o site, copie o endereço exibido nessa página de configuração.
7. Atualize os endereços de repositório e dashboard no início deste README.

> 💡 *O arquivo `index.html` funciona sem bibliotecas externas. Para testar localmente, basta abrir o arquivo em um navegador moderno.*

---

## 📁 Estrutura do projeto

```text
porsche-sales-dashboard/
├── index.html
└── README.md
