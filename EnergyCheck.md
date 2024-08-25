# Desenvolvimento de um Aplicativo Android para Monitoramento de Consumo de Energia Elétrica Residencial

## Introdução

No contexto atual, em que a sustentabilidade e a economia de recursos são cada vez mais importantes, o controle do consumo de energia elétrica em residências emerge como uma necessidade premente. A falta de informações em tempo real sobre o gasto energético dificulta a tomada de decisões conscientes, levando a surpresas desagradáveis na fatura mensal e ao desperdício de energia.

Diante desse cenário, o projeto EnergyCheck propõe uma solução inovadora e acessível para o monitoramento e a gestão do consumo de energia elétrica em residências. Através de um aplicativo móvel intuitivo e da integração com um microcontrolador de baixo custo, o EnergyCheck permite aos usuários acompanhar em tempo real o seu consumo, estimar o valor da fatura, visualizar gráficos detalhados e receber notificações personalizadas, promovendo a conscientização e o uso eficiente da energia elétrica.

Com foco nos moradores de Santa Catarina e em todos aqueles que buscam um maior controle sobre seus gastos com energia, o EnergyCheck se destaca por sua acessibilidade e praticidade, oferecendo uma ferramenta poderosa para a construção de um futuro mais sustentável e econômico.

## Revisão da literatura

[MEDIDOR DE DEMANDA DE ENERGIA ELÉTRICA RESIDENCIAL COM ACESSO REMOTO](https://repositorio.uniceub.br/jspui/bitstream/235/3857/1/Gilberto%20Jos%C3%A9%20De%20Paula%20Monografia%201_2013.pdf) : a monografia apresenta um medidor capaz de medir várias grandezas de equipamentos entre elas corrente, tensão e potência ativa,  através de sensores acoplados a um arduino, e envia-las a uma página html, podendo exclusivamente aferir um equipamento por vez, o protótipo apresentado é feito a partir do microcontrolador arduino acoplado ao sensor de corrente ACS712 , onde apresenta uma limitação de até 30 amperes, já para a tensão foi utilizado um transformador de tensão para adequação da tensão suportada pelo arduino. O projeto em si é parecido com a ideia deste projeto, porém, busca-se a medição da rede elétrica toda, pelo padrão CELESC a entrada é de 50A, sendo assim, a medição será feita de forma diferente ao apresentado no protótipo.

[ESTUDO DE UM MEDIDOR DE CORRENTE CONECTADO COM UMA PLATAFORMA IOT](https://repositorio.ifsc.edu.br/bitstream/handle/123456789/1749/Hermeson_TCC_Final.pdf?sequence=1&isAllowed=y) :  Este TCC apresenta uma ideia interessante, o mesmo armazena os dados medidos em uma plataforma chamada "ThingSpeak", e a pessoa responsável pelas aferições pode conferir de forma simples e rápida dados como: Fatura, Consumo por dia, semana e mês, em termos de comparação seria um protótipo parecido, porém limitado a aferição de um equipamento por vez.

[Iot based Smart Electricity Energy meter using ESP32 & blynk application](https://www.youtube.com/watch?v=FVGvR9qlEc8&t=6s): Este vídeo relata sobre um medidor de energia que envia os dados a um aplicativo criado pela plataforma blynk, uma plataforma interessante para criação de aplicativos, porém as referências encontradas batem sempre na mesma tecla, são medidos em equipamentos indivuais e não o consumo de uma residencia em valores monetários.

## Materiais e Métodos

### Materiais

| Item | Descrição | Unidade | Valor Unitário | Quantidade | Total |
| ---- | ------------- | --- | ------------- | ------------- | ------------- |
|  01  | Sensor de corrente 100A - SCT013      | peça      | R$ 60,00 | 1 | R$ 60,00  |
|  01  | Módulo Sensor de Tensão AC - ZMPT101B | peça      | R$ 30,00 | 1 | R$ 30,00  |
|  01  | ESP32 DEVKIT V1                       | peça      | R$ 80,00 | 1 | R$ 80,00  |
|  01  | Cabo Jumper                           | conjunto  | R$ 15,00 | 1 | R$ 15,00  | 
|  01  | Resistores e capacitores              | conjunto  | R$ 20,00 | 1 | R$ 20,00  |
|    |              |   |  | __TOTAL__ | __R$ 205,00__ |

### Métodos

O projeto EnergyCheck consiste em um sistema de medição e monitoramento de energia elétrica residencial, composto por um dispositivo de hardware e um aplicativo móvel. A seguir, descrevemos o funcionamento do sistema, desde a coleta de dados até a apresentação das informações ao usuário.

#### 1. Medição de Energia

* Sensores: Sensores de corrente e tensão são acoplados ao cabo principal de fornecimento de energia da residência, permitindo a medição não invasiva dos parâmetros elétricos.
* Microcontrolador: Um microcontrolador ESP32 é responsável por receber os sinais dos sensores, processá-los e calcular o consumo de energia em quilowatt-hora (kWh).
* Comunicação: O ESP32 utiliza um módulo Wi-Fi para enviar os dados de consumo coletados para um banco de dados em nuvem (Firebase).

#### 2. Processamento e Análise de Dados

* Banco de Dados: O Firebase armazena os dados de consumo enviados pelo ESP32, garantindo sua persistência e acessibilidade.
* Cálculos e Estimativas: O sistema realiza cálculos para estimar o valor da fatura de energia com base no consumo e nas tarifas da região de Santa Catarina. Além disso, projeta o gasto total de energia ao final do mês, considerando o padrão de consumo atual.
* Geração de Relatórios: O sistema gera relatórios detalhados sobre o consumo de energia, incluindo gráficos diários e semanais, para auxiliar o usuário na identificação de padrões de uso e na tomada de decisões para otimizar o consumo.

#### 3. Apresentação de Informações

* Aplicativo Móvel: Um aplicativo desenvolvido com React Native e Expo acessa o banco de dados e apresenta as informações de consumo ao usuário de forma clara e intuitiva.
* Visualização em Tempo Real: O usuário pode acompanhar seu consumo de energia em tempo real, visualizando o valor em kWh e a estimativa da fatura atualizada.
* Gráficos: O aplicativo exibe gráficos que ilustram o consumo diário e semanal, permitindo ao usuário identificar os horários e dias de maior gasto energético.
* Histórico de Faturas: O usuário pode consultar o histórico de suas últimas faturas, comparando o consumo ao longo do tempo e avaliando a efetividade de suas ações para economizar energia.
* Notificações: O aplicativo permite ao usuário definir um valor máximo desejado para a fatura e envia notificações quando o consumo se aproxima desse limite (90%), incentivando o uso consciente da energia.
*  Bandeira Tarifária: O aplicativo informa a bandeira tarifária vigente, permitindo ao usuário compreender o impacto da tarifa na sua conta de luz.
Com essa metodologia, o projeto EnergyCheck oferece uma solução completa para o monitoramento e a gestão do consumo de energia elétrica em residências, combinando hardware e software para fornecer informações relevantes e empoderar o usuário a tomar decisões mais conscientes sobre o seu consumo.

## Resultados
![Esquematico_TCC](https://github.com/user-attachments/assets/d0fcab7e-540e-4856-89ca-9c157639b0cc)





[Incluir e comentar sobre: Diagrama final do protótipo, descrição dos testes realizados, apresentação e análise dos resultados dos testes realizados, fotos, diagramas, tabelas comparativas.]

## Conclusão

### Dificuldades encontradas

[Apresente as dificuldades encontradas durante ao longo do desenvolvimento do seu trabalho.]

### Sugestões para trabalhos futuros

[Apresente suas sugestões de trabalhos futuros.]

## Referências

[Inserir todas as referências utilizadas. Sugere-se o uso do site referenciabibliografica.net para a geração das referências. Veja o exemplo abaixo.]