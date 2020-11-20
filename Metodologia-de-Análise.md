# Carregamento de dados
Nessa etapa inicial as bibliotecas foram importadas e o _dataset_ carregado utilizando Pandas.

#### Dicionário de dados:
| Dado       | Descrição                                                                                                     |
|------------------------|---------------------------------------------------------------------------------------------------------------|
| Data                    | Data de solicitação de entrega à distribuidora                                   |
| Fornecedor          |  Nome da empresa fornecedora dos equipamentos                                                                    |
| Destino            | Estado de destino do respirador                                                       |
| Estado/Municipio               | tipo de unidade da federação que será o destino da entrega                                                                   |
| Tipo                     | Tipo do equipamento                                                                 |
| Quantidade                     | Unidades entregues                                |
| Valor             | Valor total da entrega em real                                                                  |
| Destinatario       | Entidade que recebeu o bem          |
| UF         |  UF de entrega                                 |
| Data de Entrega | Data de entrega no destinatário |


# Limpeza e Normalização
### O processo de limpeza e normalização seguiu os seguintes passos:

1) Normalizar a coluna "DESTINATARIO" para que informe apenas o município.

2) Normalizar a coluna "DATA DE ENTREGA" para o padrão dd/mm/YYYY

3) Eliminar linhas com alguma informação vazia.

4) Eliminar linhas duplicadas nos dados das colunas

5) Normalizar os dados para um melhor entendimento.

6) Conversão da tipagem da coluna VALOR

# Formulação de Questões de Pesquisa
As questões foram formuladas através de uma análise inicial realizada na base de dados, tais perguntas foram refinadas no decorrer do trabalho. No total foram desenvolvidas 8 questões afim de explorar os dados, disponibilizadas [aqui.](https://github.com/icarocrespo/Analise-Distribuicao-Respiradores-BR/wiki/Quest%C3%B5es-de-pesquisa)

# Análise de Dados
No intuito de expor os resultados da análise de dados, foram gerados gráficos utilizando a biblioteca Matplotlib, foram desenvolvidos um total de 12 gráficos divididos em barras, barras horizontais, linhas e pizza.

