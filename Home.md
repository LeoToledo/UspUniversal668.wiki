Bem-vindo ao repositório do projeto USP UNIVERSAL 668.

Aqui você encontrará os passos para instalar os programas necessários e iniciar sua trajetória em Aprendizado por Reforço, especificamente, na Transferência de Aprendizado com essas técnicas.

Caso você não tenha ainda passado pelos passos de instalação de requisitos, visite nossa seção ["Instalando requisitos"](https://github.com/EESC-MKGroup/UspUniversal668/wiki).

Esse manual foi escrito utilizando o **Ubuntu 16.04 LTS** como sistema operacional e versão **3.6 do Python.**

## Baixando o pacote
Para utilizar a biblioteca, basta ir na pasta [raiz](https://github.com/EESC-MKGroup/UspUniversal668) e clicar no comando no canto direito em "Clone or Download" e selecionar a opção "Download ZIP".

Para o usuário que está acostumado com o terminal, basta executar o comando abaixo para fazer uma cópia do diretório no seu pc. Para isso, é necessário ter uma [versão Git](sudo apt-get install git-all) instalada no seu pc.

```
git clone https://github.com/EESC-MKGroup/UspUniversal668
```

Depois, mude seu terminal para a nova pasta com o comando

```
cd UspUniversal668
```

## Nosso modelos: simulação numérica e de corpo rígido
O primeiro passo consiste no treinamento da rede que vai ser treinada com um modelo numérico.

A interface vem com um modelo pronto de um pêndulo invertido com base móvel, próprio do ambiente do ```gym```. Esse modelo possue apenas duas ações de controle: aplicar uma força para a direita na base ou uma força para a esquerda. 

O objetivo é deixar o pêndulo equilibrado em cima do carrinho. Caso o pêndulo saia da tela ou seu ângulo com a vertical seja maior que 15 graus, aquele episódio é abandonado e o treinamento recomeça.

![Pêndulo invertido de base móvel](https://github.com/LeoToledo/UspUniversal668/blob/master/images/ip_num.png)

```TODO```

![ip_mj](https://github.com/LeoToledo/UspUniversal668/blob/master/images/ip_mj.png)

## Passo 1: abrindo a interface

![interface](https://github.com/LeoToledo/UspUniversal668/blob/master/images/interface.png)

## Passo 2: configurando os parâmetros

O desenvolvimento da interface gráfica em python teve como objetivo oferecer maior
acessibilidade ao software de treinamento, permitindo que um número maior de usuários
possa manipulá-lo. A primeira etapa da interface é a seleção do modelo, parâmetros
referentes à simulação e definição do número de camadas e neurônios.

![](https://github.com/LeoToledo/UspUniversal668/blob/master/images/parametros.png)


## Passo 3: treinando o modelo numérico

A Figura abaixo apresenta um modelo físico que é utilizado para obter-se as equações
dinâmica do sistema. Este possui 2 graus de liberdade, sendo sua posição linear em
relação ao sistema de referência , além do ângulo que mede a posição do pêndulo em
relação à vertical. Assume-se massa ao pêndulo, massa à base, é o comprimento do
pêndulo e ele é simétrico (seu centro de massa é na metade do seu comprimento). Além
disso, a ação de controle disponível é a força que movimenta a base para a esquerda ou
para a direita. Despreza-se atritos na junta rotativa P e assume-se gravidade.

![](https://github.com/LeoToledo/UspUniversal668/blob/master/images/modelo-numerico.png)

Essas equações são utilizadas para implementar em um simulador numérico e
realizar a tarefa correspondente de projeto do controlador. Esse controlador treinará a
primeira rede neural com aprendizado por reforço profundo, sendo em seguida refinada com
transferência simulado-para-simulado, melhorando o desempenho da rede em um menor
tempo de treinamento.

## Passo 4: treinando o modelo de corpo rígido

Para o treinamento, utilizando o método DDQN - Double Deep Q-Learning. Uma
rede de Perceptrons Multi-Camadas com 4 camadas ocultas contendo 64, 32, 24 e 10
neurônios, respectivamente, foi suficiente para a resolução do problema. O fator de
desconto utilizado foi 0,99, a taxa de aprendizado 0,01 e a taxa de exploração inicialmente
recebe o valor 1 e sofre um decaimento de 0,01 a cada episódio, com uma limitação inferior
de 0,1. O número de episódios utilizados foi 500, com 1200 iterações por episódio.

Dado que a proposta envolve o treinamento utilizando o ambiente de simulação computacional Mujoco, há um espaço de ações infinito. O DDQN, por sua vez, é um método com tal espaço finito. Desse modo, foi necessário realizar uma discretização do espaço de ações da simulação. Desse modo, 2 ações foram fixadas: uma que levava a base móvel para a esquerda e outra para a direita. A Figura abaixo apresenta o gráfico de recompensa por episódio do treinamento com o modelo numérico com Mujoco.

![Recompensa por episódio - Modelo Numérico e Mujoco](https://github.com/LeoToledo/UspUniversal668/blob/master/images/MujocoxNumerico.png)

## Passo 5: transferência de aprendizado

```TODO```

Após o treinamento de ambos os modelos separadamente, foi realizado um teste para checagem do impacto da transferência de aprendizado. Primeiramente, foi realizado o treinamento no modelo numérico. Posteriormente, foram salvos os pesos da rede neural treinada. Então, no modelo com Mujoco, foram treinados dois casos: No primeiro, foram carregados inicialmente os pesos da rede treinada, ou seja, foi realizada a transferência de aprendizado. No segundo, nenhuma transferência foi realizada.

A Figura abaixo ilustra a comparação entre os dois cenários, comprovando a convergência mais rápida de modelos que utilizam treinamento prévio. O caso azul, com transferência de aprendizado, atinge os valores máximos de recompensa por volta de 800 iterações, enquanto o caso sem aprendizado (treinado direto no Mujoco), em mais de 1400 iterações, não atingiu ainda a máxima recompensa. Isso indica a potencialidade da técnica de transferência.

![Figura 15: Análise do impacto da transferência de aprendizado](https://github.com/LeoToledo/UspUniversal668/blob/master/images/ComTransferxSemTransfer.png)
