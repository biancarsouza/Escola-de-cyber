# Tab, Tab, Attack (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Tab, Tab, Attack (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a exploração de arquivos.

- [Página do desafio](https://play.picoctf.org/practice/challenge/176)

A questão consiste em procurar a flag via terminal.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Using tabcomplete in the terminal will add years to your life, esp. when dealing with long rambling directory structures and filenames: Addadshashanammu.zip"*
>*Usar tabcomplete no terminal adicionará anos à sua vida, especialmente ao lidar com longas estruturas de diretório e nomes de arquivo: Addadshashanammu.zip*

#### Solução

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc). A primeira coisa que faremos será extrair o [arquivo zip](https://www.dropbox.com/pt_BR/resources/what-is-a-zip-file) que nos foi disponibilizado para download com o seguinte comando:

```bash
unzip Addadshashanammu.zip
```

Depois digitaremos "cd" e pressionaremos o botão "Tab" sete vezes, o que nos guiará até a última pasta:
```bash
cd Addadshashanammu/Almurbalarammi/Ashalmimilkala/Assurnabitashpi/Maelkashishi/Onnissiralis/Ularradallaku
```

[![Screenshot-2025-10-14-19-39-27.png](https://i.postimg.cc/R0fC1QQm/Screenshot-2025-10-14-19-39-27.png)](https://postimg.cc/Lq9M2PbQ)

Agora que estamos dentro da pasta final, utilizaremos o comando [ls](https://www.freecodecamp.org/portuguese/news/o-comando-ls-do-linux-como-listar-arquivos-em-um-diretorio-e-flags-de-opcao/) para vermos quais arquivos temos dentro dela.

[![Screenshot-2025-10-14-19-45-07.png](https://i.postimg.cc/3JDqxSKK/Screenshot-2025-10-14-19-45-07.png)](https://postimg.cc/gnmsMKX5)

Achamos então um arquivo chamado "fang-of-haynekhtnamet", que executaremos utilizando o comando:

```bash
./fang-of-haynekhtnamet
```

[![Screenshot-2025-10-14-19-49-12.png](https://i.postimg.cc/vZhkJ18M/Screenshot-2025-10-14-19-49-12.png)](https://postimg.cc/Yv4dgCmy)

#### Conclusão

Flag:
>`picoCTF{l3v3l_up!_t4k3_4_r35t!_6f332f10}`

Este desafio nos familiariza com a extração de arquivos de uma pasta zip via terminal, além de sua execução, parte importante da manipulação de arquivos.