# Super SSH (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Super SSH (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a [prompt de comando](https://canaltech.com.br/utilitarios/o-que-e-um-prompt-de-comando) e [SSH](https://www.cloudflare.com/pt-br/learning/access-management/what-is-ssh). Seu objetivo é familiarizar o estudante com a execução de comandos e com o protocolo SSH.

- [Página do desafio](https://play.picoctf.org/practice/challenge/147)

A questão consiste em achar uma flag por meio de comandos SSH no terminal.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Using a Secure Shell (SSH) is going to be pretty important."*
>*(Usar um Secure Shell (SSH) será muito importante.)*

No desafio também é falado que assim que apertarmos um botão escrito "Launch Instance" ele nos dará mais informações. Após apertá-lo, o enunciado forneceu um passo a passo do que fazer:

>*"Can you ssh as ctf-player to titan.picoctf.net at port 62781 to get the flag? You'll also need the password 6abf4a82. If asked, accept the fingerprint with yes."*
>*(Você pode usar o comando ctf-player para acessar titan.picoctf.net via SSH na porta 62781 para obter a flag? Você também precisará da senha 6abf4a82. Se solicitado, aceite a impressão digital com "yes".)*

#### Solução

Vamos usar então uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para que usar o SSH. O primeiro passo será conectarmo-nos à porta com os dados especificados. Como avisado da possibilidade no enunciado, devemos aceitar a impressão digital com "yes" caso seja solicitado e devemos lembrar de que as senhas ficam ocultas quando digitadas no shell.

[![Screenshot-2025-09-10-15-54-31.png](https://i.postimg.cc/85z9JS6V/Screenshot-2025-09-10-15-54-31.png)](https://postimg.cc/Z9XV2XHf)

#### Conclusão

Flag:
>`picoCTF{s3cur3_c0nn3ct10n_65a7a106}`

Este desafio nos introduz ao uso do SSH para acesso remoto a servidores, recurso essencial nas áreas de segurança da informação e administração de sistemas. Ele reforça a importância de compreender conexões seguras e autenticações.