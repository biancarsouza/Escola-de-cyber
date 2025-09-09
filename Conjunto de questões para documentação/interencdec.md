# interencdec (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Cryptography

## Desafio: interencdec (criptografia)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a criptografia. Seu objetivo é familiarizar o estudante com diferentes tipos de criptografia.

- [Página do desafio](https://play.picoctf.org/practice/challenge/418)

A questão consiste em decriptografar uma string para acharmos a flag.

#### Análise Inicial

O desafio inicialmente fornece um arquivo para baixarmos, que ao abrirmos nos dá a seguinte [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String): "*YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclh6ZzVNR3N5TXpjNWZRPT0nCg==*". Seu enunciado nos diz o seguinte:

>*"Can you get the real meaning from this file?"*
>*(Você consegue entender o significado real deste arquivo?)*

Também temos uma dica:

>*"Engaging in various decoding processes is of utmost importance"*
>*(O envolvimento em vários processos de decodificação é de extrema importância)*

#### Solução

Graças ao "==" no final da string e também ao alfabeto de seus caracteres podemos reconhecer que ela se encontra codificada em [Base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64). Para decodificá-la usaremos o [CyberChef](https://gchq.github.io/CyberChef).

[![imagem-2025-09-09-011058486.png](https://i.postimg.cc/1XDMjwxL/imagem-2025-09-09-011058486.png)](https://postimg.cc/YLq144C3)

Nos é retornada a seguinte string: *b'd3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrXzg5MGsyMzc5fQ=='*. Se removermos o b que temos no começo e as aspas simples presentes, teremos mais uma string em Base 64. Vamos fazê-lo e decodificá-la novamente.

[![imagem-2025-09-09-011302711.png](https://i.postimg.cc/VLDXLDFK/imagem-2025-09-09-011302711.png)](https://postimg.cc/xcNX6Ghm)

Agora temos a seguinte string: *wpjvJAM{jhlzhy_k3jy9wa3k_890k2379}*. Seu formato nos lembra o de uma flag típica do picoCTF, mas ainda está criptografada. Podemos deduzir que se trata de uma cifra de substituição simples, então usaremos o site [dcode](https://www.dcode.fr/caesar-cipher) para achar a flag, site que usa um [algoritmo de força bruta](https://www.freecodecamp.org/portuguese/news/algoritmos-de-forca-bruta-explicados) para achar resultados.

[![imagem-2025-09-09-012125265.png](https://i.postimg.cc/zv9Q68Pc/imagem-2025-09-09-012125265.png)](https://postimg.cc/QKJSWGDQ)

#### Conclusão

Flag:
>`picoCTF{caesar_d3cr9pt3d_890d2379}`

Este desafio nos faz aprender a identificar padrões em strings codificadas e a utilizar uma sequência de codificações simples e variadas, e apesar de ser um desafio fácil acaba sendo um pouco cansativo e nos coloca para pensar demasiado.