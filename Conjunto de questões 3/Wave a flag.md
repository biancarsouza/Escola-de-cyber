# Wave a flag (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about General Skills

## Desafio: Wave a flag (habilidades gerais)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a manipulação de arquivos.

- [Página do desafio](https://play.picoctf.org/practice/challenge/170)

A questão consiste em explorar e manipular um arquivo.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Can you invoke help flags for a tool or binary? This program has extraordinarily helpful information..."*
>*É possível invocar sinalizadores de ajuda para uma ferramenta ou binário? Este programa possui informações extraordinariamente úteis...*

Ao clicarmos em "this program" realizamos o download do arquivo onde acharemos a flag. Também é possível ver uma dica muito útil:

>*"Run this program by entering the following in the Terminal prompt: $ ./warm, but you'll first have to make it executable with $ chmod +x warm"*
>*Execute este programa digitando o seguinte no prompt do Terminal: $ ./warm, mas primeiro você terá que torná-lo executável com $ chmod +x warm*

Vamos baixar o arquivo e executá-lo como foi orientado.

#### Solução

Usaremos uma [máquina virtual](https://www.oracle.com/br/cloud/compute/virtual-machines/what-is-virtual-machine) com o [Kali](https://www-kali-org.translate.goog/docs/introduction/what-is-kali-linux/?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc) para a execução dos comandos que nos foram passados como dicas. Primeiramente abriremos no terminal o diretório onde se encontra o programa, e logo após o comando:

```bash
chmod +x warm
```

Depois digitaremos executaremos o próximo comando para execução do arquivo:

```bash
./warm
```

[![Screenshot-2025-10-15-13-01-04.png](https://i.postimg.cc/LXBsdGH3/Screenshot-2025-10-15-13-01-04.png)](https://postimg.cc/Fdzv3WkY)

Vamos seguir o que a mensagem de retorno nos disse e executar o seguinte comando:

```bash
./warm -h
```

[![Screenshot-2025-10-15-13-03-33.png](https://i.postimg.cc/vTgSxw4y/Screenshot-2025-10-15-13-03-33.png)](https://postimg.cc/wRzknP54)

#### Conclusão

Flag:
>`picoCTF{b1scu1ts_4nd_gr4vy_616f7182}`

Este desafio nos introduz a diferente comandos e arquivos, importantes para a criação de uma base sólida de conhecimento.