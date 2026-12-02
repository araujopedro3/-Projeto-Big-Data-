# Busca de dados em escala: algoritmos, Spark e qualidade de chaves

Trabalho da disciplina **Introdução ao Big Data** (Engenharia de Software, UNIVEL). Ele responde a uma pergunta prática: **qual estratégia de busca uma empresa deve adotar para localizar pedidos em uma base que cresce além da memória de uma máquina?**

Os dois notebooks rodam no **Google Colab** e documentam o método, os resultados e as limitações de cada medição.

## Conteúdo

| Notebook | Tema |
|---|---|
| [`Analise_de_Desempenho.ipynb`](Analise_de_Desempenho.ipynb) | Parte 1: comparação de algoritmos de busca e limite de memória |
| [`Parte2_Busca_em_Escala_.ipynb`](Parte2_Busca_em_Escala_.ipynb) | Parte 2: Spark, índice hash e qualidade das chaves |

## Parte 1: análise de desempenho

- Implementação e comparação da busca **sequencial**, do **Jump Search** e da **busca binária**.
- Medição de **tempo por consulta** e de **número de comparações** em pior caso e caso médio, com tamanhos crescentes de N.
- Comparação com a teoria: Θ(N), Θ(√N) e Θ(log N).
- Custo de ordenar os dados antes de buscar e cálculo de **quantas consultas são necessárias** para compensar a ordenação.
- Ensaio do **limite de memória RAM** do Colab, alocando blocos de 256 MiB até o ponto de falha.
- Relação do problema com os 5 Vs do Big Data e com a hierarquia DIKW.

## Parte 2: busca em escala

1. **Ponto de ruptura:** retoma o limite de memória da parte 1 e explica por que a busca em memória falha antes dele.
2. **Spark:** busca com PySpark acima da ruptura. O notebook declara o limite: no Colab o Spark roda em modo local, em uma única máquina, então isso demonstra processamento por partições e **não** um cluster.
3. **Índice hash** (simulando um banco chave-valor) comparado com Jump e Binária, com custo de construção, custo por consulta e **ponto de equilíbrio**.
4. **Inserção diária de pedidos:** custo de manter cada estrutura atualizada.
5. **Dados reais e sujos:** perfil da coluna de chave, casos em que a busca falha ou devolve o registro errado e um **pipeline ETL** (extrair, normalizar, validar, rejeitar e carregar) com duplicatas tratadas e todas as decisões registradas.
6. **Painel de decisão** com os números medidos para embasar a recomendação ao gestor de TI.

## Tecnologias

Python, NumPy, Pandas, Matplotlib, PySpark, `timeit`, Google Colab.

## Como executar

1. Abra o notebook pelo botão **Open in Colab** no início do arquivo.
2. Execute as células **em ordem**.
3. Quando o notebook pedir, envie o arquivo solicitado: `casos_oficiais.zip` na parte 1 e `dados_vendas_sujos.csv` na parte 2. Esses arquivos não estão neste repositório.

## Observação sobre os resultados

Os tempos dependem da máquina e da sessão do Colab. Por isso o notebook registra o ambiente de cada execução e separa o que foi **medido** do que é **projeção** a partir dos tempos medidos.

## Autor

Pedro Araújo, estudante de Engenharia de Software (UNIVEL).
