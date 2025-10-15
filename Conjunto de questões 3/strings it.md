# strings it (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: strings it (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a exploração de arquivos.

- [Página do desafio](https://play.picoctf.org/practice/challenge/37)

A questão consiste em procurar a flag via terminal.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Can you find the flag in file without running it?"*
>*(Você consegue encontrar a flag no arquivo sem executá-lo?)*

Ele também nos disponibiliza o arquivo citado para download, que sabemos que será onde acharemos a flag. Ele também nos dá a seguinte dica:

>*"[strings](https://linux.die.net/man/1/strings)"*

Agora sabemos como resovê-lo.

#### Solução

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para que possamos utilizar o strings. Também combinaremos seu uso com o uso do [grep](https://guialinux.uniriotec.br/grep), para que filtremos pelo padrão das flags ("picoCTF") e não tenhamos que ler linha por linha. No terminal, abriremos o diretório onde se localiza o arquivo e rodaremos o seguinte comando:

```bash
strings --all strings | grep "picoCTF"
```

[![Screenshot-2025-09-19-13-55-46.png](https://i.postimg.cc/FzQ0kxdt/Screenshot-2025-09-19-13-55-46.png)](https://postimg.cc/sQwMt74K)

#### Conclusão

Flag:
>`picoCTF{5tRIng5_1T_d66c7bb7}`

Este desafio nos familiariza com a extração de sequências de caracteres imprimíveis de arquivos binários, como executáveis ou arquivos de objeto, além de nos ajudar a treinar a filtragem de caracteres.