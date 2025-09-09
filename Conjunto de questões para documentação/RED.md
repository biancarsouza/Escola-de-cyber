# RED (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Forensics

## Desafio: RED (ciência forense)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a esteganografia e decodificação. Seu objetivo é introduzir o estudante com a extração de informações ocultas em arquivos de imagem.

- [Página do desafio](https://play.picoctf.org/practice/challenge/460)

A questão consiste em achar uma [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) oculta em uma imagem e decodificá-la.

#### Análise Inicial

O desafio nos fornece inicialmente a seguinte imagem:

[![red-1.png](https://i.postimg.cc/8Pfc64dp/red-1.png)](https://postimg.cc/N5YQh1PS)

Só ela e o que está escrito no enunciado não nos diz nada, então recorreremos às dicas. A primeira das dicas (e a mais útil) diz o seguinte:

>*"The picture seems pure, but is it though?"*
>*(A imagem parece pura, mas será mesmo?)*

#### Solução

Como sabemos o tipo do desafio e temos uma imagem, usaremos uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) e o [zsteg](https://ibsec.com.br/10-ferramentas-stegano-uteis-para-ctf) para que obtenhamos alguma informação que possa estar presente no [png](https://graficaboavista.com.br/o-que-e-png/?srsltid=AfmBOorRYfBsUFNwd4R4TawShJdnOx5xadMazQHKg3bdE9JIyVkCcfv1). Para que analisemos a imagem basta usar o seguinte comando no terminal:

```bash
$ zsteg red.png
```

[![Screenshot-2025-09-09-00-57-10.png](https://i.postimg.cc/yxpKdDYp/Screenshot-2025-09-09-00-57-10.png)](https://postimg.cc/RJtypVtw)

Como resultado, obtemos a seguinte string: `cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==`. Pelo "==" presente algumas vezes e pelo seu alfabeto, podemos perceber que a string está codificada em [Base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64). Usaremos o site [CyberChef](https://gchq.github.io/CyberChef) para que possamos decodificá-la.

[![imagem-2025-09-09-020637094.png](https://i.postimg.cc/yYS6dTcF/imagem-2025-09-09-020637094.png)](https://postimg.cc/BX4f7Hh6)

#### Conclusão

Flag:
>`picoCTF{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}`

Este desafio nos introduz a exploração de informações ocultas em imagens, que é algo completamente novo. Ele também reforça a identificação de padrões de codificação, o que pode ser massante mas é de extrema importância para o aprendizado.