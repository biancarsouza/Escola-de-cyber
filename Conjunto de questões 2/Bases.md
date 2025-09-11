# Bases (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Bases (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a decodificação de [base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64).

- [Página do desafio](https://play.picoctf.org/practice/challenge/86)

A questão consiste decodificar uma [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) para que achemos a flag.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"What does this bDNhcm5fdGgzX3IwcDM1 mean? I think it has something to do with bases."*
>*(O que significa bDNhcm5fdGgzX3IwcDM1? Acho que tem algo a ver com bases.)*

Só isso não nos fala como obter a flag exatamente, então vamos olhar a dica que o exercício nos dá.

>*"Submit your answer in our flag format. For example, if your answer was 'hello', you would submit 'picoCTF{hello}' as the flag."*
>*(Envie sua resposta em nosso formato de sinalizador. Por exemplo, se sua resposta foi "olá", você enviaria "picoCTF{olá}" como sinalizador.)*

Agora sabemos como resovê-lo.

#### Solução

Seu enunciado menciona que a string tem algo a ver com bases e, considerando o seu alfabeto, podemos suspeitar que ela está em base 64. Vamos usar o site [CyberChef](https://gchq.github.io/CyberChef) para decodificar a string.

[![KIXEZjn.md.png](https://iili.io/KIXEZjn.md.png)](https://freeimage.host/i/KIXEZjn)

#### Conclusão

Flag:
>`picoCTF{l3arn_th3_r0p35}`

Este desafio nos familiariza com a decodificação de strings, mais especificamente a de uma string que está em base 64, algo comum em CTFs.