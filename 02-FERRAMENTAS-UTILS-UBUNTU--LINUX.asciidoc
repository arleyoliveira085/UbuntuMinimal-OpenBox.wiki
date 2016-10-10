--------------------------------------------------------------------------------------
####################################################################################
#                    FERRAMENTAS UTIL UBUNTU -LINUX                                #
####################################################################################
--------------------------------------------------------------------------------------                                                                                 

Passo 1. Abra um terminal;

Passo 2. Baixe o arquivo speedtest-li.py para o seu computador com o comando:

wget -O speedtest-cli https://raw.github.com/sivel/speedtest-cli/master/speedtest_cli.py

Passo 3. Torne o arquivo baixado um executável com o comando abaixo:

chmod +x speedtest-cli

Passo 4. Mova o arquivo para a pasta de binários do sistema:

sudo mv speedtest-cli /usr/bin/speedtest-cli

Passo 5. Agora, sempre que você quiser verificar a velocidade da internet, 
basta executar esse arquivo com o seguinte comando no Terminal:

speedtest-cli
--------------------------------------------------------------------------------------
####################################################################################
#            TROCANDO O NOME "ÁREA DE TRABALHO" por "Desktop                       #
####################################################################################
-------------------------------------------------------------------------------------- 
comandos para facilitar a sua vida,troque o nome de area de trabalho para desktop

Como resolver:

Abra o terminal e execute o comando  nano ~/.config/user-dirs.dirs


O arquivo é bem simples, onde está:

XDG_DESKTOP_DIR=”$HOME/Área de Trabalho”

Troque por:

XDG_DESKTOP_DIR=”$HOME/Desktop”

salve e saia do arquivo

execute o comando:
xdg-user-dirs-update

e depois:

mv Área\ de\ Trabalho/ Desktop
  