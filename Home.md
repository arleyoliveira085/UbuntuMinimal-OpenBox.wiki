Olá esse tutorial é para aqueles que querem criar ou produzir uma distro de Linux-ubuntu com uso de hardware com 1gb de ram,coisa básica para aproveitar aquelas maquinas antigas que iriam para o linux.

Sistema é Ubuntu minimal ou seja modo texto,será instalado somente o essencial para o sistema.

configurando a area de trabalho para tamanho ideal.

Execute o comando : 
xrandr -> ele vai listar todas as resoluções disponiveis para o seu sistema.

veja e escolhar e depois execute o comando:

xrandr - "utilize a resolução da lista"

exemplo:

xrandr -s 1360x768 

e automaticamente ajusta a tela :P 
---------------------------------------
##########################################
#Montando pastas compartilhada no linux  #
##########################################
---------------------------------------

mount -t vboxsf pastacompartilhadacomvm /home/lubuntu/montado