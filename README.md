# Centro Inteligente de Monitoramento de Ativos Rodoviários

Challenge 2026 - Motiva + FIAP | Pesquisa e proposta da Sprint 1

[Repositório no GitHub](https://github.com/rdlach/fiap-fase4-enterprise-challenge-sprint-1)

## Integrantes

A equipe não possui nome próprio. Sua identificação é feita pelos integrantes e respectivos RMs:

| Integrante | RM |
| --- | --- |
| Ronei Davi Lach | RM575354 |
| Gabriel Hampel Meireles | RM574600 |
| José Roberto Zendron | RM575414 |
| Roberto Kenji Iuvata | RM574361 |
| David Silva | RM575885 |

## Situação do projeto e navegação

Este README reúne a pesquisa das três frentes, os critérios de decisão e o plano da próxima Sprint. O repositório contém documentação, diagrama e resumos de dados simulados. O protótipo descrito para a Sprint 2 ainda não foi implementado.

- [Explicação de busca, ordenação, repetições, condicionais e funções](#36-aplicação-de-busca-ordenação-repetições-condicionais-e-funções).
- [Plano da Sprint 2](#8-plano-proposto-para-a-sprint-2) e [backlog com critérios de aceitação](docs/backlog-sprint-2.md).
- [PDF da pesquisa](docs/pesquisa-sprint-1.pdf) e [Word editável para impressão](docs/pesquisa-sprint-1.docx).
- [Dados simulados e dicionário dos campos](dados/README.md).
- [Revisão e preparação da entrega](docs/revisao-e-entrega.md).
- [Diagrama em imagem](assets/arquitetura-cma.png) e [fonte editável](assets/arquitetura-cma.mmd).

## 1. Introdução e objetivo

Uma câmera pode estar conectada e transmitir uma imagem congelada. Um painel pode receber um aviso de bloqueio enquanto parte das letras permanece apagada. Um sensor pode enviar dados no horário previsto e, ainda assim, deixar de contar veículos de uma faixa. Por isso, a manutenção precisa verificar a comunicação com os equipamentos e a qualidade do serviço prestado.

O Challenge Motiva + FIAP propõe um Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA) para reunir medições, alarmes, inspeções e históricos de manutenção. Com esses dados, a equipe deve conseguir identificar sinais de piora e decidir qual equipamento atender primeiro. O Centro de Controle Operacional (CCO) acompanha a rodovia e coordena o atendimento às ocorrências. O CMA deve ajudar a manter os equipamentos que o CCO utiliza. [1, 2]

Em outubro de 2026, a ANTT informou que o centro visitado na Motiva reunia imagens de 3.356 câmeras e registrava aproximadamente 4 mil ocorrências operacionais por dia. Esse número inclui situações na via e atendimentos aos usuários. A publicação não fornece uma contagem diária de falhas dos equipamentos. [3]

A pesquisa segue as escolhas Frente 1-A, Frente 2-C e Frente 3-A. Os três tipos de equipamento selecionados são utilizados em uma mesma operação da empresa. A Motiva Autoban divulgou uma estrutura composta por 110 câmeras de CFTV, 31 painéis fixos de mensagens e 37 sistemas analisadores de tráfego. Esses dados referem-se à Autoban. [4]

### Origem dos dados

| Origem | Uso na pesquisa |
| --- | --- |
| Enunciado e apresentação oficial | Problema, equipamentos, etapas do CMA e visualizações esperadas. [1, 2] |
| Publicações da Motiva e da ANTT | Contextualização da operação e descrição das funções dos equipamentos. [3-5] |
| IBM | Estratégias de manutenção corretiva, preventiva e preditiva. [6] |
| Dados simulados | Identificadores, locais, alarmes, inspeções, testes e índices de CFTV-01, PMV-01 e SAT-01. |
| Critérios acadêmicos propostos | Pesos, quantidade mínima de observações, limites de classificação e regras de prioridade. A aplicação operacional depende de validação. |

## 2. Frente 1-A - Análise dos equipamentos rodoviários

Os três ativos representam funções complementares. O CFTV permite observar a via, o PMV transmite orientações aos motoristas e o SAT mede o tráfego. A consequência de uma falha depende do serviço afetado, do local e da existência de uma alternativa. [2, 4, 5]

| Equipamento e função | Falhas possíveis | Sinais monitoráveis | Impacto operacional |
| --- | --- | --- | --- |
| CFTV - Circuito Fechado de Televisão. Transmite imagens ao CCO para observar a via, localizar ocorrências e apoiar o atendimento. | Interrupção da transmissão, imagem congelada, lente obstruída, perda de foco ou falha de movimentação nos modelos com esse recurso. | Horário do último quadro, duração das interrupções, atualização da imagem e inspeções de nitidez. | Demora na confirmação de acidentes ou localização de veículos parados, com maior consequência quando não há outra câmera cobrindo o ponto. |
| PMV - Painel de Mensagens Variáveis. Informa sobre acidentes, obras, bloqueios e condições adversas. | Falta de energia, perda de comunicação, falhas em módulos de LED ou mensagem desatualizada. | Horário do último comando, alimentação, conteúdo programado e confirmação da exibição correta e legível. | Aproximação de uma interdição sem orientação adequada ou uso de informação antiga pelo motorista. |
| SAT - Sistema de Análise de Tráfego. Mede circulação por faixa e, conforme o equipamento, contagem, velocidade e classificação de veículos. | Interrupção do envio, falha em uma faixa ou erro persistente de contagem. | Horário da última leitura por faixa, intervalos recebidos e diferença para uma contagem independente no mesmo ponto e período. | Volume de tráfego subestimado ou desatualizado, prejudicando a interpretação das condições da via. |

Um mesmo sinal pode ter causas diferentes. A imagem de uma câmera pode estar pouco nítida por sujeira na lente ou por neblina. Um SAT pode registrar zero veículos porque a pista está vazia. Se uma leitura esperada não chegar, será preciso verificar o sensor e a comunicação. Por isso, o CMA deve guardar o que foi observado, de onde veio a informação e como o problema foi confirmado.

### 2.1. Estratégias de manutenção

A manutenção corretiva atua sobre um defeito identificado. A preventiva realiza inspeções ou serviços segundo intervalos planejados. A preditiva acompanha a evolução da condição para antecipar uma possível falha e orientar a intervenção. [6]

| Ativo | Corretiva | Preventiva | Preditiva |
| --- | --- | --- | --- |
| CFTV | Substituir um conector com defeito confirmado e verificar o retorno da imagem ao CCO. | Limpar a lente, conferir vedação e cabos e testar foco em visitas programadas. | Antecipar inspeção quando as interrupções de transmissão se tornam mais longas e frequentes. |
| PMV | Reparar módulo de LED e exibir mensagem de teste para confirmar legibilidade. | Testar módulos, vedação e atualização das mensagens em intervalos definidos. | Acompanhar queda de luminosidade sob condições comparáveis e avaliar substituição antes de o aviso ficar ilegível. |
| SAT | Reparar o sensor da faixa com falha confirmada e verificar a contagem após o serviço. | Inspecionar conexões e comparar periodicamente as leituras com uma contagem independente. | Investigar diferença crescente em relação à referência para antecipar inspeção ou calibração. |

## 3. Frente 2-C - Dados operacionais e índice de saúde

### 3.1. Cadastro, histórico e consulta

Cada ativo recebe um identificador estável que conecta cadastro, medições e manutenções. A localização complementa esse identificador, pois o mesmo quilômetro pode reunir uma câmera, um painel e vários sensores.

| Grupo | Informações propostas |
| --- | --- |
| Identificação e localização | Código, tipo, função, concessionária, rodovia, quilômetro, sentido, faixa e coordenadas, quando aplicáveis. |
| Condição operacional | Estado atual, horário da observação, origem, unidade, resultado do teste e qualidade da informação. |
| Alarmes e ocorrências | Tipo, início, fim, quantidade de episódios, verificações associadas e situação atual. |
| Tempo de funcionamento | Duração confirmada de funcionamento ou indisponibilidade quando houver início e fim registrados; caso contrário, proporção de verificações com resposta. |
| Inspeções e manutenção | Data, sintoma, diagnóstico confirmado, ação executada e teste após a intervenção. |
| Contexto e decisão | Criticidade, cobertura alternativa, índice de saúde, prioridade e justificativa. |

Um dicionário indexado pelo código permite localizar o cadastro. Uma lista de eventos ordenada por horário permite reconstruir alarmes, inspeções e reparos. Um algoritmo percorre os registros do período, seleciona os válidos e calcula os indicadores. A fila pode ser ordenada por prioridade e, nos empates, pelo tempo de espera.

O tratamento deve padronizar datas e unidades, agrupar duplicatas e preservar a origem de registros conflitantes. Se o coletor falhou, a condição do ativo fica desconhecida. Se o coletor funcionou e registrou uma tentativa sem resposta, há indisponibilidade de comunicação observada. Ainda é preciso investigar se a causa está no equipamento, na rede ou na alimentação.

### 3.2. Modelo matemático

O índice combina dois componentes para a mesma janela de 24 horas:

- D - disponibilidade observada: D = 100 × verificações com resposta / verificações com resultado conhecido.
- F - desempenho funcional: F = 100 × testes funcionais aprovados / testes funcionais válidos.
- H - índice de saúde: H = 0,40 × D + 0,60 × F.

D e F usam escala de 0 a 100. Os pesos somam 1; portanto, H também varia de 0 a 100. O desempenho recebe peso maior porque o equipamento pode estar acessível e prestar um serviço inadequado. A criticidade do local é considerada depois, na decisão de atendimento, preservando a comparação da condição técnica entre locais distintos.

Critérios dos testes funcionais:

- CFTV: imagem atualizada e capaz de mostrar a área prevista. Condição externa que impeça a avaliação torna o teste inconclusivo; o motivo é registrado.
- PMV: mensagem observada igual à programada e legível, verificada visualmente ou por recurso que confirme a exibição real.
- SAT: comparação com referência independente da mesma faixa e intervalo. Na simulação, admite-se diferença de até 10% quando a referência é positiva. Para 100 veículos, aceitam-se 90 a 110. Se a referência for zero, o teste passa quando o sensor também registra zero.

O exercício prevê 24 verificações de comunicação e dez testes funcionais por dia. Para calcular H, são necessários pelo menos 20 resultados de comunicação conhecidos e oito testes funcionais válidos. Resultados inconclusivos são registrados e não contam como aprovação. Abaixo dos mínimos, o painel informa dados insuficientes. Uma falha atual confirmada continua sendo encaminhada mesmo sem dados suficientes para calcular H.

### 3.3. Registros simulados

Locais, horários e resultados são fictícios. Os casos representam operação normal, degradação funcional e condição crítica.

| Campo | CFTV-01 | PMV-01 | SAT-01 |
| --- | --- | --- | --- |
| Localização e contexto | Trecho A, km 12; outra câmera cobre o ponto. | Trecho B, km 28; único painel antes de um bloqueio. | Trecho C, km 41, faixa 2; alternativa de contagem com cobertura parcial. |
| Estado | Imagem atual utilizável. | Acessível, com parte do aviso ilegível. | Comunicação intermitente e contagem imprecisa. |
| Alarmes | Um episódio de imagem congelada às 08h; teste seguinte confirmou recuperação. | Um episódio de falha de exibição observado em quatro testes; última inspeção confirmou persistência. | Dois episódios de perda de comunicação, abrangendo seis consultas sem resposta. |
| Inspeção ou manutenção | Limpeza da lente e aprovação do teste de imagem. | Segmentos apagados identificados; reparo pendente. | Conferência independente identificou divergência de contagem na faixa 2. |
| Comunicação | 24 respostas em 24 verificações conhecidas. | 24 respostas em 24 verificações conhecidas. | 18 respostas e seis tentativas sem resposta em 24 verificações conhecidas. |
| Função | Nove de dez imagens aprovadas. | Seis de dez mensagens corretas e legíveis. | Quatro de dez comparações aprovadas. |
| Criticidade | Baixa: cobertura alternativa verificada. | Alta: não há outro meio equivalente de aviso naquele ponto. | Média: cobertura alternativa parcial. |

No PMV, uma falha contínua observada quatro vezes gera um episódio com quatro evidências. No SAT, seis consultas sem resposta permitem calcular disponibilidade observada; a duração da indisponibilidade exigiria os horários de início e fim das interrupções.

### 3.4. Cálculo dos três equipamentos

| Ativo | D | F | Cálculo de H | H |
| --- | --- | --- | --- | --- |
| CFTV-01 | 24/24 × 100 = 100% | 9/10 × 100 = 90% | 0,40 × 100 + 0,60 × 90 = 40 + 54 | 94 |
| PMV-01 | 24/24 × 100 = 100% | 6/10 × 100 = 60% | 0,40 × 100 + 0,60 × 60 = 40 + 36 | 76 |
| SAT-01 | 18/24 × 100 = 75% | 4/10 × 100 = 40% | 0,40 × 75 + 0,60 × 40 = 30 + 24 | 54 |

### 3.5. Histórico de degradação

O PMV respondeu a todas as verificações em três dias. Os dez testes diários seguiram o mesmo procedimento.

| Janela | D | Mensagens aprovadas | F | H |
| --- | --- | --- | --- | --- |
| Dia 1 | 100% | 8 de 10 | 80% | 88 |
| Dia 2 | 100% | 7 de 10 | 70% | 82 |
| Dia 3 | 100% | 6 de 10 | 60% | 76 |

A queda de 12 pontos veio do desempenho funcional. Acompanhar só a conexão mostraria 100% nos três dias e esconderia a degradação. O histórico justifica investigar a exibição. A inspeção posterior confirmou que o aviso necessário para o bloqueio estava ilegível.

### 3.6. Aplicação de busca, ordenação, repetições, condicionais e funções

Para analisar um equipamento, o CMA precisará selecionar os registros do período, conferir os resultados e aplicar as regras de atendimento. As funções abaixo dividem esse trabalho em etapas e estão previstas para a Sprint 2.

**Busca e organização.** Um dicionário relaciona o código de cada ativo ao seu cadastro. A busca por CFTV-01, por exemplo, recupera o equipamento por essa chave. Para consultar ocorrências de uma janela de 24 horas, uma busca sequencial percorre a lista de eventos e seleciona aqueles que pertencem ao ativo e ao período. A ordenação por horário permite reconstruir a sequência de alarmes, inspeções e reparos.

**Repetições.** Um laço percorre os equipamentos cadastrados. Para cada equipamento, outro laço examina suas verificações e testes na janela escolhida, conta respostas e aprovações e separa resultados conhecidos, inválidos ou inconclusivos. Assim, a mesma sequência de análise pode ser aplicada aos três ativos e, posteriormente, a um conjunto maior.

**Condicionais.** Estruturas se/senão verificam a suficiência dos dados e os limites de classificação. Com menos de 20 resultados de comunicação conhecidos ou oito testes funcionais válidos, H fica indisponível. Nos demais casos, H ≥ 85 indica condição normal, 60 ≤ H < 85 indica atenção e H < 60 indica condição crítica. Uma regra separada examina a falha atual: se estiver confirmada e afetar uma função de alta criticidade, o atendimento recebe prioridade mesmo quando H não pode ser calculado.

**Funções.** Cada função cuidará de uma etapa. A tabela mostra os dados que ela recebe e o que deve devolver:

| Função proposta | Entrada | Resultado esperado |
| --- | --- | --- |
| selecionar_registros | Código do ativo, registros e janela de análise. | Registros do período, com origem e qualidade preservadas. |
| calcular_indicadores | Contagens de comunicação e testes funcionais. | D, F e H ou indicação de dados insuficientes, com as contagens utilizadas. |
| classificar_condicao | H calculado, sem arredondamento prévio. | Normal, atenção, crítica ou condição desconhecida. |
| avaliar_tendencia | Histórico de janelas válidas e testes comparáveis. | Indicação de piora quando houver duas quedas sucessivas e perda acumulada de pelo menos dez pontos em três janelas consecutivas. |
| recomendar_acao | Condição, tendência, criticidade, evidências e falha atual. | Ação recomendada, regra aplicada e justificativa, respeitando as exceções da seção 4. |

**Ordenação da fila.** Depois da recomendação, os atendimentos são ordenados pela urgência definida pelas regras. Entre ações de mesma urgência, o registro mais antigo é atendido primeiro; o código do ativo desempata registros com o mesmo horário. Verificações de estado permanecem identificadas como verificações, sem serem confundidas com reparos já diagnosticados.

No exemplo do PMV-01, o cálculo resulta em H = 76, que indica atenção. O histórico mostra uma queda de 88 para 76. Como a inspeção confirmou que o aviso essencial está ilegível e não há alternativa adequada, a recomendação final é priorizar o atendimento. Essas etapas precisam aparecer na explicação da decisão.

## 4. Frente 3-A - Diagnóstico, risco e prioridade

### 4.1. Critérios

- Condição: normal para H ≥ 85; atenção para 60 ≤ H < 85; crítica para H < 60. Usar H antes do arredondamento.
- Tendência: três janelas consecutivas válidas, duas quedas sucessivas e perda acumulada de pelo menos dez pontos exigem, no mínimo, inspeção. Os testes devem ser comparáveis.
- Criticidade: impacto potencial de uma falha no serviço, independentemente da condição atual. É baixa quando uma alternativa preserva o serviço, média quando a alternativa é parcial e alta quando a perda de uma função relevante deixaria o trecho sem alternativa adequada.
- Falha atual: registrar a função comprometida, a evidência de confirmação e o impacto atual no trecho.

A tendência indica risco qualitativo. A sequência 88 → 82 → 76 justifica investigar degradação, mas H = 76 não significa probabilidade de falha de 24%. Uma previsão probabilística exigiria definir o evento e o prazo e validar o modelo com falhas reais.

### 4.2. Matriz de ação

| Condição | Criticidade baixa | Criticidade média | Criticidade alta |
| --- | --- | --- | --- |
| Normal | Monitorar | Monitorar | Monitorar |
| Atenção | Inspecionar | Inspecionar | Programar manutenção após avaliação técnica |
| Crítica | Programar manutenção | Programar manutenção | Priorizar atendimento |

As seguintes regras complementam a recomendação inicial:

1. Falha atual confirmada: se comprometer função de alta criticidade, priorizar atendimento independentemente de H. Para impacto baixo ou médio, registrar e programar correção, respeitando uma recomendação mais urgente.
2. Dados insuficientes: verificar coleta e buscar outra confirmação. Para ativo de alta criticidade, priorizar a verificação de seu estado.
3. Tendência de piora: aplicar no mínimo inspeção quando o histórico cumprir o critério e identificar o componente que piorou.
4. Rastreabilidade: registrar horário, dados utilizados, regra aplicada, ação recomendada e avaliação humana. Encerrar atendimento com teste de recuperação.

### 4.3. Aplicação

| Caso | Ação | Justificativa |
| --- | --- | --- |
| CFTV-01, H = 94 | Monitorar | Imagem recuperada e cobertura alternativa; manter episódio no histórico para acompanhar recorrência. |
| PMV-01, H = 76 | Priorizar atendimento | A tendência justificava inspeção. A confirmação de aviso ilegível no único painel antes do bloqueio eleva a urgência. |
| SAT-01, H = 54 | Programar manutenção | Há comunicação intermitente e erro de contagem; a cobertura parcial permite encaminhar a intervenção e informar a limitação temporária dos dados. |

O PMV é atendido antes do SAT mesmo com H maior. O índice resume a condição na janela passada; a prioridade inclui o serviço comprometido agora.

## 5. Arquitetura do CMA

A apresentação oficial descreve cinco camadas: aquisição, tratamento, modelagem, diagnóstico e decisão. A proposta acrescenta o retorno da manutenção ao histórico para conferir a recuperação. [2]

Primeiro, o CMA recebe e organiza os registros de cada equipamento. Depois, calcula os indicadores, verifica os sinais de falha e define a recomendação que aparecerá no painel. O resultado da manutenção e o teste de recuperação voltam para o histórico do ativo.

Zabbix e SAP foram citados na apresentação oral como sistemas utilizados pela Motiva. A proposta é usar o código do equipamento para relacionar seus alertas, cadastro e manutenção. Ainda é preciso confirmar com a empresa quais campos, módulos do SAP e integrações estão disponíveis. Na primeira versão, essa relação será estudada com dados simulados.

![Arquitetura do CMA, com oito componentes e retorno da manutenção ao histórico](assets/arquitetura-cma.png)

### 5.1. Verificação cruzada entre Zabbix e SAP

Segundo o contexto apresentado em aula, a Motiva busca tornar alertas mais visíveis e reduzir falsos positivos. Os campos e vínculos seguintes são uma proposta acadêmica a validar com a empresa.

Para verificar um alerta, o CMA deve conferir o código do equipamento, o horário da ocorrência e o período da intervenção. Também precisa consultar o serviço afetado, a situação da ordem e a data de atualização. Cada resultado deve mostrar quais registros foram usados.

Exemplo simulado: às 10h05, o Zabbix sinaliza perda de comunicação da CFTV-01. No SAP, há ordem para substituir seu conector entre 10h e 10h30. Se a execução estiver confirmada e explicar a queda, o painel apresenta indisponibilidade prevista, sem apagar o evento. Às 10h30, nova verificação deve confirmar conexão e imagem utilizável. Se continuar inacessível, o caso volta à investigação.

Uma linha por episódio reúne equipamento, alerta e horário do Zabbix, ordem e situação no SAP, última verificação funcional e ação recomendada. Sem correspondência ou com dados desatualizados, o estado é aguardando verificação. Uma ordem aberta, isoladamente, não encerra o alerta.

Uma queda durante manutenção é uma indisponibilidade real e esperada. O cruzamento evita tratá-la como falha imprevista ou abrir chamado duplicado. Falso positivo exige evidência de que a condição indicada não ocorreu. Para PMV conectado, a legibilidade ainda depende do teste funcional.

## 6. Painel operacional e gerencial

| Visualização | Conteúdo | Decisão apoiada |
| --- | --- | --- |
| Tendência por ativo | Histórico de H, D e F, alarmes, inspeções, reparos e lacunas de informação. | Identificar início da piora e verificar recuperação após reparo. |
| Comparação de equipamentos | Índice, componentes, quantidade de testes válidos, horário da avaliação e prioridade. | Entender a nota e a ordem de atendimento. |
| Mapa georreferenciado | Localização, tipo, condição, prioridade e cobertura alternativa, com símbolos e rótulos. | Localizar o ponto e compreender a consequência da falha. |

Ao selecionar um ativo, qualquer visão deve apresentar as mesmas evidências e recomendações. A gestão pode acompanhar espera, recorrência e ativos com dados insuficientes. Sem uma nova avaliação válida, a condição atual deve aparecer como desconhecida, com a data da última nota válida. [2]

## 7. Análise computacional, IA e validação

### 7.1. O que a análise computacional fará

As funções da seção 3.6 deverão selecionar os registros de cada ativo, contar as verificações e os testes válidos, calcular D, F e H e aplicar as regras de atendimento. Esse processamento também verificará a tendência e organizará a fila por urgência e tempo de espera.

No exemplo do PMV-01, o cálculo resulta em H = 76, condição de atenção. A falha atual confirmada e a alta criticidade levam à recomendação de atendimento prioritário. Essa decisão pode ser explicada pelas regras da pesquisa, sem depender de um modelo treinado.

Três escolhas orientam esse processamento:

- Dois componentes: comunicação e funcionamento podem divergir; o PMV permaneceu acessível enquanto perdeu legibilidade.
- Pesos e limites: o peso funcional de 60% expressa a importância do serviço. Pesos 40%/60%, limites de classificação e tendência são hipóteses acadêmicas, não valores comprovados como ideais para operação real.
- Prioridade diferente de H: o índice resume uma janela; falha atual, localização e alternativas definem a consequência operacional.

### 7.2. Como a IA poderá ajudar o CMA

Com histórico suficiente, a IA poderá ajudar a identificar combinações de sinais que apareceram antes de falhas confirmadas. O objetivo será apontar equipamentos que merecem verificação antecipada. [6]

| Parte | Proposta para o CMA |
| --- | --- |
| Dados de entrada | Histórico de comunicação, testes funcionais, alarmes, inspeções, falhas confirmadas e manutenção, com horários e qualidade dos registros. Os indicadores D, F e H ajudarão a resumir cada período. |
| Análise | Procurar combinações e sequências de sinais que possam indicar piora do equipamento. |
| Resultado esperado | Alerta de possível degradação, identificando o ativo, o período analisado e os registros relacionados. |
| Uso na manutenção | Encaminhar uma verificação e apresentar os sinais encontrados. A recomendação de atendimento continuará seguindo as regras de condição, criticidade e falha atual, com avaliação da equipe de manutenção. |

Na câmera, por exemplo, uma combinação a investigar seria o aumento das interrupções de transmissão junto com mais reprovações nos testes de imagem. Se essa sequência tiver antecedido falhas no histórico, o modelo poderá ajudar a levantar um alerta para uma câmera com sinais semelhantes. O alerta precisará ser verificado antes de confirmar o defeito.

### 7.3. Como conferir se a IA ajuda

A avaliação deverá usar registros de períodos posteriores aos utilizados no treinamento. Serão contados os falsos alertas e as falhas que aconteceram sem aviso, comparando o resultado com o obtido pelas regras da pesquisa. Isso permitirá avaliar se a IA ajuda a antecipar inspeções sem esconder falhas importantes.

Os três casos simulados desta Sprint demonstram os cálculos e as regras. Ainda não há modelo de IA treinado ou validado. Esse uso é uma proposta de evolução do CMA e depende de histórico suficiente para treinamento e avaliação.

## 8. Plano proposto para a Sprint 2

### 8.1. Objetivo e escopo

Na Sprint 2, a proposta é criar um protótipo local que leia os dados simulados, calcule a saúde dos equipamentos e mostre a ordem de atendimento em um painel. Este planejamento parte da pesquisa da Sprint 1 e poderá mudar quando o enunciado oficial da Sprint 2 for recebido.

A primeira versão usará os exemplos de CFTV, PMV e SAT e as regras definidas nesta pesquisa. O cruzamento entre Zabbix e SAP será simulado por arquivos, pois o plano não depende de acesso aos sistemas da Motiva. A previsão de falhas com IA será considerada quando houver histórico suficiente para avaliar o modelo.

### 8.2. Sequência de implementação

| Etapa | Funcionalidade a desenvolver | Dependência | Critério de conclusão |
| --- | --- | --- | --- |
| 1. Preparação dos dados | Definir os campos e importar cadastro, verificações, testes, alarmes e manutenções simuladas. | Esquema dos registros e exemplos da pesquisa. | Identificar registros inválidos, duplicados e inconclusivos; preservar os dados de origem e separar resumos de eventos brutos. |
| 2. Indicadores e condição | Implementar as funções de seleção, cálculo de D, F e H e classificação. | Etapa 1. | Reproduzir H = 94, 76 e 54; verificar limites 60 e 85 e mínimos de 20 resultados de comunicação e oito testes funcionais. |
| 3. Diagnóstico e fila | Implementar tendência, matriz de ação, exceções e ordenação dos atendimentos. | Etapa 2. | Priorizar o PMV sobre o SAT; reconhecer a queda 88 → 82 → 76; justificar cada recomendação e tratar falhas atuais mesmo sem H. |
| 4. Painel | Apresentar lista de ativos, comparação de índices, tendências, localização e detalhes da decisão. | Etapas 2 e 3. | Mostrar H, D, F, qualidade e horário da avaliação; diferenciar dados insuficientes e exibir coordenadas simuladas ou localização textual quando não houver coordenadas. |
| 5. Retorno da manutenção | Registrar inspeção, ação executada e teste de recuperação; simular o cruzamento entre alerta e ordem de serviço. | Etapas 1 e 3. | Manter o histórico e exigir evidência de recuperação para encerrar o atendimento; uma ordem aberta não encerra o alerta por si só. |
| 6. Integração e validação do protótipo | Conferir resultados, registrar evidências dos testes e documentar a execução local. | Etapas anteriores. | Demonstrar os três casos, os limites e as exceções; registrar divergências e atualizar a documentação com o comportamento implementado. |

O primeiro passo é definir os campos dos dados. A partir daí, o desenho do painel pode avançar junto com as funções de cálculo. Para demonstrar o sistema completo, será necessário terminar os indicadores e as regras de atendimento. As datas ainda serão combinadas pela equipe.

### 8.3. Tecnologias escolhidas e justificativas

- Python: escrever as buscas, os laços, as condições e as funções de cálculo e decisão. A interface chamará essas funções, que poderão ser conferidas separadamente.
- CSV e JSON: guardar os dados simulados em arquivos que a equipe possa ler e acompanhar pelo Git. A primeira versão poderá funcionar sem um servidor de banco de dados.
- Pandas: ler as tabelas, separar os registros por período e preparar os dados dos gráficos e comparações. As funções do projeto continuarão responsáveis pelas regras de classificação.
- Streamlit: montar o painel em Python com tabelas, filtros, gráficos e mapa. Seu uso será estudado durante a implementação do protótipo.
- unittest: conferir automaticamente os cálculos e as regras, incluindo os valores de limite e as exceções previstas na pesquisa.
- Git e GitHub: guardar o histórico dos arquivos e revisar as mudanças feitas pela equipe. As versões das bibliotecas serão anotadas quando o ambiente do protótipo for criado.

### 8.4. Critérios de validação e resultado esperado

Os testes deverão reproduzir os três exemplos e tratar os casos de dados insuficientes. Também verificarão a classificação antes do arredondamento, o SAT com referência zero, a falha atual de alta criticidade mesmo sem H e a diferença entre um episódio contínuo e suas várias observações. Cada decisão deverá guardar os registros usados.

O painel permitirá comparar os ativos, acompanhar H, D e F e consultar a localização. Coordenadas de demonstração serão identificadas como simuladas; ativos sem coordenadas terão apenas localização textual.

A demonstração deverá rodar localmente e incluir dados de exemplo, instruções de execução e resultados dos testes. A equipe deverá conseguir repetir os testes e explicar as recomendações. A implementação ainda não começou.

## 9. Conclusão

O exemplo do PMV mostra por que a nota de saúde não basta para definir o atendimento: ele precisa de prioridade porque o aviso está ilegível e é o único painel antes do bloqueio. A comunicação continuou funcionando, mas os testes de exibição pioraram ao longo de três dias.

Nos outros casos simulados, a câmera CFTV-01 recuperou a imagem após um episódio isolado e pode ser monitorada. O SAT precisa de manutenção pela comunicação intermitente e pelo erro de contagem, mas conta com cobertura alternativa parcial.

Para justificar a ordem de atendimento, o CMA deverá mostrar o que foi observado, o resultado do teste funcional, o serviço afetado e a regra aplicada. Depois do reparo, um novo teste deverá confirmar se o equipamento voltou a prestar o serviço.

## Referências

1. FIAP. Challenge 2026 - Motiva + FIAP. Enunciado da Sprint 1. Material fornecido para a atividade.
2. Motiva e FIAP. Inovação Aberta FIAP - Challenge 2026.2, Ciência da Computação. Apresentação oficial, páginas 7 e 13 a 16.
3. ANTT. ANTT acompanha operação de centro de controle e reforça importância do monitoramento para a segurança nas rodovias. Outubro de 2026. [Publicação da ANTT](https://www.gov.br/antt/pt-br/assuntos/ultimas-noticias-antt/antt-acompanha-operacao-de-centro-de-controle-e-reforca-importancia-do-monitoramento-para-a-seguranca-nas-rodovias).
4. Motiva Autoban. Operação Independência do Brasil 2026. [Publicação da Motiva](https://rodovias.motiva.com.br/autoban/noticias/2026/agosto/motiva-autoban-preve-circulacao-de-2-238-milhoes-de-veiculos-dur/).
5. ANTT. Resolução nº 3.576/2010. Referência histórica dos sistemas ITS; norma revogada pela Resolução nº 6.000/2022. [Texto oficial](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=8561&cod_modulo=161&link=S&numeroAto=00003576&orgao=DG%2FANTT%2FMT&seqAto=000&tipo=RES&valorAno=2010).
6. IBM. Estratégias de manutenção: [preventiva](https://www.ibm.com/br-pt/think/topics/what-is-preventive-maintenance), [preditiva](https://www.ibm.com/br-pt/think/topics/predictive-maintenance) e [programação da manutenção](https://www.ibm.com/think/topics/maintenance-scheduling).
