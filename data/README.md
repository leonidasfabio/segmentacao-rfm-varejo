# Dados

A base não está no repositório: o arquivo tem cerca de 290 MB (acima do limite de 100 MB do GitHub) e traz nome e cidade de clientes.

Para executar os notebooks, coloque o arquivo nesta pasta com o nome:

```
data/base_segmentacao_treinamento_v2.csv
```

Os resultados salvos nos notebooks, na apresentação e no painel foram gerados com essa versão da base. Outra versão do arquivo, com as mesmas colunas, produz segmentos diferentes.

## Estrutura da base

Base de treinamento de um varejo multicanal: uma linha por compra, 1.817.367 linhas, 100.000 clientes, compras de 28/01/2018 a 30/12/2024.

| Coluna | Descrição |
|---|---|
| `id_cliente` | Identificador do cliente |
| `nome_cliente` | Nome do cliente |
| `sexo` | Sexo |
| `idade` | Idade |
| `estado_civil` | Estado civil |
| `renda_mensal` | Renda mensal (R$) |
| `cidade` | Cidade |
| `estado` | Estado |
| `canal_compra` | Canal da compra (loja física, app, site, WhatsApp, telefone) |
| `categoria_produto` | Categoria do produto comprado |
| `valor_compra` | Valor da compra (R$) |
| `score_fidelidade` | Score de fidelidade |
| `data_compra` | Data da compra |
| `metodo_pagamento` | Forma de pagamento |
| `tempo_cliente` | Tempo como cliente (meses) |
| `desconto_medio` | Desconto médio (%) |
| `participa_programa_fidelidade` | Participa do programa de fidelidade (Sim/Não) |
| `resposta_campanha_marketing` | Respondeu a campanha de marketing (Sim/Não) |
| `satisfacao_cliente` | Nota de satisfação |
| `canal_preferido` | Canal preferido do cliente |
| `n_itens_por_compra` | Número de itens na compra |
| `classe_socioeconomica` | Classe socioeconômica |
| `dispositivo_utilizado` | Dispositivo usado na compra |

O RFM usa só três colunas: `id_cliente`, `data_compra` e `valor_compra`. As demais servem para descrever os segmentos.
