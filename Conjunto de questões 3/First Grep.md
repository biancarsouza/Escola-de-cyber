# First Grep (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: First Grep (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a exploração de arquivos.

- [Página do desafio](https://play.picoctf.org/practice/challenge/85)

A questão consiste em procurar a flag via terminal.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Can you find the flag in file? This would be really tedious to look through manually, something tells me there is a better way."*
>*(Você consegue encontrar a flag no arquivo? Seria muito tedioso procurar manualmente, mas algo me diz que existe uma maneira melhor.)*

Ele também nos disponibiliza o arquivo citado para download, que sabemos que será onde acharemos a flag. Ele também nos dá a seguinte dica:

>*"grep [tutorial](https://ryanstutorials.net/linuxtutorial/grep.php)"*

Agora sabemos como resovê-lo.

#### Solução

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para que possamos utilizar o grep. Além desta ferramenta que nos foi dada também faremos uso do [netcat](https://www.devmedia.com.br/netcat-o-canivete-suico-tcp-ip-revista-infra-magazine-8/26299) (o netcat para abrirmos o arquivo via terminal e o grep para filtrar o que estamos procurando). No terminal, abriremos o diretório onde se localiza o arquivo e rodaremos o seguinte comando:

```bash
cat file | grep picoCTF
```

[![Screenshot-2025-09-19-13-37-50.png](https://i.postimg.cc/BtWRRkV8/Screenshot-2025-09-19-13-37-50.png)](https://postimg.cc/CnNvqPYY)

#### Conclusão

Flag:
>`picoCTF{grep_is_good_to_find_things_dba08a45}`

Este desafio nos familiariza com a ação de abrir arquivos desconhecidos via terminal e a filtragem pelo que queremos para que não percamos muito tempo procurando linha por linha.