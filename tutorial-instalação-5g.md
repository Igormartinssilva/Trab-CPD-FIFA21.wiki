Universidade Federal do Rio Grande do Sul - Instituto de Informática 
Orientador: Prof. Dr. Juliano Araújo Wickbolt
Aluno: Igor Martins Silva

Tutorial instalação srsRan-5G(srsRAN Project)

Atualizado:27/09/2023

foi usado o Ubuntu terminal 20.04.6 LTS no computador

→ Instalação do núcleo do 5g(Open5GS Core)

1.0 -  Precisa-se ter instalado no computador o cmake e o gcc.

2.0 – Você precisa instalar as ferramentas e dependências de varias distribuições com o seguinte comando:

 	sudo apt-get install cmake make gcc g++ pkg-config libfftw3-dev libmbedtls-dev libsctp-dev libyaml-cpp-dev libgtest-dev
3.0 – precisa instalar o drive UHD para os USRPs funcionarem.

3.1 – pode entrar diretamente no site da Ettus e fazer a instalação do drive com o seguinte comando:

	sudo apt-get install libuhd-dev uhd-host