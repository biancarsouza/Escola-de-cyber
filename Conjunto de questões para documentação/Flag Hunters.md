# Flag Hunters (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Reverse Engineering

## Desafio: Flag Hunters (engenharia reversa)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a análise de código. Seu objetivo é familiarizar o estudante com a prática de analisar código existente e identificar como o fluxo do programa funciona.

- [Página do desafio](https://play.picoctf.org/practice/challenge/472)

A questão consiste compreender o código (que imprime linha por linha de um texto) e forçá-lo a imprimir uma parte "escondida" dele.

#### Análise Inicial

O desafio inicialmente fornece um código em [python](https://www.alura.com.br/artigos/python?srsltid=AfmBOop1Nm_Qad-WkDxAccjhh6APfctjNTNtc0RLJAwqAbaH-i7ZQyW3) que devemos baixar. Ao abrí-lo vemos a seguinte parte do código, onde nos é mostrado que a flag está armazenada em uma variável:

```python
secret_intro = \
'''Pico warriors rising, puzzles laid bare,
Solving each challenge with precision and flair.
With unity and skill, flags we deliver,
The ether’s ours to conquer, '''\
+ flag + '\n'
```

Ao longo do código também vemos que essa parte é adicionada ao começo do texto com a seguinte linha:

```python
song_flag_hunters = secret_intro +\
```

Voltando à página do desafio notamos um botão "Launch Instance" que pode nos ajudar. Ao pressioná-lo nos aparece a dica de conectar o programa com o [Netcat](https://www.devmedia.com.br/netcat-o-canivete-suico-tcp-ip-revista-infra-magazine-8/26299), usando o seguinte comando:

```bash
$ nc verbal-sleep.picoctf.net 58518
```

#### Solução

Para usarmos o Netcat, usaremos uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc). Ao executarmos o comando que nos foi dado, chegamos a seguinte parte:

[![Screenshot-2025-09-08-23-40-53.png](https://i.postimg.cc/zvrjmvF6/Screenshot-2025-09-08-23-40-53.png)](https://postimg.cc/2b0vhzJ7)

Em certo momento ele nos pede para entrar com alguma informação. Apenas pressionaremos o botão *enter* para ver o que acontecerá.

[![Screenshot-2025-09-08-23-43-07.png](https://i.postimg.cc/8PCv7Lcw/Screenshot-2025-09-08-23-43-07.png)](https://postimg.cc/hhHvwz97)

Podemos ver que não serviu de nada, o texto apenas continuou a ser lido e não nos fora mostrada a flag. Voltando ao código, vamos analisar qual a parte em que nos pede para entrar com algum texto:

```python
elif re.match(r"CROWD.*", line):
    crowd = input('Crowd: ')
    song_lines[lip] = 'Crowd: ' + crowd
    lip += 1
```

Nós sabemos que ao utilizar o comando *RETURN* poderíamos forçar a lida de qualquer linha, e como temos que ler desde o começo bastaria utilizarmos o comando *RETURN 0*, mas caso tentássemos isso ele apenas imprimiria "*Crowd: RETURN 0*" alguma vezes ao longo do código pois não o trataria como comando e sim como [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String). Para que funcionasse corretamente, entraremos com "*some_string;RETURN 0*".

[![Screenshot-2025-09-08-23-46-16.png](https://i.postimg.cc/QtLPtXqk/Screenshot-2025-09-08-23-46-16.png)](https://postimg.cc/Z9cjsz2C)

#### Conclusão

Flag:
>`picoCTF{70637h3r_f0r3v3r_836f0788}`

Este desafio nos faz perceber o quão importante é saber interpretar o código (e a questão em si) e também a saber manipulá-lo ao nosso favor, algo que nem sempre é feito com técnicas muito avançadas.