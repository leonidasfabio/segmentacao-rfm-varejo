# Segmentação RFM de clientes de varejo

Segmentação de 100 mil clientes de um varejo multicanal por **Recência, Frequência e Valor (RFM)**, com 1,82 milhão de compras entre 2018 e 2024. O resultado são oito segmentos, cada um com perfil, ação recomendada e prioridade, e uma lista de clientes pronta para a área de negócio.

**Principal achado:** Campeões e Perdidos de valor concentram **61% do valor** da base segmentada, e um desses dois grupos já parou de comprar há cerca de 1.000 dias.

![Resumo executivo](reports/img/resumo_executivo.png)

## Problema de negócio

A empresa vende em loja física, app, site, WhatsApp e telefone, e trata todos os clientes da mesma forma. A pergunta é: **quem sustenta a receita, quem está deixando de comprar e onde agir primeiro?**

## Dados

| Item | Valor |
|---|---|
| Linhas (compras) | 1.817.367 |
| Clientes | 100.000 |
| Período | 28/01/2018 a 30/12/2024 |
| Colunas | 23 (cadastro, compra, pagamento, fidelidade, satisfação) |
| Colunas usadas no RFM | `id_cliente`, `data_compra`, `valor_compra` |

A base não está no repositório. Veja [data/README.md](data/README.md).

## Metodologia

| Etapa | Decisão | Efeito |
|---|---|---|
| Valores ausentes | Nenhum nas três colunas do RFM | Nenhuma linha removida |
| Duplicados | Mesmo cliente, data e valor: mantida a 1ª ocorrência | 5.436 linhas removidas (0,3%) |
| Compras de valor zero | Removidas | 926 compras (922 clientes) |
| Outliers | Cliente com alguma compra acima de R$ 1.000 sai do RFM e forma um grupo à parte | 9.905 clientes (9,9%) |
| Cliente de maior frequência | Removido (regra da primeira rodada) | 1 cliente |
| Data de referência | Dia seguinte à última compra | 31/12/2024 |
| Notas R, F e M | Quintis (1 a 5, 5 é sempre a melhor); recência invertida; `rank(method="first")` para desfazer empates | ~18 mil clientes por nota |
| Segmentos | Regras em cascata com R e F | 8 segmentos, 90.094 clientes |

### Por que não usar o limite do boxplot para os outliers

![Análise de outliers](reports/img/deck_outliers.png)

Pelo critério Q3 + 1,5 × IQR (R$ 364,64), 8,3% das compras, 37,4% do valor e **44% dos clientes** seriam outliers. As compras altas se concentram em categorias caras: eletrônicos são 27,3% das compras acima do limite e 4,9% da base. Um corte estatístico, aqui, marcaria como exceção o comportamento normal dessas categorias. Por isso foi adotado um **corte de negócio em R$ 1.000**: quem fez ao menos uma compra acima desse valor sai do RFM, com todas as compras, e vira um grupo próprio (conta-chave ou investigação de erro de registro).

### Regras dos segmentos

As condições são testadas em ordem; o cliente fica no primeiro segmento que atender.

| Segmento | Regra |
|---|---|
| Campeões | R ≥ 4 e F ≥ 4 |
| Leais | R ≥ 3 e F ≥ 4 |
| Novos / promissores | R ≥ 4 e F ≤ 2 |
| Precisam de atenção | R = 3 e F < 4 |
| Em risco | R = 2 e F ≥ 3 |
| Perdidos de valor | R = 1 e F ≥ 3 |
| Hibernando | R ≤ 2 e F ≤ 2 |
| Outros | Demais casos |

## Resultados

| Segmento | Clientes | % clientes | % valor | Recência média (dias) | Compras por cliente |
|---|---:|---:|---:|---:|---:|
| Campeões | 14.534 | 16,1 | 34,5 | 35 | 29,7 |
| Perdidos de valor | 14.470 | 16,1 | 26,4 | 1.002 | 34,4 |
| Em risco | 8.903 | 9,9 | 10,3 | 508 | 25,5 |
| Outros | 8.017 | 8,9 | 8,0 | 49 | 15,2 |
| Precisam de atenção | 14.003 | 15,5 | 6,7 | 141 | 8,6 |
| Hibernando | 12.665 | 14,1 | 5,3 | 514 | 5,6 |
| Novos / promissores | 13.487 | 15,0 | 4,8 | 54 | 5,6 |
| Leais | 4.015 | 4,5 | 4,0 | 140 | 27,8 |

![Painel de segmentação](reports/img/painel_visao_geral.png)

### Insights

- **Perdidos de valor é o maior alvo de recuperação:** 16% dos clientes e 26% do valor, com a maior frequência da base, parados há cerca de 1.000 dias. Têm a menor satisfação (4,9) e o menor score de fidelidade (34).
- **Em risco já recebe desconto (16%) e mesmo assim se afasta:** com satisfação de 6,4, o problema parece ser a experiência, não o preço.
- **Campeões são o cliente da loja física:** maior renda e maior fidelidade; 75% têm ao menos uma compra acima de R$ 364,64, então parte do valor vem de poucas compras altas.
- **Leais são outro público:** jovens (mediana de 25 anos), ticket de R$ 73, compram pelo app e pagam com Pix.
- **Outros são clientes recentes com boa satisfação**, a um passo de virar Leais ou Campeões.

## Recomendações

![Ações por segmento](reports/img/deck_acoes.png)

| Prioridade | Segmento | Ação |
|---:|---|---|
| 1 | Perdidos de valor | Reativação ativa e pessoal, começando pelos de maior valor; piloto com grupo de controle antes de escalar |
| 2 | Em risco | Contato rápido e personalizado; investigar a insatisfação antes de dar desconto |
| 3 | Outros | Levar a Leais ou Campeões com programa de fidelidade e venda cruzada |
| 4 | Campeões | Proteger a relação sem aumentar desconto |
| 5 | Leais | Estimular cestas maiores (combos) |
| 6 e 7 | Precisam de atenção, Novos | Convidar ao programa de fidelidade nas primeiras compras |
| 8 | Hibernando | Só campanha automática e barata |
| à parte | Compra acima de R$ 1.000 | Tratar como conta-chave e verificar se as compras são reais |

## Entregáveis

| Arquivo | Conteúdo |
|---|---|
| [notebooks/01_eda_rfm.ipynb](notebooks/01_eda_rfm.ipynb) | Exploração, limpeza, decisão sobre outliers, RFM, segmentos, perfil, insights e ressalvas |
| [notebooks/02_lista_clientes_segmentos.ipynb](notebooks/02_lista_clientes_segmentos.ipynb) | Mesmo processo, parametrizado e com checagens (`assert`); gera a lista de clientes com segmento, ação e prioridade |
| [reports/apresentacao_negocio.html](reports/apresentacao_negocio.html) | Apresentação para a área de negócio |
| [reports/resumo_executivo.html](reports/resumo_executivo.html) | Versão executiva em uma página |
| [reports/painel_segmentacao.html](reports/painel_segmentacao.html) | Painel interativo por segmento |

Os arquivos HTML abrem no navegador (baixe o arquivo e abra localmente).

## Como executar

```bash
git clone https://github.com/leonidasfabio/segmentacao-rfm-varejo.git
cd segmentacao-rfm-varejo
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
```

1. Coloque a base em `data/base_segmentacao_treinamento_v2.csv`.
2. Abra os notebooks a partir da pasta `notebooks/` e execute em ordem.
3. O notebook 02 grava a lista de clientes, o resumo dos segmentos e os clientes fora da segmentação em `outputs/`.

## Limitações

- O corte de R$ 1.000 é uma leitura de negócio e deve ser validado com a área comercial.
- Os segmentos usam só R e F. Dentro de Perdidos de valor há clientes de valores muito diferentes; incluir M nas regras é o próximo passo.
- A faixa R = 1 (902 a 1.241 dias) vem da distribuição da base, não de uma regra de negócio sobre quando um cliente está perdido.
- As diferenças de canal, produto, desconto e pagamento descrevem quem é cada segmento, não a causa do comportamento.
- Os valores do grupo de compra acima de R$ 1.000 na apresentação (≈ R$ 81 mi) são aproximados, calculados por diferença.

## Estrutura

```
segmentacao-rfm-varejo/
├── data/            base (não versionada) e dicionário de dados
├── notebooks/       análise (01) e lista para o negócio (02)
├── outputs/         arquivos gerados pelo notebook 02 (não versionados)
├── reports/         apresentação, resumo executivo, painel e imagens
├── requirements.txt
└── README.md
```

## Tecnologias

Python, pandas, NumPy, Matplotlib, seaborn, Jupyter.

## Autor

Fabio Leonidas — [LinkedIn](https://www.linkedin.com/in/fabioleonidas/)

Projeto desenvolvido na mentoria de Ciência de Dados com Karel Montero Rey.
