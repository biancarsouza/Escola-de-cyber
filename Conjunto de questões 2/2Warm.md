# 2Warm (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: 2Warm (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a conversão de [base decimal](https://mundoeducacao.uol.com.br/matematica/sistema-numeracao-decimal.htm) para [base binária](https://brasilescola.uol.com.br/matematica/sistema-numeracao-binaria.htm).

- [Página do desafio](https://play.picoctf.org/practice/challenge/86)

A questão consiste em passar um número de uma base para outra para que achemos a flag.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Can you convert the number 42 (base 10) to binary (base 2)?"*
>*(Você pode converter o número 42 (base 10) para binário (base 2)?)*

Só isso não nos fala como obter a flag exatamente, então vamos olhar a dica que o exercício nos dá.

>*"Submit your answer in our competition's flag format. For example, if your answer was '11111', you would submit 'picoCTF{11111}' as the flag."*
>*(Envie sua resposta no formato de bandeira da nossa competição. Por exemplo, se sua resposta foi "11111", você enviaria "picoCTF{11111}" como bandeira.)*

Agora sabemos como resovê-lo.

#### Solução

Vamos usar o site [RapidTables](https://www.rapidtables.com/convert/number/decimal-to-binary.html?x=42) para converter de decimal para binário.

[![KIX3w5F.md.png](https://iili.io/KIX3w5F.md.png)](https://freeimage.host/i/KIX3w5F)

#### Conclusão

Flag:
>`picoCTF{101010}`

Este desafio nos familiariza com a conversão de bases, algo muito comum e útil no mundo da tecnologia.