# Base-estudar-langGraph-Notebook-LM
Desafio do curso da Dio - Bootcamp Bradesco; de como utilizar Inteligência Artificial, Dados e Cibersegurança para construir soluções modernas e alinhadas às principais demandas do mercado

Contexto e Objetivos: 
Assunto de interesse é langGraph porque estou criando um software de precificação para recém formados em áreas como odontologia, veterinaria, fisioterapia, etc. Em que esses users entraram em contato com uma plataforma de IA e respondem algumas perguntas fornecendo dados para que se possa calcular o preço final do serviço.

Fontes: 
https://www.youtube.com/watch?v=jGg_1h0qzaM&t=26s
https://www.youtube.com/playlist?list=PLfaIDFEXuae16n2TWUkKq5PgJ0w6Pkwtg
https://www.youtube.com/playlist?list=PLhhO7g8ucBH4HCuH8BJK3gxOX7UjbuqU7

Engenharia de Prompts:
Vamos construir uma arquitetura de nodes que gerencie uma conversa do node atendente com um user a fim de reter informações baseada em um catalogo que usamos como molde da arquitetura. a fim de precificar um serviço. catalogo: quanto é o aluguel da sala comercial? resposta: R$300,00/mês; quantas horas de serviço? 6 horas; Materiais usados? seringa, luva, tesoura, ... ; entrega a resposta em json válido.
RESPOSTA DA IA: Para construir essa arquitetura no LangGraph, podemos nos basear no modelo de "Arquitetura Cognitiva para Precificação Inteligente" apresentado nas fontes, que utiliza módulos especializados para conduzir a conversa e validar dados
.
Aqui está uma proposta de arquitetura de nodes para gerenciar a conversa e reter as informações do catálogo, entregando o resultado em JSON:
1. Definição do Estado (State)
O primeiro passo é definir um TypedDict que servirá como a "memória" compartilhada entre os nodes
. Este estado armazenará o histórico de mensagens e as informações que precisamos extrair
:
mensagens: Lista de interações
.
aluguel_sala: Valor do aluguel.
horas_servico: Quantidade de horas.
materiais_usados: Lista de materiais (seringa, luva, etc.).
dados_completos: Um booleano para controle do fluxo
.
2. Arquitetura de Nodes
A estrutura será composta pelos seguintes nodes funcionais
:
Node Atendente: Este node é o ponto de interação com o usuário. Ele verifica no State quais informações ainda faltam (baseado no seu molde de catálogo) e gera uma pergunta por vez para não sobrecarregar o usuário
.
Node Análise Conversacional: Após a resposta do usuário, este node atua como um extrator de entidades. Ele identifica intenções e mapeia as informações relevantes para atualizar o estado (ex: identifica "300 reais" como o valor do aluguel)
.
Node Validação de Dados: Verifica se todas as regras de negócio foram atendidas e se o formato dos dados está correto
. Ele decide se o fluxo deve continuar pedindo informações ou se já pode avançar para a precificação
.
3. Orquestração do Fluxo (Grafo)
O fluxo será orquestrado por um StateGraph com uma borda condicional (conditional edge)
:
Início -> Node Atendente.
Node Atendente -> Usuário responde -> Node Análise.
Node Análise -> Node Validação.
Borda Condicional (Decisão):
Se informações insuficientes: O fluxo retorna para o Node Atendente para pedir o dado faltante (looping)
.
Se informações suficientes: O fluxo segue para o node final de saída
.
4. Entrega da Resposta em JSON
Ao final do fluxo, quando a validação confirmar que todos os campos do catálogo (aluguel, horas e materiais) foram preenchidos, o sistema deve formatar a saída. No LangGraph, isso pode ser feito configurando o node final para retornar um objeto estruturado
.
Exemplo do JSON de saída esperado:
{
  "servico": {
    "aluguel_sala": "R$ 300,00/mês",
    "horas_servico": 6,
    "materiais": ["seringa", "luva", "tesoura"],
    "status": "informacoes_retidas"
  }
}
Esta abordagem garante que o agente mantenha o contexto durante toda a conversa, focando apenas nos dados necessários para a precificação, conforme o modelo de "Atendimento Inteligente" das fontes

