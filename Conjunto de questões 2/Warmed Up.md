# Warmed Up (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Warmed Up (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a conversão de [base hexadecimal](https://canaltech.com.br/produtos/o-que-e-sistema-hexadecimal) para [base decimal](https://mundoeducacao.uol.com.br/matematica/sistema-numeracao-decimal.htm).

- [Página do desafio](https://play.picoctf.org/practice/challenge/58)

A questão consiste converter um número de base hexadecimal para base decimal para que achemos a flag.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"What is 0x3D (base 16) in decimal (base 10)?"*
>*(O que é 0x3D (base 16) em decimal (base 10)?)*

Só isso não nos fala como obter a flag exatamente, então vamos olhar a dica que o exercício nos dá.

>*"Submit your answer in our flag format. For example, if your answer was '22', you would submit 'picoCTF{22}' as the flag."*
>*(Envie sua resposta em nosso formato de bandeira. Por exemplo, se sua resposta foi "22", você enviaria "picoCTF{22}" como bandeira.)*

Agora sabemos como resovê-lo.

#### Solução

Vamos usar o site [RapidTables](https://www.rapidtables.com/convert/number/decimal-to-binary.html?x=42) para converter de decimal para binário.

[![KINWyf1.md.png](https://iili.io/KINWyf1.md.png)](https://freeimage.host/i/KINWyf1)

#### Conclusão

Flag:
>`picoCTF{61}`

Este desafio nos familiariza com a conversão de bases, algo muito comum e útil no mundo da tecnologia.