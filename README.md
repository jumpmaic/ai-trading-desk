# AI Trading Desk

**Uma IA consegue decidir quando comprar, vender ou ficar em caixa e, depois dos custos, superar 120% do CDI sem ultrapassar o limite de risco?**

Davi e Lucas investigam essa pergunta com dados históricos de criptoativos e dinheiro simulado. A versão 3.0.2 reúne a pesquisa, os resultados e as ferramentas de verificação. O projeto não envia ordens reais.

| Estratégias ativas avaliadas | Aprovadas | Próxima decisão |
|:---:|:---:|---|
| **36** | **0** | Como testar decisões registradas antes de conhecer o resultado? |

[Como funciona](#como-funciona) · [Resultados](#resultados) · [Próximos passos](#proximos-passos) · [Guia técnico](#guia-tecnico)

**[Baixar o projeto completo em ZIP](AI-Trading-Desk-3.0.2.zip)** · 188 arquivos com código, tabelas, relatórios e guias. Extraia o arquivo e abra `docs/01-visao-geral.md` para iniciar a leitura.

## 01 · Por que estudar isso?

Imagine que uma moeda suba 20% depois de um sinal de compra. Se a carteira não conseguir vender pelo preço observado, esse ganho na tela pode desaparecer. Para avaliar a decisão, precisamos saber quanto foi possível comprar e vender, o que sobrou depois dos custos e quanto a carteira chegou a perder no caminho.

## 02 · O que seria um bom resultado?

A equipe compara o retorno em reais com uma meta baseada no CDI, uma referência de juros no Brasil. A estratégia precisa superar essa meta e respeitar os limites de risco. Uma única operação lucrativa não responde à pergunta da pesquisa.

<a name="como-funciona"></a>
## 03 · Como funciona a simulação?

A cada instante do histórico, a regra usa os dados disponíveis até aquele momento e decide quanto manter em cada ativo. O simulador estima o efeito das negociações na carteira. No fim, a equipe compara o resultado com a referência do mesmo período.

## 04 · Como as partes se conectam?

```mermaid
flowchart TD
    A["Dados históricos de mercado"] --> B["Regra de decisão"]
    B --> C["Posição desejada ou caixa"]
    C --> D["Simulação de compra e venda com custos"]
    D --> E["Carteira virtual em reais"]
    E --> F["Retorno e queda máxima"]
    G["Meta de 120% do CDI e limites de risco"] --> H["Avaliação"]
    F --> H
    H --> I["Relatório e questões em aberto"]
```

## 05 · Onde entra a IA?

Hoje, o gestor e seis perfis de IA ajudam a desenvolver e revisar a pesquisa. Eles dividem tarefas de engenharia, análise quantitativa, mercados cripto, execução de tarefas e duas formas de revisão independente. A equipe ainda precisa demonstrar se uma IA consegue gerir a carteira em um período novo. As 36 estratégias avaliadas eram regras de negociação.

## 06 · O que foi testado?

O estudo comparou 36 estratégias ativas e três carteiras passivas. Entre as hipóteses estavam seguir uma tendência de preço e identificar pressão compradora. O teste final usou dados de **1º de dezembro de 2025 a 30 de novembro de 2026**.

## 07 · Como o risco é medido?

A queda máxima mostra quanto a carteira perdeu entre um pico e o menor valor seguinte, antes de se recuperar. Com um limite de 25%, uma carteira que chegou a R$ 100 e depois caiu para R$ 73 ultrapassou o limite, mesmo que tenha encerrado o ano em alta.

<a name="resultados"></a>
## 08 · Por que a melhor regra foi reprovada?

A regra de tendência EWMAC aplicada a BTC, ETH e SOL ganhou dinheiro na simulação, mas falhou em duas comparações.

| Medida em reais | Simulação | Critério | Resultado |
|---|---:|---:|---|
| Retorno no período | 6,95% | Acima de 14,20% | Ficou 7,25 pontos percentuais abaixo da referência |
| Queda máxima | 26,84% | Até 25% | Ultrapassou o limite em 1,84 ponto percentual |

O retorno considera imposto hipotético e exclui despesas fixas. A queda máxima foi medida antes de imposto e despesas fixas. Os números descrevem uma simulação histórica.

## 09 · Como o projeto evoluiu?

| Etapa | O que mudou |
|---|---|
| 1 · Planejamento | A equipe definiu a meta e os critérios de rejeição. |
| 2 · Auditoria | Conferiu as fontes de dados e a viabilidade de simular as operações. |
| 2.5 · Estudo histórico | Testou as regras e registrou por que nenhuma foi aprovada. |
| 3.0 · Desenvolvimento | Organizou responsabilidades, memória das decisões e testes para revisar os resultados. |

<a name="proximos-passos"></a>
## 10 · Qual é o próximo passo?

O período final já foi analisado. Reajustar as regras com esses dados e testá-las novamente no mesmo intervalo não mostraria como elas se saem diante de dados novos.

A próxima proposta é registrar cada decisão **antes** de observar o resultado, usar caixa virtual e comparar custos e risco com a referência. Em Solana, falta demonstrar que seria possível vender as posições nas condições observadas. Essa etapa ainda não foi executada nesta versão.

<a name="guia-tecnico"></a>
## 11 · Como conferir o estudo?

Para revisar o exemplo, abra `outputs/Etapa-2.5/resultados/desempenho.csv` e procure a linha com `stage = test`, `group = A` e `kind = ew`. As colunas `net15`, `di120` e `dd_brl` mostram o retorno, a referência e a queda em frações. Multiplique por 100 para obter as porcentagens.

Para conferir os arquivos e executar os testes, use Python 3.11 ou superior na pasta que contém `desk.py`.

```sh
python -I -B -X utf8 desk.py verificar
python -I -B -X utf8 desk.py testar
```

Esses comandos verificam controles e testes locais. Recalcular a pesquisa completa exige dados externos.

## 12 · Glossário e fontes

- **CDI** é a referência de juros usada para comparar a carteira em reais.
- **EWMAC** é uma regra que compara duas médias de preço, uma mais sensível a mudanças recentes e outra mais lenta.
- **Liquidez** é a possibilidade de comprar ou vender uma quantidade pelo preço pretendido.
- **Período de teste** é o intervalo reservado para avaliar regras já definidas.


No ZIP, consulte estes documentos.

| Para consultar | Caminho |
|---|---|
| Visão geral e resultados | `docs/01-visao-geral.md` e `docs/02-resultados.md` |
| Verificação e contribuição | `docs/03-verificacao.md` e `docs/04-contribuicao.md` |
| Relatório do estudo | `outputs/Etapa-2.5/01-Relatorio.md` |
| Biblioteca e fontes | `docs/README.md` |
