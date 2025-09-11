# Mod 26 (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Mod 26 (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a decodificação de [ROT13](hhttps://calculareconverter.com.br/rot13-decoder).

- [Página do desafio](https://play.picoctf.org/practice/challenge/144)

A questão consiste decodificar uma [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) para que achemos a flag.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Cryptography can be easy, do you know what ROT13 is? cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_jdJBFOXJ}"*
>*(A criptografia pode ser fácil. Você sabe o que é ROT13? cvpbPGS{arkg_gvzr_V'yy_gel_2_ebhaqf_bs_ebg13_jdJBFOXJ})*

#### Solução

O formato desde string nos lembra o formato padrão das flags do picoCTF, vamos então usar o site [DCode](https://www.dcode.fr/caesar-cipher) para decodificá-la.

[![KINAqVR.md.png](https://iili.io/KINAqVR.md.png)](https://freeimage.host/i/KINAqVR)

#### Conclusão

Flag:
>`picoCTF{next_time_I'll_try_2_rounds_of_rot13_wqWOSBKW}`

Este desafio nos familiariza com a decodificação de strings, mais especificamente a de uma string que está em ROT13, algo comum em CTFs.