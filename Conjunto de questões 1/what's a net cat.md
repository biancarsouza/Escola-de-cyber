# what's a net cat? (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: what's a net cat? (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a [prompt de comando](https://canaltech.com.br/utilitarios/o-que-e-um-prompt-de-comando) e [Netcat](https://www.devmedia.com.br/netcat-o-canivete-suico-tcp-ip-revista-infra-magazine-8/26299). Seu objetivo é familiarizar o estudante com o uso desta ferramenta.

- [Página do desafio](https://play.picoctf.org/practice/challenge/34)

A questão consiste em achar uma flag por meio de comandos no terminal utilizando o netcat.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Using netcat (nc) is going to be pretty important. Can you connect to jupiter.challenges.picoctf.org at port 64287 to get the flag?"*
>*(Usar netcat (nc) será muito importante. Você consegue se conectar a jupiter.challenges.picoctf.org na porta 64287 para obter a flag?)*

Vamos então seguir o que ele pede para que possamos achar a flag.

#### Solução

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para podermos utilizar o Netcat. Assim que conectarmo-nos à porta com os dados especificados já nos retornarão a flag.

[![KIV74Hb.md.png](https://iili.io/KIV74Hb.md.png)](https://freeimage.host/i/KIV74Hb)

#### Conclusão

Flag:
>`picoCTF{nEtCat_Mast3ry_284be8f7}`

Este desafio nos introduz ao uso do Netcat para estabelecer conexões diretas com servidores, reforçando a importância de compreender a comunicação em redes por meio de portas e endereços, fornecendo base para desafios mais complexos que virão.