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

#### 1. Diagrama final do protótipo 

A montagem do circuito envolve a configuração do sensor de corrente e do circuito de tensão.

Para o sensor de corrente, é utilizado um divisor de tensão composto por dois resistores de 10k Ω ligados em serie. Essa configuração permite que o ESP32 leia as variações de tensão de forma adequada, transformando-as de negativas para positivas. Além disso, é adicionado um capacitor de 10uF para filtrar o sinal recebido e reduzir interferências. O sensor de corrente é conectado a uma resistência de 47 Ω, isso porque o sensor de corrente transforma uma corrente de até 100 A em 50 mA, com isso, essa corrente ao percorrer a resistência de 47 Ω, gera uma tensão na qual o ESP32 é capaz de ler. É importante ressaltar que o sensor é posicionado em apenas uma fase do cabo, permitindo a leitura do campo magnético ao redor do cabo por meio do efeito Hall.

No circuito de tensão, são necessárias três conexões: VCC, OUT e GND. O pino VCC é conectado à alimentação de 5V do ESP32, o pino OUT é conectado ao pino 32 do ESP32, e o pino GND é ligado ao terra do microcontrolador. Para a leitura da tensão, são conectados dois cabos à rede elétrica, um na fase e outro no neutro. Essa configuração permite que o sensor realize a medição da tensão.
![Esquematico_TCC](https://github.com/user-attachments/assets/d0fcab7e-540e-4856-89ca-9c157639b0cc)

#### 2. Programação do código pela interface do arduino IDE

O código foi estruturado em três seções principais: __sensores, funções e envio de dados.__

Para otimizar o processamento, o código foi dividido em duas tarefas concorrentes, denominadas "task1" e "task2". A "task1" é responsável por toda a lógica de leitura e processamento dos sensores, enquanto a "task2" cuida do envio dos dados coletados para o banco de dados. Essa divisão garante eficiência e precisão no funcionamento do sistema.

Na seção de sensores, a biblioteca "EmonLib.h" é utilizada para a medição de energia elétrica. Essa biblioteca possibilita a leitura dos sinais dos sensores e a calibração para garantir a maior precisão possível. É importante ressaltar que o sensor de corrente possui uma limitação para medições abaixo de 0,5A devido a uma perturbação inicial. No entanto, essa limitação não impacta o projeto, que visa medir o consumo mensal de uma residência, já que os eletrodomésticos comuns, como geladeira e micro-ondas, consomem acima desse valor. A calibração dos sensores foi realizada com um alicate amperímetro (sensor de corrente) e um multímetro (sensor de tensão), resultando em medições muito próximas ao consumo real de energia elétrica.

A seção denominada "Funções" abriga as rotinas lógicas que precisam ser executadas periodicamente, como: conectar ao WiFi, conectar ao Firebase, obter dados em tempo real (dia e hora) e enviar dados.

A seção de envio de dados é responsável por armazenar as informações no banco de dados. Ela possui dois objetivos principais: alimentar o aplicativo "EnergyCheck", permitindo que o usuário acompanhe os dados de sua fatura, e garantir a persistência dos dados medidos em caso de interrupção no fornecimento de energia. Para isso, foi criada uma estrutura de armazenamento no Firebase Database, que guarda todas as informações necessárias para o correto funcionamento do sistema.

#### 3. Criação do banco de dados através do FireBase 

O Firebase é uma plataforma abrangente de desenvolvimento de aplicativos oferecida pelo Google, que fornece uma série de ferramentas e serviços para facilitar a criação de aplicativos móveis e web de alta qualidade. Neste projeto, o Firebase está sendo utilizado para dois propósitos principais:

Armazenamento de dados em tempo real (Realtime Database): O Firebase Realtime Database é um banco de dados NoSQL hospedado na nuvem que permite o armazenamento e a sincronização de dados em tempo real entre diversos dispositivos conectados. No contexto deste projeto, ele é utilizado para armazenar os dados de consumo de energia coletados pelos sensores, garantindo que essas informações estejam sempre atualizadas e acessíveis tanto pelo dispositivo ESP32 quanto pelo aplicativo "EnergyCheck".

Gerenciamento de contas de usuário (Authentication): O Firebase Authentication oferece um sistema de autenticação seguro e fácil de usar, permitindo que os usuários criem contas, façam login e gerenciem seus perfis de forma segura. No projeto, essa funcionalidade é essencial para garantir que apenas usuários autorizados tenham acesso aos dados de consumo de energia e ao aplicativo "EnergyCheck".

![Banco de dados](https://github.com/user-attachments/assets/ff8a3479-64bc-41db-af49-4a9b2d519c61)

#### 4. Criação do aplicativo

O aplicativo "EnergyCheck" foi desenvolvido utilizando a plataforma React Native e Node.js, sendo responsável por toda a interface do usuário (frontend) do projeto. Ele atua como a ponte de comunicação entre o usuário e o sistema, proporcionando uma experiência interativa e intuitiva.

Para garantir o funcionamento em tempo real, o aplicativo mantém uma conexão constante com o Firebase, recebendo e atualizando os dados na tela do usuário. Ele possui quatro telas principais:

Home: Exibe informações cruciais, como o preço da fatura atual, a estimativa de preço da próxima fatura e a potência total consumida.

Relatórios: Apresenta os preços das últimas três faturas e o histórico de consumo de energia elétrica, com a opção de filtrar os dados por semana ou dia.

Configurações: Mostra a bandeira tarifária vigente no mês e permite que o usuário defina o valor desejado para a próxima fatura. Quando o valor da fatura atingir 90% do valor estimado, o aplicativo envia uma notificação push.

Perfil: Exibe o nome e o e-mail do proprietário da conta, além de oferecer opções para alterar a senha e sair do aplicativo.



<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/bde9d78e-71cc-4266-b634-b260b9e33eed" alt="Tela 1 - Aplicativo" width="300"></td>
    <td><img src="https://github.com/user-attachments/assets/22f5f059-5419-4338-9dab-f3172640c491" alt="Tela 2 - Aplicativo" width="300"></td>
    <td><img src="https://github.com/user-attachments/assets/76ede817-e0bd-4a8d-8350-20ef3e31b4f5" alt="Tela 3 - Aplicativo" width="300"></td>
    <td><img src="https://github.com/user-attachments/assets/eebc538b-3ff3-4419-bb90-e774a232b825" alt="Tela 4 - Aplicativo" width="300"></td>
  </tr>
</table>





[Incluir e comentar sobre: Diagrama final do protótipo, descrição dos testes realizados, apresentação e análise dos resultados dos testes realizados, fotos, diagramas, tabelas comparativas.]

## Conclusão

### Dificuldades encontradas

[Apresente as dificuldades encontradas durante ao longo do desenvolvimento do seu trabalho.]

### Sugestões para trabalhos futuros

[Apresente suas sugestões de trabalhos futuros.]

## Referências

[Inserir todas as referências utilizadas. Sugere-se o uso do site referenciabibliografica.net para a geração das referências. Veja o exemplo abaixo.]