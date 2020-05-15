# Pré-requisitos
## Sistema operacional e versão Python
Sugerimos a utilização do **Ubuntu 16.04 LTS** com versão de **Python 3.6**. 

Além disso, vamos utilizar ambientes virtuais em Python, sugerimos a utilização de um gerenciador [Conda](https://docs.anaconda.com/anaconda/navigator/tutorials/) desses ambientes.

## 1) Instalando o Gym
Vamos utilizar o ambiente Gym para simulação em Aprendizado por reforço.

Para isso, abra um Terminal no Ubuntu e copie e cole o código abaixo (utilize CTRL+Shift+V no terminal):
```
git clone https://github.com/openai/gym.git \
cd gym \
pip install -e .
```
## 2) Instalando o Mujoco-Py
Para instalar o Mujoco-py, que vai utilizar o Mujoco, faça o download do Mujoco ([mujoco200](https://www.roboti.us/index.html)) e siga os passos de instalação. 

Não esqueça da sua **mjkey**. Você tem direito a 30 dias de graça para poder testar seus códigos.

Copie e cole o código abaixo no seu terminal e aguarde a instalação. Pode levar alguns minutos.

```
sudo apt install -y build-essential autoconf libtool pkg-config \
python-opengl python-pil python-pyrex python-pyside.qtopengl idle-python2.7 \
qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test \
libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl \
libgle3 python-dev libgl1-mesa-dev libgl1-mesa-glx libosmesa6-dev \ 
python3-scipy libglew-dev patchelf
```

Ao finalizar a instalação, só falta baixar o Mujoco-Py e instalá-lo. Copie e cole o código abaixo:


```
git clone https://github.com/openai/mujoco-py.git \
cd mujoco-py \
python3 setup.py install
```

## 3) Verificando a instalação
Agora no seu terminal, digite ```python3``` e digite, linha por linha, os comandos abaixo, para verificar se tudo está funcionando.

```python
import mujoco_py
import gym
env = gym.make('Hopper-v2')
env.render()
```

Caso apareça a imagem abaixo, significa que você está pronto para rodar a biblioteca de Transferência de Aprendizado! Siga o próximo tutorial.

## 4) Instalando os requisitos para interface
A interface exige o pacote PyQt5 e deve ser instalado com os seguintes comandos no seu terminal:

```python
pip install PyQt5
```

## 5) Pronto!
Agora você pode usar a biblioteca. Siga os próximos passos para utilizar a biblioteca.