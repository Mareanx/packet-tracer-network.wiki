<br>
<img src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" height="250">

### Disciplina: Redes I
### Curso: Bacharelado em Ciência da Computação 
### Aluna: Mariana Ribeiro
### Professor: 
<br>

## Introdução 
Esta wiki foi elaborada para apresentar e informatizar o projeto desenvolvido na disciplina de Redes I, utilizando o simulador Cisco Packet Tracer. O objetivo principal do projeto é oferecer uma visão abrangente dos passos essenciais para construir uma rede de computadores eficiente. A abordagem engloba desde a configuração de endereços IP até a conexão com outras redes.

<br>

## Contexto do Projeto - Parte 1:
Neste projeto, o objetivo é criar uma infraestrutura de rede para a Empresa EHNOS, conectando 25 computadores e proporcionando acesso à internet. Como responsável por tecnologia, a tarefa envolve a organização e montagem completa da rede, atendendo às expectativas do proprietário.

## **Solicitações do Proprietário:**
### **1.Conectividade para 25 Computadores:**
O proprietário expressou a necessidade de conectar todos os 25 computadores da empresa em uma única rede. Isso envolve a criação de segmentações distintas para melhor gerenciamento e organização.
### **2.Segmentação da Rede por Classes de Endereços:**
Foi solicitada a segmentação da rede em três classes de endereços diferentes, distribuídas de acordo com o número de computadores em cada segmento.
### **3.Interligação entre Redes:**
O proprietário expressou o interesse em garantir a comunicação eficiente entre as diferentes redes, enfatizando a interligação adequada para facilitar a colaboração e o compartilhamento de recursos.
### **4.Desenho (Layout) da Estrutura:**
Além da funcionalidade, o proprietário solicitou um desenho visual (layout) que represente claramente a disposição dos equipamentos na infraestrutura de rede, proporcionando uma visão abrangente.
<br> 

## **Abordagem do Projeto:**
### **1. Equipamentos:**

A configuração dos equipamentos incluirá:
* 2 Hubs
* 3 Switches
* 1 Roteador

Cada rede será configurada com IPs específicos, seguindo a segmentação proposta.
### **2. Tipo de Cabo:**
A seleção recaiu sobre cabos Ethernet Cat6 Straight-Through, uma escolha estratégica que combina eficiência na transferência de arquivos com a garantia de alta velocidade de transmissão de dados. Esses cabos, configurados com disposição consistente de fios em ambas as extremidades (Straight-Through), proporcionam um desempenho superior. A categoria Cat6 assegura a largura de banda necessária para atender às demandas de redes modernas, oferecendo conectividade eficiente e de alta performance.

### **3. Sistema Operacional**
o Windows 10 foi utilizado como sistema operacional padrão para garantir uniformidade e compatibilidade.

### **4. Topologia de Layout Estrela:**
Foi utilizada uma topologia de layout visual seguindo o modelo de topologia estrela para representar a disposição dos equipamentos e a interconexão entre as redes. Nesse arranjo, cada computador será diretamente conectado a um switch central, formando uma estrutura em estrela.

## **Equipamentos Utilizados**
* 10 Computadores Classe A
* 10 Computadores Classe B
* 5 Computadores Classe C
* 3 Switchs 2609-24TTT: conhecido por fornecer um desempenho confiável, essencial para redes corporativas e ambientes de campus
* 2 hub's
* 1 Router 2911: projetado para oferecer um desempenho robusto, adequado para redes de médio a grande porte (em caso de expansão, pode oferecer um ótimo desempenho) 



![Captura de ecrã de 2023-12-11 06-05-45](https://github.com/Mareanx/packet-tracer-network/assets/104228036/86e30b8b-987e-44b9-ab95-ea4cc3b42874)

## **Organização da Rede**
Como dito anteriormente, a topologia utilizada foi a estrela e as principais vantagens que influenciaram essa escolha são: 
### **Facilidade de Manutenção:**
 * A topologia estrela simplifica a identificação e resolução de problemas na rede. Falhas em dispositivos podem ser facilmente localizadas e isoladas, facilitando a manutenção e reduzindo o tempo de inatividade.
### **Desempenho:**
 * Cada dispositivo na rede tem uma conexão dedicada ao switch central, eliminando a competição por largura de banda. Isso resulta em um melhor desempenho global da rede, especialmente em comparação com topologias onde os dispositivos compartilham a mesma linha de comunicação.
### Fácil Expansão:
* A adição de novos dispositivos à rede é simplificada. Basta conectar o novo dispositivo ao switch central, permitindo uma expansão fácil e eficiente da rede conforme as necessidades crescem.


![Captura de ecrã de 2023-12-11 06-22-44](https://github.com/Mareanx/packet-tracer-network/assets/104228036/c70a1c2e-4c96-440c-98b9-4684ff21633e)


## Dispositivos de Classe A - Faixa de IP 26.10.1.0:
A Classe A possui uma faixa de endereços IP entre 26.10.1.1 e 26.10.1.30. 
O Gateway padrão em todos os dispositivos é 26.10.1.254



![Captura de ecrã de 2023-12-11 11-32-38](https://github.com/Mareanx/packet-tracer-network/assets/104228036/eec5aee0-ea20-4e9f-a625-86514570f5f2)

![Captura de ecrã de 2023-12-11 11-35-50](https://github.com/Mareanx/packet-tracer-network/assets/104228036/b4867516-1040-4c56-bd36-030e403a656a)

## Dispositivos de Classe B - Faixa de IP 170.162.1.0: 
A Classe B possui uma faixa de endereços IP entre 170.162.1.1 e 170.162.1.15.
O Gateway padrão em todos os dispositivos é 170.162.1.254



![Captura de ecrã de 2023-12-11 11-43-46](https://github.com/Mareanx/packet-tracer-network/assets/104228036/4e990c98-0f43-417b-83aa-ea95095e3fe1)

![Captura de ecrã de 2023-12-11 11-43-20](https://github.com/Mareanx/packet-tracer-network/assets/104228036/b3d68fce-8ed8-4771-9dbb-43a53b90888b)

## Dispositivos de Classe C - Faixa de IP 195.162.1.0
A Classe C possui uma faixa de dispositivos de endereços IP entre 195.162.1.4 e 195.162.1.16. O Gateway padrão em todos os dispositivos é 195.162.1.254

![Captura de ecrã de 2023-12-11 11-48-21](https://github.com/Mareanx/packet-tracer-network/assets/104228036/3d6b29c6-c254-4a65-bb85-5c873f51a8fd)

![Captura de ecrã de 2023-12-11 11-49-33](https://github.com/Mareanx/packet-tracer-network/assets/104228036/035fb823-88c0-4551-8493-3a17c3f769de)

## Conexão das 3 redes
A conexão das redes é feita através do roteador. Para que a conexão seja bem sucedida é necessário configurar as placas GigabitEthernet de acordo com os Gateways utilizados nos dispositivos, assim temos a seguinte configuração: 


![Captura de ecrã de 2023-12-11 11-51-24](https://github.com/Mareanx/packet-tracer-network/assets/104228036/36bfc37b-894f-4c84-8f58-85751d3e5470)
![Captura de ecrã de 2023-12-11 11-51-39](https://github.com/Mareanx/packet-tracer-network/assets/104228036/b6fc5efe-0d3b-461f-bc9e-485f1febf7ea)
![Captura de ecrã de 2023-12-11 11-51-43](https://github.com/Mareanx/packet-tracer-network/assets/104228036/331ca99a-0a70-4b0f-b2cd-7d3b04972fb8)

## Teste de Ping
Para testar se a conexão entre as redes foi bem sucedida foi feito teste de ping. Utilizando o PC 1 de Classe A foi realizado o teste de ping entre todos os dispositivos do prédio 1.

### Teste dos Dispositivos de Classe A: 
![Captura de ecrã de 2023-12-04 00-04-15](https://github.com/Mareanx/packet-tracer-network/assets/104228036/fa541898-7b2e-4d29-ac8e-5628b63c4246)
![Captura de ecrã de 2023-12-10 06-44-56](https://github.com/Mareanx/packet-tracer-network/assets/104228036/f8e61048-8746-4fc9-852b-c3dd5e944323)
![Captura de ecrã de 2023-12-10 06-45-12](https://github.com/Mareanx/packet-tracer-network/assets/104228036/b5d12ba4-bc6f-46ff-9c8c-902275ab9227)

![Captura de ecrã de 2023-12-10 06-45-48](https://github.com/Mareanx/packet-tracer-network/assets/104228036/a887bf85-47f0-470c-96ba-8549328095dc)

![Captura de ecrã de 2023-12-10 06-46-14](https://github.com/Mareanx/packet-tracer-network/assets/104228036/59b7838e-8eef-4ed4-8fba-df875265aede)
![Captura de ecrã de 2023-12-10 06-46-20](https://github.com/Mareanx/packet-tracer-network/assets/104228036/47a713ec-ff5a-4e81-81be-ddfd9c1a4de2)

### Teste dos Dispositivos de Classe B: 



![Captura de ecrã de 2023-12-10 19-52-12](https://github.com/Mareanx/packet-tracer-network/assets/104228036/44df3911-678d-4989-9e46-a1f33a6dd687)

![Captura de ecrã de 2023-12-10 19-52-26](https://github.com/Mareanx/packet-tracer-network/assets/104228036/ac143dd7-fb34-4804-9f4d-386b4799293f)

![Captura de ecrã de 2023-12-10 19-53-14](https://github.com/Mareanx/packet-tracer-network/assets/104228036/7d8d3c05-1c22-4c43-a61d-c853a444ee45)

![Captura de ecrã de 2023-12-10 19-52-41](https://github.com/Mareanx/packet-tracer-network/assets/104228036/71d85f05-e124-4214-9a05-b5413c74b7c4)

![Captura de ecrã de 2023-12-10 19-53-00](https://github.com/Mareanx/packet-tracer-network/assets/104228036/296c747d-3f18-4d69-9d2a-3c332a7bd918)

### Teste dos Dispositivos de Classe C: 




![Captura de ecrã de 2023-12-10 19-53-14](https://github.com/Mareanx/packet-tracer-network/assets/104228036/6c5fac70-f2e6-463b-85ab-e7a9c66fa9fb)
![Captura de ecrã de 2023-12-10 19-53-21](https://github.com/Mareanx/packet-tracer-network/assets/104228036/6f3b9365-e0d2-49d0-bf59-22c439629577)
![Captura de ecrã de 2023-12-10 19-53-27](https://github.com/Mareanx/packet-tracer-network/assets/104228036/2bf15bc8-be25-4e4f-9398-2e9064dca07e)
![Captura de ecrã de 2023-12-10 19-53-35](https://github.com/Mareanx/packet-tracer-network/assets/104228036/166a662e-1058-4e5c-bb0d-68e7596bb5b4)



![Untitled ‑ Made with FlexClip (4)](https://github.com/Mareanx/packet-tracer-network/assets/104228036/54dd0d92-3dd6-45d2-8500-9c88ef578be5)
















