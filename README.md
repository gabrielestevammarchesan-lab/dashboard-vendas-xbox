# Dashboard de Vendas no Excel: Xbox Game Pass

Dashboard interativo no Excel que transforma uma base bruta de **295 assinaturas do Xbox Game Pass** em indicadores e gráficos para analisar o desempenho de vendas. Com **filtros por tipo de assinatura, plano e renovação automática**, todos os números e gráficos se atualizam juntos.

Projeto do Desafio de Projeto da DIO. O dashboard é o arquivo [`dashboard_vendas_xbox.xlsx`](dashboard_vendas_xbox.xlsx).

![Dashboard com todos os filtros](images/dashboard_todos.png)

## Os dados utilizados

A base é a disponibilizada pela DIO nos materiais de apoio do desafio. Ela tem **295 assinaturas iniciadas entre 01/01/2024 e 16/12/2024**, com valores em **dólar (US$)**. Está na aba **Base**, como uma tabela do Excel (`tb_assinaturas`).

| Coluna | Significado |
|---|---|
| `Subscriber ID` / `Name` | Identificação do assinante |
| `Plan` | Plano: **Core** (US$ 5), **Standard** (US$ 10) ou **Ultimate** (US$ 15) |
| `Start Date` | Data de início da assinatura |
| `Auto Renewal` | Renovação automática (Yes/No) |
| `Subscription Price` | Preço do plano |
| `Subscription Type` | Tipo: Monthly, Quarterly ou Annual |
| `EA Play Season Pass` / `...Price` | Se comprou o passe EA Play e o valor (US$ 30) |
| `Minecraft Season Pass` / `...Price` | Se comprou o passe Minecraft e o valor (US$ 20) |
| `Coupon Value` | Desconto do cupom |
| `Total Value` | Valor final = plano + passes − cupom |
| `Month` | **Coluna que criei:** `=MÊS(D2)`, usada no gráfico mensal |

**Tratamento feito:** na coluna `EA Play Season Pass Price`, quem não comprou o passe vinha com `"-"` (texto). Troquei por **0** para a coluna ser 100% numérica e poder ser somada.

## Perguntas de negócio

As quatro perguntas trabalhadas na aula são respondidas na aba **Cálculos**, sobre a base inteira:

| Pergunta | Resposta |
|---|---|
| 1. Qual o faturamento total dos planos **anuais**? | **US$ 1.754** |
| 2. E separado por renovação automática? | **US$ 1.537** com renovação e **US$ 217** sem |
| 3. Qual o total de vendas do **EA Play Season Pass**? | **US$ 2.940**, todo no plano Ultimate |
| 4. Qual o total de vendas do **Minecraft Season Pass**? | **US$ 3.880**: US$ 1.920 no Standard e US$ 1.960 no Ultimate |

**Conferência com a planilha do Expert:** as tabelas dinâmicas das perguntas 2 a 4 na planilha resolvida estavam filtradas em *Monthly*. Com o filtro **Mensal** no meu dashboard, os números são **idênticos**: US$ 747 e US$ 2.824 por renovação, US$ 1.350 de EA Play e US$ 900 + US$ 900 de Minecraft. Também conferi todos os totais da base em Python (pandas), e eles bateram.

## O que o dashboard mostra

**8 indicadores (KPIs):** faturamento, número de assinaturas, ticket médio, descontos com cupom, receita do EA Play, receita do Minecraft, % com renovação automática e mês de maior faturamento.

**5 gráficos:** faturamento por mês, por plano, por tipo de assinatura e por renovação automática, além da receita dos season passes por plano.

**3 filtros**, com lista suspensa: tipo de assinatura (Todos, Mensal, Trimestral ou Anual), plano (Todos, Core, Standard ou Ultimate) e renovação automática (Todos, Sim ou Não).

Exemplo com o filtro **Anual**: os KPIs e os gráficos passam a mostrar só os planos anuais.

![Dashboard filtrado por planos anuais](images/dashboard_filtro_anual.png)

## Como funciona por dentro

```
Base (tabela com os dados)  →  Cálculos (fórmulas que respeitam os filtros)  →  Dashboard (KPIs e gráficos)
```

1. **Filtros:** cada filtro do Dashboard é uma célula com **validação de dados em lista**. Na aba Cálculos, um PROCV traduz a escolha para o valor da base (por exemplo, "Mensal" vira "Monthly"). **"Todos" vira o curinga `*`**, que aceita qualquer valor.
2. **Cálculos:** todos os números usam **SOMASES** e **CONT.SES** com os três filtros:
   ```
   =SOMASES(b_total; b_tipo; f_tipo; b_plano; f_plano; b_renov; f_renov)
   ```
   Assim, com os filtros em "Todos", a fórmula soma tudo. Com um filtro escolhido, ela soma só o que corresponde.
3. **Intervalos nomeados:** as colunas da base (`b_total`, `b_tipo`, `b_plano`, `b_renov`, `b_mes`, `b_cupom`, `b_ea_valor` e `b_mine_valor`), os filtros (`f_tipo`, `f_plano` e `f_renov`) e os KPIs (`k_faturamento`, `k_ticket`...) têm nomes. Isso deixa as fórmulas legíveis.
4. **Gráficos:** apontam para as tabelas de resumo da aba Cálculos, então se atualizam sozinhos.

> **Por que fórmulas em vez de tabela dinâmica com segmentação?** O Expert usou tabelas dinâmicas e segmentações de dados. Eu fiz os filtros com validação de dados e SOMASES. O resultado é o mesmo, e cada número fica rastreável até a fórmula que o calcula.

## Principais insights (todos os filtros em "Todos")

- **O plano Ultimate gera 71% do faturamento** (US$ 5.388) com só um terço das assinaturas: é ele que concentra os passes.
- **O EA Play só é vendido no Ultimate**, e o **Minecraft divide-se quase igualmente** entre Standard e Ultimate.
- **As assinaturas mensais respondem por 47% do faturamento.**
- **Os cupons somam US$ 2.122**, cerca de **22% do valor bruto** (US$ 9.755 antes dos descontos).
- **Janeiro e fevereiro tiveram poucas vendas** (US$ 65 e US$ 82). De março a novembro, o faturamento ficou estável, entre US$ 770 e US$ 832 por mês. **Dezembro é parcial**, porque a base vai até 16/12.
- **Nos planos anuais, 85% das assinaturas têm renovação automática**, contra 50% na base toda.

## Como reproduzir

1. Baixe o [`dashboard_vendas_xbox.xlsx`](dashboard_vendas_xbox.xlsx) e abra no Excel.
2. Na aba **Dashboard**, clique numa das três células de filtro e escolha uma opção. Tudo se atualiza na hora.
3. Para ver as fórmulas, vá à aba **Cálculos**. Os dados estão na aba **Base**.
4. O Dashboard é protegido, sem senha, para não apagar fórmulas sem querer. Para editar, use **Revisão → Desproteger Planilha**.

**Para montar do zero com a mesma lógica:**
1. Coloque a base numa tabela e crie a coluna `Month` com `=MÊS([@[Start Date]])`.
2. Dê nomes às colunas usadas (**Fórmulas → Definir Nome**).
3. Crie as células de filtro com **Validação de Dados → Lista**.
4. Monte as tabelas de resumo com **SOMASES** e **CONT.SES** usando os filtros.
5. Insira os gráficos a partir dessas tabelas e organize o layout: esconda as linhas de grade e use cartões para os KPIs.

## Estrutura do repositório

```
├── dashboard_vendas_xbox.xlsx   o dashboard (abas Dashboard, Cálculos e Base)
├── images/                      prints do dashboard e da aba Cálculos
└── README.md
```

> Os prints foram gerados exportando a planilha para PDF no LibreOffice. No Excel, o visual é o mesmo, mas as fontes dos gráficos podem mudar um pouco.
