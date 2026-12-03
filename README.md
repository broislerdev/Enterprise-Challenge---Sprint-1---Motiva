# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

**Challenge FIAP e Motiva 2026.2 — Ciência da Computação (1CCOS) — Sprint 01**

Este documento reúne a pesquisa e a proposta conceitual do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA). O documento apresenta o problema da Motiva, os equipamentos envolvidos, a organização dos dados, os indicadores, as regras de diagnóstico e priorização, a arquitetura proposta e o planejamento do protótipo para a Sprint 02.

## Equipe

| Integrante | RM | E-mail |
| :--- | :--- | :--- |
| Uriel Cohen Broisler Maziero da Costa | `RM576062` | broisler.uriel@gmail.com |

**Grupo:** 24  
**Repositório:** `https://github.com/broislerdev/Enterprise-Challenge---Sprint-1---Motiva`

---

## 1. Contexto e problema

A Motiva é uma empresa de infraestrutura de mobilidade que opera rodovias e outros sistemas de transporte. Nas operações rodoviárias, diferentes equipamentos tecnológicos contribuem para a segurança dos usuários, a fluidez do tráfego e a continuidade dos serviços.

Entre esses equipamentos estão câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (Callbox).

O funcionamento desses ativos gera informações técnicas, registros de operação, alarmes e históricos de manutenção. O desafio descrito no enunciado é que esses dados podem estar distribuídos em diferentes sistemas e planilhas. Essa fragmentação dificulta a consulta conjunta das informações, a identificação de problemas e a definição das prioridades de atendimento.

Além disso, a quantidade de alarmes, isoladamente, não determina o risco de um equipamento. Um ativo pode gerar vários alarmes sem representar perigo imediato, enquanto outro pode apresentar sinais discretos de degradação e ter grande impacto operacional caso falhe.

**Pergunta central do Challenge:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?

O CMA é proposto como uma plataforma que reúne informações técnicas, identifica anomalias, calcula indicadores de saúde e recomenda prioridades de manutenção considerando a condição do equipamento, o risco de falha e o impacto operacional.

## 2. Frente 1 — Contexto e problema

### 2.1 Equipamentos e sua importância

O enunciado do Challenge cita cinco grupos de equipamentos. A tabela resume suas funções no contexto da operação rodoviária.

| Equipamento | Função considerada no projeto | Importância operacional |
|---|---|---|
| **CFTV** | Câmeras que capturam imagens de trechos da rodovia. | Permitem acompanhar o tráfego e observar ocorrências, como acidentes, veículos parados ou obstáculos. |
| **PMV** | Painéis que exibem mensagens variáveis aos motoristas. | Divulgam alertas e orientações sobre condições da via, congestionamentos, acidentes e interdições. |
| **SAT** | Sistemas de análise de tráfego. | Produzem informações que ajudam a acompanhar o fluxo e as condições do tráfego. |
| **SCA** | Estações meteorológicas. | Fornecem dados sobre condições do tempo que podem afetar a segurança e a operação rodoviária. |
| **Callbox** | Dispositivos de comunicação de emergência instalados na rodovia. | Permitem que usuários solicitem ajuda à concessionária. |

A indisponibilidade desses equipamentos pode reduzir a visibilidade da operação, prejudicar a comunicação com os motoristas, comprometer dados de tráfego ou dificultar o pedido de atendimento. O impacto concreto depende da localização, da função do ativo e da existência de equipamentos redundantes.

### 2.2 Falhas, sinais e impactos

O CMA deverá considerar tanto os registros de falhas quanto os sinais que podem indicar degradação. Os exemplos abaixo são hipóteses de monitoramento para orientar o protótipo; não representam um inventário oficial de falhas da Motiva.

| Equipamento | Exemplos de falhas ou anomalias | Dados que podem ajudar a identificar | Possível impacto da indisponibilidade |
|---|---|---|---|
| **CFTV** | Perda de imagem, imagem congelada, falha de comunicação ou alimentação. | Estado da conexão, disponibilidade do vídeo, alarmes, reinicializações e ordens de serviço. | Redução da capacidade de observar o trecho monitorado. |
| **PMV** | Painel apagado, mensagem não atualizada ou falha de comunicação. | Estado do painel, confirmação de mensagem, comunicação, alarmes e histórico de manutenção. | Motoristas podem deixar de receber avisos importantes. |
| **SAT** | Ausência de leitura, valores inconsistentes ou perda de comunicação. | Leituras por intervalo, última transmissão, alarmes e comparação com o histórico. | Dados de tráfego podem ficar incompletos ou indisponíveis. |
| **SCA** | Ausência de leitura, sensor descalibrado ou falha de transmissão. | Temperatura, chuva, vento ou outras variáveis disponibilizadas pela estação; horário da última leitura e alarmes. | A operação pode ficar sem dados meteorológicos do trecho. |
| **Callbox** | Falha de chamada, ausência de comunicação ou indisponibilidade de energia. | Testes de comunicação, registros de chamadas, estado de conexão e ordens de serviço. | Usuários podem ter dificuldade para solicitar atendimento de emergência. |

Os sinais podem vir de sensores, alarmes, inspeções, testes de funcionamento, ordens de serviço e histórico de manutenção. Para que a análise seja confiável, cada registro deve possuir identificação do ativo, data e hora, origem da informação e descrição do evento.

### 2.3 Manutenção corretiva, preventiva e preditiva

| Tipo | Quando é realizada | Benefício | Limitação |
|---|---|---|---|
| **Corretiva** | Depois que uma falha é identificada. | Recupera o funcionamento de um equipamento que já apresentou problema. | A falha pode causar indisponibilidade e exigir atendimento não planejado. |
| **Preventiva** | Em intervalos ou datas definidos previamente. | Permite programar inspeções e intervenções, reduzindo a dependência de reparos emergenciais. | Pode haver intervenção antes de existir necessidade real, se o intervalo não for adequado. |
| **Preditiva** | A partir da análise contínua ou periódica das condições e dos sinais de degradação. | Pode indicar a necessidade de intervenção antes da falha funcional. | Depende de dados históricos e de condição confiáveis, além de critérios de análise adequados. |

O acompanhamento das condições dos ativos é importante porque permite observar tendências e sinais de degradação, em vez de considerar apenas a ocorrência de uma falha. No CMA, os registros de manutenção corretiva também serão aproveitados como histórico para apoiar análises futuras.

### 2.4 Aprofundamento escolhido — Opção B: soluções existentes

Foi escolhida a **Opção B**, que solicita a pesquisa de pelo menos três soluções de monitoramento ou gestão de manutenção. Foram analisados IBM Maximo, SAP Asset Performance Management (SAP APM) e AssetWorks EAM. As descrições abaixo resumem funcionalidades divulgadas pelas próprias fabricantes; não representam testes comparativos realizados pela equipe.

| Critério | IBM Maximo | SAP Asset Performance Management | AssetWorks EAM |
|---|---|---|---|
| **Funcionalidades** | Reúne gestão de ativos, planejamento e execução da manutenção, ordens de serviço, inspeções, monitoramento de condição e recursos de IA. A IBM também apresenta aplicações para transporte e infraestrutura. | Permite organizar dados dos ativos, acompanhar indicadores e tendências, conectar dados de IoT, avaliar risco e criticidade, monitorar a saúde dos ativos e apoiar estratégias de manutenção. | Permite gerenciar o ciclo de vida dos ativos, ordens de serviço, inspeções, manutenção preventiva, localização em mapas e atividades de equipes de campo por aplicativo móvel. |
| **Indicadores e análises** | O material da IBM destaca o acompanhamento de indicadores de manutenção, incluindo MTBF e MTTR, além de recursos de análise de condição. Segundo material da IBM, são apresentados resultados como redução de 57% no tempo médio de reparo, aumento de 17% na vida útil dos ativos e aumento de 34% na precisão das inspeções. | A documentação da SAP descreve indicadores de condição, tendências previstas, pontuações de saúde, avaliações de risco e criticidade e análise da probabilidade de falha. | A AssetWorks descreve avaliações de condição, pontuações de condição dos ativos, relatórios, painéis e KPIs. As páginas consultadas não especificam um conjunto padronizado de indicadores equivalente ao MTBF e MTTR. |
| **Vantagens** | Segundo material da IBM, o Maximo reúne planejamento de investimentos, gestão de manutenção e análise de desempenho dos ativos em uma plataforma integrada. A IBM também destaca recursos de IA integrados e soluções pré-configuradas para setores como transporte e setor público. Para a Motiva, a integração poderia ajudar a reduzir a fragmentação dos dados entre sistemas e planilhas. | A SAP destaca a avaliação de risco e criticidade para priorizar ativos, a conexão com dados de sensores e a integração entre recomendações de manutenção e processos de execução. Isso pode apoiar decisões baseadas na condição e no risco. | A fabricante destaca o acesso móvel para equipes de campo, a atualização de ordens de serviço e dados dos ativos no local de trabalho, inclusive com operação offline e sincronização posterior. Também oferece visualização de ativos e ordens em mapas. |
| **Limitações e cuidados** | Segundo avaliações de usuários no Capterra, alguns avaliadores relatam curva de aprendizado elevada, interface carregada, navegação pouco intuitiva e possibilidade de registros duplicados. O uso pleno exige treinamento e experiência. Para a Motiva, isso pode exigir capacitação das equipes, inclusive das que atuam em campo. A abrangência da plataforma também torna importante planejar a implantação. | As páginas oficiais consultadas descrevem recursos e requisitos de integração, mas não fornecem uma avaliação independente das limitações práticas. A implantação precisa considerar a integração com o ambiente SAP, a configuração dos dados e a capacitação dos usuários. | As páginas oficiais consultadas são materiais da própria fabricante e não constituem avaliação independente de limitações. A Motiva precisaria avaliar aderência aos seus processos, integrações necessárias, custos e condições de conectividade em campo. |

**Análise da equipe:** as três soluções mostram caminhos possíveis para organizar dados de ativos e apoiar a manutenção. O Maximo enfatiza uma plataforma integrada com IA; o SAP APM destaca a avaliação de risco, criticidade e saúde dos ativos; e a AssetWorks apresenta recursos de gestão geográfica e mobilidade para equipes de campo. Para o CMA, os pontos mais relevantes são centralizar informações, manter histórico rastreável, avaliar condição e criticidade separadamente e apresentar recomendações compreensíveis para a equipe operacional.

**Observação sobre os resultados do Maximo:** os percentuais de 57%, 17% e 34% são apresentados como resultados segundo material da IBM. O README não os trata como resultados já alcançados pelo CMA.

## 3. Frente 2 — Base técnica e organização dos dados

A Frente 2 define quais dados o CMA precisa armazenar e como eles podem ser consultados e processados. A proposta é manter um cadastro único para cada ativo e relacioná-lo aos registros de alarmes, inspeções e ordens de serviço.

### 3.1 Dados do cadastro e do histórico

| Grupo | Campos propostos | Finalidade |
|---|---|---|
| Identificação | `id_ativo`, `nome`, `tipo`, `fabricante`, `modelo` | Identificar cada equipamento sem depender apenas do nome. |
| Localização | `rodovia`, `trecho`, `km`, `sentido`, `latitude`, `longitude` | Localizar o ativo e permitir sua visualização em mapa. |
| Operação | `estado_operacional`, `data_instalacao`, `ultima_atualizacao` | Conhecer o estado informado e a atualidade do registro. |
| Condição | `indice_saude`, `quantidade_alarmes`, `ultima_leitura`, `sinais_anomalia` | Acompanhar sinais de condição e degradação. |
| Criticidade | `nivel_criticidade`, `impacto_operacional` | Representar a importância do ativo para a operação. |
| Histórico | `data_evento`, `tipo_evento`, `descricao`, `origem_dado` | Manter rastreabilidade de alarmes, inspeções e intervenções. |
| Manutenção | `numero_os`, `data_abertura`, `data_fechamento`, `tempo_reparo`, `servico_realizado` | Acompanhar o atendimento e calcular indicadores. |

O cadastro do ativo deve ficar separado dos eventos históricos. Assim, um equipamento possui um único registro de identificação e pode estar relacionado a várias ocorrências, leituras e ordens de serviço.

### 3.2 Exemplos de registros simulados

Os registros abaixo são **fictícios**, criados apenas para demonstrar a estrutura e testar as regras propostas. Não representam dados reais da Motiva.

| ID | Tipo | Localização simulada | Estado informado | Alarmes no período | Criticidade |
|---|---|---|---|---:|---:|
| AT-001 | CFTV | Rodovia A, km 25, sentido norte | Operacional | 1 | 70 |
| AT-002 | PMV | Rodovia A, km 42, sentido sul | Atenção | 5 | 80 |
| AT-003 | Callbox | Rodovia B, km 18, sentido leste | Indisponível | 8 | 90 |

Exemplo de evento associado ao ativo `AT-002`:

| Campo | Valor simulado |
|---|---|
| `id_evento` | EV-2026-015 |
| `id_ativo` | AT-002 |
| `data_hora` | 2026-11-20 14:35 |
| `tipo_evento` | Falha de comunicação |
| `origem_dado` | Alarme do equipamento |
| `descricao` | Ausência de confirmação de atualização da mensagem |
| `status_atendimento` | Em análise |

### 3.3 Estruturas de dados, busca e ordenação

Para o protótipo, os dados poderão ser armazenados em tabelas relacionais no PostgreSQL. Na aplicação Python, registros consultados poderão ser organizados em listas de objetos ou dicionários.

Exemplos de utilização:

- **Busca por identificador:** localizar rapidamente um ativo pelo `id_ativo`.
- **Filtro por tipo ou estado:** consultar somente câmeras CFTV ou ativos indisponíveis.
- **Ordenação por prioridade:** apresentar primeiro os ativos com maior pontuação de risco.
- **Ordenação por data:** consultar os eventos mais recentes ou identificar ocorrências antigas ainda abertas.

Algoritmos e recursos computacionais previstos:

| Recurso | Aplicação no CMA |
|---|---|
| Busca direta por chave | Encontrar um ativo pelo identificador único. |
| Busca sequencial | Percorrer uma lista de registros para aplicar filtros simples. |
| Ordenação | Organizar os ativos por índice de saúde, risco, criticidade ou data. |
| `if/elif/else` | Classificar condições e decidir quando gerar alertas. |
| `for` | Percorrer os equipamentos e calcular indicadores individualmente. |
| Funções | Separar cálculos, validações e regras em rotinas reutilizáveis. |

A escolha do algoritmo deverá considerar o tamanho da base e a frequência das consultas. Para o protótipo, consultas SQL com filtros e ordenação serão suficientes para demonstrar a organização dos registros.

### 3.4 Aprofundamento escolhido — Opção C: modelagem de um índice de saúde

Foi escolhida a **Opção C**, que solicita um modelo matemático de índice de saúde entre 0 e 100, com variáveis, fórmula e aplicação em pelo menos três equipamentos simulados.

O índice de saúde (IS) proposto representa a condição estimada do equipamento. **Quanto mais próximo de 100, melhor a condição; quanto mais próximo de 0, pior a condição.** A criticidade operacional será mantida como informação separada, pois um ativo pode estar em boa condição e ainda assim ser muito importante para a operação.

Para o exemplo inicial, são utilizadas quatro variáveis normalizadas de 0 a 100:

- **C — condição observada:** avaliação consolidada de leituras, inspeções e sinais do equipamento; 100 representa condição adequada.
- **A — comportamento dos alarmes:** pontuação baseada na frequência e na gravidade dos alarmes; 100 representa ausência de alarmes relevantes.
- **F — histórico de falhas:** pontuação baseada na frequência de falhas; 100 representa histórico favorável.
- **I — inspeções:** resultado das inspeções mais recentes; 100 representa inspeção sem anomalias relevantes.

**Fórmula proposta:**

`IS = (0,40 × C) + (0,25 × A) + (0,20 × F) + (0,15 × I)`

Os pesos são uma hipótese inicial da equipe. Eles dão maior peso à condição observada, mas deverão ser revisados após testes e validação com dados mais representativos. As variáveis precisam ser transformadas para a mesma escala antes do cálculo.

**Exemplo com três ativos fictícios:**

| Ativo | C | A | F | I | Cálculo | Índice de saúde |
|---|---:|---:|---:|---:|---|---:|
| AT-001 — CFTV | 85 | 80 | 90 | 90 | 34 + 20 + 18 + 13,5 | **85,5** |
| AT-002 — PMV | 60 | 55 | 50 | 70 | 24 + 13,75 + 10 + 10,5 | **58,25** |
| AT-003 — Callbox | 25 | 20 | 30 | 35 | 10 + 5 + 6 + 5,25 | **26,25** |

**Faixas iniciais propostas:**

| Índice de saúde | Condição | Interpretação inicial |
|---|---|---|
| 80 a 100 | Normal | Condição favorável; manter acompanhamento. |
| 50 a 79,99 | Atenção | Existem sinais que justificam análise ou inspeção. |
| 0 a 49,99 | Crítica | Condição desfavorável; avaliar prioridade de atendimento. |

As faixas e os pesos são parâmetros experimentais do projeto, não padrões oficiais da Motiva. O índice não substitui inspeção técnica nem deve ser calculado quando faltarem dados essenciais sem que essa ausência seja sinalizada.

## 4. Frente 3 — Arquitetura e inteligência de decisão

A arquitetura proposta organiza o caminho entre a coleta dos dados e a recomendação de manutenção. Cada camada possui uma responsabilidade específica, facilitando a evolução e a validação do CMA.

### 4.1 Camadas e funcionalidades

1. **Aquisição:** recebe dados de cadastro, sensores, alarmes, inspeções e ordens de serviço. No protótipo, parte desses dados poderá ser simulada.
2. **Validação e integração:** verifica campos obrigatórios, datas, identificadores e duplicidades; padroniza os registros recebidos.
3. **Armazenamento:** mantém cadastro dos ativos e histórico de eventos em banco de dados.
4. **Processamento e indicadores:** calcula o índice de saúde, MTBF, MTTR, disponibilidade e tendências quando houver dados suficientes.
5. **Diagnóstico e priorização:** combina condição, risco e criticidade para sugerir ações.
6. **Apresentação:** exibe indicadores, gráficos, alertas, histórico e localização dos ativos em um painel.

### 4.2 Diagrama da arquitetura

O diagrama está salvo no repositório em `docs/arquitetura-cma.svg`.

![Diagrama da arquitetura conceitual do CMA](docs/arquitetura-cma.svg)

O fluxo começa na aquisição e validação dos dados, passa pelo armazenamento e processamento, e termina no diagnóstico, na priorização e no painel operacional. As recomendações devem manter referência aos dados e às regras que motivaram cada classificação, permitindo rastrear a origem da decisão.

### 4.3 Condição, risco e criticidade

Esses conceitos não devem ser tratados como sinônimos:

- **Condição:** representa o estado atual estimado do ativo, resumido pelo índice de saúde.
- **Criticidade:** representa o impacto operacional caso o ativo falhe, independentemente de sua condição atual.
- **Risco:** combina a possibilidade de falha com as consequências dessa falha. No protótipo, será aproximado por uma regra que considera a degradação indicada pelo índice de saúde e a criticidade.

Um equipamento com índice de saúde baixo pode exigir atenção por sua condição. Se também tiver criticidade elevada, sua prioridade tende a aumentar.

### 4.4 Aprofundamento escolhido — Opção A: regras de diagnóstico e priorização

Foi escolhida a **Opção A**, que solicita critérios de classificação por condição e criticidade, recomendações de ação e exemplos de aplicação.

**Regra 1 — classificação por condição**

- IS entre 80 e 100: condição normal.
- IS entre 50 e 79,99: condição de atenção.
- IS abaixo de 50: condição crítica.

**Regra 2 — cálculo de uma pontuação de prioridade**

Para demonstrar a combinação de condição e criticidade, propõe-se uma pontuação de prioridade (P) de 0 a 100:

`P = (0,60 × (100 − IS)) + (0,40 × Criticidade)`

Nessa fórmula, IS é o índice de saúde entre 0 e 100 e Criticidade é uma pontuação entre 0 e 100, na qual valores maiores representam maior impacto operacional. A fórmula é uma simplificação para o protótipo: não é uma estimativa estatística de probabilidade de falha.

**Faixas iniciais de prioridade:**

| Pontuação P | Prioridade | Ação sugerida |
|---|---|---|
| 0 a 39,99 | Baixa | Manter monitoramento e manutenção programada. |
| 40 a 69,99 | Média | Verificar os dados, realizar inspeção e avaliar programação de manutenção. |
| 70 a 100 | Alta | Encaminhar para avaliação prioritária da equipe responsável. |

**Exemplo aplicado aos três ativos simulados:**

| Ativo | Índice de saúde | Criticidade | Pontuação P | Condição | Prioridade sugerida |
|---|---:|---:|---:|---|---|
| AT-001 — CFTV | 85,5 | 70 | 36,7 | Normal | Baixa |
| AT-002 — PMV | 58,25 | 80 | 57,05 | Atenção | Média |
| AT-003 — Callbox | 26,25 | 90 | 80,25 | Crítica | Alta |

**Interpretação:** o Callbox AT-003 apresenta o menor índice de saúde e a maior criticidade entre os exemplos, resultando na maior prioridade. O PMV AT-002 exige atenção e inspeção. O CFTV AT-001 permanece em acompanhamento normal, embora sua criticidade continue registrada.

**Cuidados para a decisão:** se houver falha confirmada em um equipamento essencial, a equipe poderá aplicar uma regra de segurança que encaminhe o caso para avaliação prioritária, independentemente da pontuação. Dados ausentes ou desatualizados também devem gerar um aviso de qualidade dos dados, em vez de serem interpretados automaticamente como condição normal.

### 4.5 Painel operacional e visualizações

O painel deverá apoiar gestores e equipes de manutenção com informações que respondam: quais ativos precisam de atenção, onde estão localizados, como sua condição mudou e por que receberam determinada prioridade.

| Visualização | Informação apresentada | Finalidade |
|---|---|---|
| Resumo geral | Quantidade de ativos por condição normal, atenção e crítica. | Entender rapidamente a situação da operação monitorada. |
| Tendência do índice de saúde | Evolução do IS de cada ativo ao longo do tempo. | Identificar degradação ou recuperação. |
| Comparação de saúde | Comparação do IS entre ativos do mesmo tipo ou de diferentes trechos. | Encontrar ativos fora do padrão. |
| Mapa de ativos | Localização geográfica, tipo, condição e prioridade. | Identificar onde estão os ativos que exigem atendimento. |
| Lista de prioridades | Ativos ordenados pela pontuação de prioridade, com justificativa. | Organizar o atendimento. |
| Histórico de eventos | Alarmes, inspeções, ordens de serviço e intervenções. | Consultar a origem dos alertas e acompanhar ações. |

A visualização em mapa depende da existência de coordenadas ou de uma referência geográfica confiável para cada ativo. A tendência do índice também depende de registros históricos com datas comparáveis.

## 5. Dados e indicadores do CMA

Os indicadores propostos ajudam a acompanhar a condição, a confiabilidade e a disponibilidade dos ativos. Cada cálculo deverá utilizar registros com período, unidade e origem definidos.

| Indicador | O que mede | Dados necessários | Interpretação |
|---|---|---|---|
| **Índice de saúde (IS)** | Condição consolidada do ativo em escala de 0 a 100. | Leituras, alarmes, falhas e inspeções normalizados. | Quanto maior, melhor a condição estimada. |
| **MTBF** | Tempo médio de funcionamento entre falhas. | Tempo de operação e quantidade/intervalos de falhas. | Um valor maior indica intervalos médios mais longos entre falhas. |
| **MTTR** | Tempo médio necessário para reparar o ativo. | Horários de início e fim dos reparos. | Um valor menor indica reparos mais rápidos. |
| **Disponibilidade** | Proporção do tempo em que o ativo esteve disponível no período. | Tempo total considerado e tempo indisponível. | Quanto maior, maior a disponibilidade. |
| **Quantidade de alarmes** | Número de alarmes por ativo em um período. | Registros de alarmes com data, tipo e severidade. | Deve ser interpretada junto com severidade, contexto e condição. |
| **Tempo de indisponibilidade** | Duração acumulada em que o ativo ficou indisponível. | Início e fim de cada período de indisponibilidade. | Ajuda a dimensionar o impacto operacional. |

### 5.1 Fórmulas básicas

`MTBF = tempo total de funcionamento / número de falhas`

`MTTR = tempo total de reparo / número de reparos`

`Disponibilidade (%) = (tempo disponível / tempo total considerado) × 100`

As fórmulas exigem critérios consistentes para definir início e fim de falha, tempo de funcionamento e período de reparo. O MTBF e o MTTR não devem ser calculados quando o histórico não possui dados suficientes; nesses casos, o painel deve exibir “dados insuficientes”.

## 6. Regras de diagnóstico, classificação e priorização

O diagnóstico do CMA será composto por etapas rastreáveis:

1. Verificar se o ativo possui cadastro e localização válidos.
2. Conferir se as leituras, alarmes e eventos possuem data, origem e identificador.
3. Calcular os componentes do índice de saúde quando houver dados suficientes.
4. Classificar a condição em normal, atenção ou crítica.
5. Considerar a criticidade operacional para calcular a prioridade.
6. Gerar uma recomendação e registrar quais dados e regras contribuíram para ela.

A recomendação deve ser entendida como apoio à decisão, não como ordem automática de intervenção. A equipe responsável deverá avaliar o contexto operacional antes de executar uma manutenção.

### 6.1 Exemplos de recomendações

| Situação identificada | Diagnóstico | Recomendação inicial |
|---|---|---|
| IS elevado, sem alarmes relevantes e histórico estável. | Condição normal. | Manter acompanhamento e manutenção programada. |
| IS intermediário ou aumento de alarmes sem falha confirmada. | Atenção. | Conferir a qualidade dos dados e programar inspeção. |
| IS baixo, falhas recorrentes e criticidade elevada. | Condição crítica e prioridade alta. | Encaminhar para avaliação prioritária da equipe responsável. |
| Dados ausentes ou desatualizados. | Diagnóstico inconclusivo. | Verificar comunicação, sensor ou atualização do cadastro antes de classificar a condição. |

## 7. Papel da análise computacional e da inteligência artificial

A análise computacional e a inteligência artificial possuem funções diferentes e complementares no CMA.

### 7.1 Análise computacional

A análise computacional será utilizada desde o primeiro protótipo para:

- validar e padronizar registros;
- consultar equipamentos e históricos;
- filtrar e ordenar ativos;
- calcular indicadores e índices;
- aplicar regras de classificação;
- gerar alertas e recomendações rastreáveis.

Essas tarefas podem ser implementadas com Python, SQL e funções específicas para cada cálculo.

### 7.2 Inteligência artificial

A IA poderá ser explorada em etapas posteriores, quando houver dados históricos em quantidade e qualidade suficientes. Possíveis aplicações incluem:

- detectar padrões anormais em séries de leituras;
- identificar tendências de degradação;
- estimar a probabilidade de falha;
- apoiar a previsão da evolução do índice de saúde;
- auxiliar na análise de imagens de inspeção, se houver dados apropriados.

A IA não será apresentada como requisito já implementado na Sprint 01. Primeiro, o CMA precisa ter dados organizados, indicadores definidos e regras de referência para que modelos possam ser avaliados. Qualquer previsão deverá ser testada e comparada com resultados observados antes de apoiar decisões operacionais.

## 8. Plano para a Sprint 02

A Sprint 02 deverá transformar a proposta documentada em um protótipo funcional, utilizando inicialmente dados simulados. A sequência abaixo prioriza uma base consistente antes de acrescentar funcionalidades mais complexas.

### 8.1 Tecnologias propostas

| Tecnologia | Uso previsto |
|---|---|
| **Python** | Processamento dos dados, indicadores e regras de classificação. |
| **FastAPI** | Construção da API para disponibilizar cadastro, histórico e resultados. |
| **PostgreSQL** | Armazenamento relacional dos ativos e eventos. |
| **SQL** | Consultas, filtros, relacionamentos e ordenação dos registros. |
| **HTML, CSS e JavaScript** | Construção da interface do painel, caso seja adotada uma interface web própria. |
| **Git e GitHub** | Versionamento, colaboração e documentação do projeto. |

### 8.2 Sequência de implementação

| Etapa | Entrega | Critério de validação |
|---|---|---|
| 1. Modelagem | Tabelas de ativos, alarmes, inspeções e ordens de serviço. | Os registros possuem identificadores e relacionamentos consistentes. |
| 2. Dados de teste | Conjunto simulado de equipamentos e eventos. | Os cenários normal, atenção e crítico podem ser reproduzidos. |
| 3. API e consultas | Cadastro, consulta, filtros e histórico. | É possível consultar um ativo e seus eventos pelo identificador. |
| 4. Indicadores | Cálculo do IS, MTBF, MTTR e disponibilidade quando aplicável. | Os resultados são conferidos com cálculos manuais de teste. |
| 5. Diagnóstico | Regras de condição e prioridade. | Os três cenários simulados recebem as classificações esperadas. |
| 6. Painel | Resumo, tendências, comparação e mapa. | Os dados exibidos correspondem aos registros armazenados. |
| 7. Testes e documentação | Testes, instruções de execução e limitações conhecidas. | O grupo consegue demonstrar e explicar o funcionamento do protótipo. |

### 8.3 Resultado esperado

Ao final da Sprint 02, espera-se apresentar um protótipo que permita cadastrar e consultar ativos, registrar eventos, calcular indicadores com dados suficientes, classificar a condição dos equipamentos e visualizar prioridades em um painel.

A utilização de dados simulados é permitida pelo enunciado, desde que os cenários sejam coerentes e identificados como simulações. A integração com sistemas reais da Motiva não será presumida; dependerá de disponibilidade, autorização e definição técnica.

## 9. Referências

### Material do Challenge

- **FIAP e Motiva.** Challenge 2026.2 — Motiva. Enunciado oficial fornecido à equipe para a Sprint 01.

### IBM Maximo

- **IBM.** Maintenance KPIs. https://www.ibm.com/br-pt/think/topics/maintenance-kpis
- **IBM.** Material sobre gestão do ciclo de vida de ativos. https://www.ibm.com/downloads/cas/Q6EQKPWR
- **IBM.** Maximo Application Suite. https://www.ibm.com/products/maximo
- **IBM.** Travel and Transportation Asset Management. https://www.ibm.com/products/maximo/travel-transportation
- **Capterra.** Avaliações de usuários do IBM Maximo. https://www.capterra.pt/reviews/170474/maximo
- **Capterra.** IBM Maximo — avaliações. https://www.capterra.pt/software/85104/ibm-maximo

### SAP

- **SAP.** SAP Asset Performance Management — visão geral e funcionalidades. https://www.sap.com/products/scm/apm.html
- **SAP Help Portal.** Overview: SAP Asset Performance Management. https://help.sap.com/docs/SAP_APM/8c95dca44fda4d56a17f6494f421758d/ce6d224753a4459d8053305f14807362.html

### AssetWorks

- **AssetWorks.** Asset Performance Management Software. https://www.assetworks.com/eam/asset-performance-management/
- **AssetWorks.** Enterprise Asset Management Software. https://www.assetworks.com/eam/asset-management-software/
- **AssetWorks.** Work Order Management Software. https://www.assetworks.com/eam/work-order-management-software/
- **AssetWorks.** Connect App. https://www.assetworks.com/eam/connect-app/

---

**FIAP — Challenge Motiva 2026.2 | Ciência da Computação | Sprint 01**
