# Obedient Cat (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Obedient Cat (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a [prompt de comando](https://canaltech.com.br/utilitarios/o-que-e-um-prompt-de-comando). Seu objetivo é familiarizar o estudante com a execução de comandos e abertura de arquivos por meio dele.

- [Página do desafio](https://play.picoctf.org/practice/challenge/147)

A questão consiste em achar uma flag dentro de um arquivo por meio do terminal.

#### Análise Inicial

O desafio nos fornece inicialmente um arquivo para baixarmos e algumas dicas. Dentre elas, podemos destacar duas:

>*"To get the file accessible in your shell, enter the following in the Terminal prompt: $ wget https://mercury.picoctf.net/static/a5683698ac318b47bd060cb786859f23/flag"*
>*(Para tornar o arquivo acessível no seu shell, digite o seguinte no prompt do terminal: $ wget https://mercury.picoctf.net/static/a5683698ac318b47bd060cb786859f23/flag)*

>*"$ man cat"*

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para que possamos achar a flag.

#### Solução

O primeiro passo é rodar o seguinte comando para que obtenhamos o arquivo com a flag:

```bash
$ wget https://mercury.picoctf.net/static/a5683698ac318b47bd060cb786859f23/flag
```

[![Screenshot-2025-09-10-15-24-27.png](https://i.postimg.cc/RCWjQvNP/Screenshot-2025-09-10-15-24-27.png)](https://postimg.cc/6TNjBJVR)

Como sugerido pelas dicas, usaremos o [cat](https://www.hostinger.com/br/tutoriais/comando-cat-linux) para que possamos ver o texto que está dentro do arquivo baixado sem abrir ele. Usaremos o seguinte comando para isto:

```bash
$ cat flag
```

[![Screenshot-2025-09-10-15-25-48.png](https://i.postimg.cc/mkT14mzk/Screenshot-2025-09-10-15-25-48.png)](https://postimg.cc/TLH3qqcv)

#### Conclusão

Flag:
>`picoCTF{s4n1ty_v3r1f13d_4a2b35fd}`

Este desafio nos introduz ao uso de comandos básicos no terminal, além de mostrar que é possível extrair informações diretamente de arquivos sem abrí-los. Apesar de simples, ele nos mostra como é importante saber usar o terminal de comando (já que a cada desafio o usaremos mais e mais) e como é importante não abrir direto um arquivo cuja procedência não sabemos.