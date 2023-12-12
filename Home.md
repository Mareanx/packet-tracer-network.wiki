<br>

<table border="1">
    <tr>
        <td><img src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" height="250"" alt="Ifma"></td>
        <td>
            <p>Disciplina: Redes I</p>
            <p>Curso: Bacharelado em Ciência da Computação </p>
            <p>Professor: <a href=""https://github.com/agenteph>Paulo Henrique Barbosa</p>
            <p> Aluna: Mariana Ribeiro</p>
        </td>
    </tr>
</table>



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

### Teste no modo simulação: 




https://github.com/Mareanx/packet-tracer-network/assets/104228036/75e9057d-4066-4fe9-98c3-d4bf47536ed5







## Contexto do Projeto - Parte 2:Expansão para Filial
Após o sucesso na implementação da rede principal da Empresa EHNOS, surge a necessidade de expandir a infraestrutura para uma nova filial. O proprietário confia na expertise em redes e solicita a criação de uma rede completa no segundo prédio, com comunicação eficiente entre ambas as filiais.

## Solicitações do Proprietário para a Nova Filial:
### **1. Adição de 25 Computadores:**
Integração de 25 novos dispositivos na nova filial, compreendendo 15 computadores fixos e 5 notebooks com conectividade Wi-Fi.

### **2. Roteadores Wi-Fi:**
Inclusão de 2 roteadores Wi-Fi para proporcionar conectividade sem fio em ambientes específicos.

### **3. Endereços Automáticos:**
Configuração de um serviço de endereços automáticos para a nova rede, simplificando a gestão de IPs.

### **4.Conectividade entre Prédio Principal e Filial:**
Estabelecimento de uma comunicação total entre as duas filiais, permitindo o compartilhamento de arquivos e recursos de forma eficiente.

### **5. Dois Ambientes para Reuniões:**
Implementação de dois ambientes específicos para reuniões, garantindo conectividade estável e confiável.

## Abordagem do Projeto - Parte 2:
### 1. Equipamentos: 
* 20 Computadores de Classe A
* 5 Computadores de Classe B (Laptops)
* 1 Roteador 
* 2 Acess Point (wireless)
* 1 Servidor (DHCP - IPS AUTOMÁTICOS)
* 1 Multislayer Switch 3560
* 4 Switch's 2960

Cada rede será configurada com IPs específicos, seguindo a segmentação proposta.

![Captura de ecrã de 2023-12-11 18-59-25](https://github.com/Mareanx/packet-tracer-network/assets/104228036/24625912-eed5-44a2-bd77-4bcbdaf786a1)


### 2. Tipo de Cabo:
A seleção recaiu sobre cabos Ethernet Cat6 Straight-Through, em alguns casos foi feita a utilização de cabos Cross-Over.

### **3. Sistema Operacional**
o Windows 10 foi utilizado como sistema operacional padrão para garantir uniformidade e compatibilidade.

### **4. Topologia de Layout Estrela:**
Assim como no primeiro prédio, a topologia estrela foi mantida

## Organização da Rede: 


![Captura de ecrã de 2023-12-11 19-03-42](https://github.com/Mareanx/packet-tracer-network/assets/104228036/1f4e777c-03a2-4fd7-a812-807532e3494e)

### Dispositivos de Classe A - IPS 10.10.1.0
Os dispositivos dessa Classe possuem ips entre 10.10.1.1 e 10.10.1.28.
A escolha dos ips foi feita de forma automática (DHCP) através do servidor 

![Captura de ecrã de 2023-12-11 19-06-45](https://github.com/Mareanx/packet-tracer-network/assets/104228036/4125c7c3-f507-45da-ad9d-9a76ba82e556)

![Captura de ecrã de 2023-12-11 19-16-35](https://github.com/Mareanx/packet-tracer-network/assets/104228036/8ac2f92c-8649-4900-a157-f40b5e7709f6)



### Dispositivos de Classe B (sala 1) - IPS 162.167.1.0
Os dispositivos dessa Classe possuem ips entre 162.167.1.10 e 162.167.1.15. O Gateway padrão é de 162.167.1.254
![Captura de ecrã de 2023-12-11 19-12-47](https://github.com/Mareanx/packet-tracer-network/assets/104228036/443a7bf3-28d7-40d8-8b89-1465b28ee492)


![Captura de ecrã de 2023-12-11 19-17-23](https://github.com/Mareanx/packet-tracer-network/assets/104228036/1cf8b5f2-e4ca-406f-b1a7-84fe3f2834d0)



### Dispositivos de Classe B (sala 2) - IPS 161.168.1.0
Os dispositivos dessa Classe possuem ips entre 161.168.1.1 e 162.167.1.2. O Gateway padrão é de 161.168.1.254


![Captura de ecrã de 2023-12-11 19-15-00](https://github.com/Mareanx/packet-tracer-network/assets/104228036/7e4bf42c-116a-410a-8e52-3ed8ebc37f9d)

![Captura de ecrã de 2023-12-11 19-18-25](https://github.com/Mareanx/packet-tracer-network/assets/104228036/33663d41-4752-4b9e-a279-459bec2cc39b)

## Conexão das 3 redes
A conexão das redes é feita através do roteador. Para que a conexão seja bem sucedida é necessário configurar as placas GigabitEthernet de acordo com os Gateways utilizados nos dispositivos, assim temos a seguinte configuração: 

![Captura de ecrã de 2023-12-11 19-27-53](https://github.com/Mareanx/packet-tracer-network/assets/104228036/923ef3ae-1e72-4fd3-a823-581dde616ec8)
![Captura de ecrã de 2023-12-11 19-27-59](https://github.com/Mareanx/packet-tracer-network/assets/104228036/c29c699f-d01d-433b-9b4c-26c9fea810c2)
![Captura de ecrã de 2023-12-11 19-28-07](https://github.com/Mareanx/packet-tracer-network/assets/104228036/28b8d3a1-b0f1-4ec0-abf5-d4ffe4f2125a)

## Teste de Ping
Para testar se a conexão entre as redes foi bem sucedida foi feito teste de ping. Utilizando o PC 1 de Classe A foi realizado o teste de ping entre todos os dispositivos do prédio 2.

### Teste dos Dispositivos de Classe A: 
![Captura de ecrã de 2023-12-11 19-25-53](https://github.com/Mareanx/packet-tracer-network/assets/104228036/de803ece-ba6c-4b96-91f3-b27f5cd42f45)
* Configuração do Server:

![Captura de ecrã de 2023-12-11 20-27-16](https://github.com/Mareanx/packet-tracer-network/assets/104228036/3b2a3d77-fd40-4e83-851d-a2d11e2999a0)


### Teste dos Dispositivos de Classe B(Sala 1): 

![Captura de ecrã de 2023-12-11 19-36-23](https://github.com/Mareanx/packet-tracer-network/assets/104228036/8853fccf-3fb2-4976-9095-6c02f917327f)

### Teste dos Dispositivos de Classe B(Sala 2): 
![Captura de ecrã de 2023-12-11 19-38-55](https://github.com/Mareanx/packet-tracer-network/assets/104228036/1a30bf36-0380-4070-9bb0-817703a8e074)


## Teste no modo simulação: 


[SimulacaoPredio2.webm](https://github.com/Mareanx/packet-tracer-network/assets/104228036/762ad794-9915-4762-85ba-fc026f932cf3)

## Teste de Conectividade entre os dois prédios:
* Por ping:

![Captura de ecrã de 2023-12-11 20-18-55](https://github.com/Mareanx/packet-tracer-network/assets/104228036/633a98e6-fa5b-4e50-b9c7-c5a30adca726)

* Pelo modo simulação: 

[conectividade predio 1 e predio 2.webm](https://github.com/Mareanx/packet-tracer-network/assets/104228036/5ea8e7fb-93fd-4a0e-b14f-7ad685f4ed95)

# Conclusão: 
Em síntese, a conclusão geral destaca a eficácia das soluções implementadas em ambas as fases do projeto. A abordagem técnica adotada, aliada à escolha de equipamentos e configurações adequadas, resultou em redes que atendem às exigências de conectividade, segurança e escalabilidade. A confiança depositada pelo proprietário na continuidade do projeto ressalta o sucesso da implementação da infraestrutura de rede na Empresa EHNOS

<br>

Anexo do arquivo: https://github.com/Mareanx/packet-tracer-network/blob/main/redecompleta.pkt








