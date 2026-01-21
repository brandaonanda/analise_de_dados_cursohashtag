Atividade realizada no curso rápido de Análise de Dados com Python pela empresa Hashtag Treinamentos 
Consiste em resolver um Case onde é dito que fui contratada para fazer um projeto de dados a fim de resolver uma problemática da empresa que é que ela tem 50 mil clientes mas a empresa percebeu que da sua base total de clientes, a maioria são de clientes inativos, ou seja, que já cancelaram o serviço.
O projeto de dados visa entender os cancelamentos e definir novas estratégias para evitar novos cancelamentos e até revertê-los.

Foi recebida uma base de dados de de clientes com suas informações para desenvolver o projeto.

A seguir estão as anotações da aula com a base do algoritmo desenvolvidos

Antes de tudo, é preciso descrever o passo a passo do projeto e traduzí-lo para python.

#Passo a passo do projeto
    #Passo 1: Abrir a base de dados (importar a base de dados)
        #biblioteca pandas, openpyxl, ipykernel, nbformat e o plotyly

    # pip install pandas openpyxl nbformat ipykernel plotly
    
    # pandas - uso em dados
    # openpyxl - faz o pandas trabalhar também com excel
    # nbformat e ipykernel - usados em arquivos .ipynb para rodas código com graficos e afins, em cada trecho do codigo
    # plotly - plotar gráficos

  #import pandas as pd 
  #pd é um apelido, para economizar tempo no código

  #criar variável "tabela" para ler e armazenar no python as informações da base de dados cancelamento.csv

  tabela = pd.read_csv("cancelamentos.csv") #para ler um arquivo em outra pasta, que não a raiz do código, tem que colocar o caminho inteiro do arquivo (endereço local), ou,   se tiver na internet, colocar o link

  #dataframe = tabela do pandas

  #print(tabela) para arquivos .py e display(tabela) para arquivos .ipynb


#Passo 2: Visualizar a base de dados
        # entender as informações disponíveis
        # possíveis erros/problemas na base de dados (formatação, e afins)

  #informações que não te ajudam, te atrapalham
        # a coluna de CustomerID nao ajuda em nada, tratar
        
  #novo valor de "tabela" será o valor antigo, sem a coluna CustomerID
  tabela = tabela.drop(columns="CustomerID") 

  #lista_colunas = ["CustomerID", "idade"] - caso queira mais de uma coluna

#Passo 3: Corrigir os problemas da base de dados (tratamento de dados)
    #valores em formatos errados
    #informações vazias

  #visualizar as informações da base de dados
    #todas as colunas
    #os tipos de dados (Dtype)
    #valores não nulos (Non-Null Count)

  display(tabela.info()) #verificando
    #valores em formatos errados (ok)
    #informações vazias (5 linhas com informação vazia dentro de 50000 linhas, excluir as 5 linhas)

  tabela = tabela.dropna() #novo valor de tabela que exclui as linhas com valores vazios e as exclui

  display(tabela.info()) #re-verificando

#Passo 4: Análise inicial (entender quantos clientes cancelaram)

  #quantidade: quantos clientes cancelaram (quantos clientes = 1.0) e quantos clientes não cancelaram (cliente = 0.0)
  display(tabela["cancelou"].value_counts()) #dentro de display pra conseguir visualizar

  #porcentagem:
  display(tabela["cancelou"].value_counts(normalize=True)) #para aparecer em porcentagem (%) tem que formatar o número, que só é recomendado ao final do projeto

  #aparecer em porcentagem (%)
  #display(tabela["cancelou"].value_counts(normalize=True)).map("{:.1%}".format))


#Passo 5: Análise detalhada (entender a causa do cancelamento, entender como casa coluna impacta no cancelamento)

  #mini dashboards e mais visuais
  import plotly.express as px #mini dashboards e mais visuais

  #todo gráfico no pyhton é criado em duas etapas
    #cria o gráfico
    #histograma mostra, em y, a quantidade, por padrão, faltando escolher o que mostrar no eixo x ("cancelou")
    #px.histogram(tabela, x="cancelou") -> vai fazer um gráfico de histograma da variável tabela, com x sendo a coluna "cancelou"
  #coluna = "duracao_contrato" mas quero para todas as colunas
  for coluna in tabela.columns: #para cada coluna na tabela (colunas):
    grafico = px.histogram(tabela, x=coluna, color="cancelou", text_auto=True) 

  #exibe o gráfico
  grafico.show()


RESUMO DA SITUAÇÃO ATUAL

todo mundo do contrato mensal cancelou o serviço
    ideia: dar desconto no contrato anual, trimestral..
praticamente todo mundo que ligou para o call center mais de 4 vezes, cancelou
    ideia: melhorar resposta no call center
      se o cliente ligar 3 vezes, alerta vermelho e equipe especialista entra em contato
se o cliente atrasar mais de 20 dias de pagamento, cliente cancela
    ideia: alerta vermelho e equipe entrar em contato com o cliente se atrasar 15 dias o pagamento

------- Cancelamento total = 56%

SE RESOLVER ESSAS 3 QUESTÕES

  #filtrar a base de dados

  #duracao_contrato -> diferente de Monthly
  
  #tabela = tabela[filtro/condição]
  condicao = tabela["duracao_contrato"]!="Monthly"
  tabela = tabela[condicao]
  
  -cancelamento cai pra 46%


  #ligacoes_callcenter-> menores ou iguais a 4
  
  condicao = tabela["ligacoes_callcenter"]<=4
  tabela = tabela[condicao]
  
  -cancelamento cai pra 26%

  #dias_atraso-> menores ou iguais a 20
  
  condicao = tabela["dias_atraso"]<=20
  tabela = tabela[condicao]
  -cancelamento cai pra 18%

RESOLVENDO -- Cancelamento vai de 56% para 18%





