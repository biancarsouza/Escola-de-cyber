# where are the robots (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Web Exploitation

## Desafio: where are the robots (exploração web)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a exploração de páginas web.

- [Página do desafio](https://play.picoctf.org/practice/challenge/4)

A questão consiste em procurar a flag nos arquivos de uma página web.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Can you find the robots?"*
>*Você consegue encontrar os robôs?*

E nos fornece o [link](https://jupiter.challenges.picoctf.org/problem/36474) da página que exploraremos.

#### Solução

O primeiro instinto nosso pode ser [inspecionar](https://www.dreamhost.com/blog/pt/como-inspecionar-um-site) o site, que assim que fazemos vemos um texto no formato padrão da flag no campo de "filtro". Ao submetermos tal texto como flag, o picoCTF nos informa que ela está incorreta.

[![imagem-2025-10-15-142659494.png](https://i.postimg.cc/1tGwXWKL/imagem-2025-10-15-142659494.png)](https://postimg.cc/njLCwGgk)

Pesquisando sobre a relação do termo "robots" (que o enunciado frisa muito) e páginas webs podemos achar a seguinte frase no [site do Google](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=pt-br): "usado principalmente para gerenciar o tráfego do rastreador no seu site e, em alguns casos, para manter um arquivo fora do Google". Para acessar esse arquivo basta adicionar um "/robots.txt" no final do link utilizado.

[![imagem-2025-10-15-143220216.png](https://i.postimg.cc/rFkc5fNN/imagem-2025-10-15-143220216.png)](https://postimg.cc/232PDFJ1)

Interpretando esse arquivo, percebemos que ele desabilitou um arquivo acessado pela rota "/477ce.html". Vamos agora acessar a página especificando essa rota.

[![imagem-2025-10-15-143449980.png](https://i.postimg.cc/fbZ0F7ZN/imagem-2025-10-15-143449980.png)](https://postimg.cc/3kSR0vdS)

#### Conclusão

Flag:
>`picoCTF{ca1cu1at1ng_Mach1n3s_477ce}`

Este desafio nos aprofunda um pouco mais na exploração web, mostrando que nem tudo é uma simples inspeção. Precisamos saber como funciona a estrutura básica de uma página e como utilizar isso ao nosso favor.