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

## Passo 1: simulação numérica
O primeiro passo consiste no treinamento da rede que vai ser treinada com um modelo numérico.

A interface vem com um modelo pronto de um pêndulo invertido com base móvel, próprio do ambiente do ```gym```. Esse modelo possue apenas duas ações de controle: aplicar uma força para a direita na base ou uma força para a esquerda. 

O objetivo é deixar o pêndulo equilibrado em cima do carrinho. Caso o pêndulo saia da tela ou o ângulo [f1] seja maior que $\pm 15 \degree$, aquele episódio é abandonado e o treinamento recomeça.

![Pêndulo invertido de base móvel](https://github.com/LeoToledo/UspUniversal668/blob/master/images/ip_num.png)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\theta