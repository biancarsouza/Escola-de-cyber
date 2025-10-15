# Insp3ct0r (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Web Exploitation

## Desafio: Insp3ct0r (exploração web)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a inspeção de páginas web.

- [Página do desafio](https://play.picoctf.org/practice/challenge/18)

A questão consiste em procurar a flag nos arquivos de uma página web.

#### Análise Inicial

O desafio começa com a seguinte frase:

>*"Kishor Balan tipped us off that the following code may need inspection: [https://jupiter.challenges.picoctf.org/problem/9670/](https://jupiter.challenges.picoctf.org/problem/9670/)"*
>*Kishor Balan nos avisou que o seguinte código pode precisar de inspeção: [https://jupiter.challenges.picoctf.org/problem/9670/](https://jupiter.challenges.picoctf.org/problem/9670/)*

Vamos [inspecionar](https://www.dreamhost.com/blog/pt/como-inspecionar-um-site) a página a qual fomos redirecionados.

#### Solução

Ao abrirmos o link nos deparamos com uma página simples:

[![imagem-2025-10-14-200538479.png](https://i.postimg.cc/d14vsWjk/imagem-2025-10-14-200538479.png)](https://postimg.cc/XGGtxkh4)

Assim que inspecionamos a página nós podemos ver o arquivo [HTML](https://developer.mozilla.org/pt-BR/docs/Web/HTML) que a forma:

[![imagem-2025-09-19-144242096.png](https://i.postimg.cc/FRYrvtDG/imagem-2025-09-19-144242096.png)](https://postimg.cc/N9wq8nhr)

Bem no final dela podemos ver a primeira parte da flag do desafio em um comentário. Depois vamos para *sources*: em *page*, veremos seu arquivo [CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS) ao entrarmos em Top - jupiter.challenges.picoctf.org - problem/9670.

[![imagem-2025-09-19-144824614.png](https://i.postimg.cc/3x0FkWWH/imagem-2025-09-19-144824614.png)](https://postimg.cc/YvkWVr1X)

Neste arquivo acharemos a segunda parte da flag, também no final dele e em forma de comentário. Ainda no mesmo lugar que acessamos seu CSS, acharemos o seu arquivo [JS](https://developer.mozilla.org/pt-BR/docs/Learn_web_development/Core/Scripting/What_is_JavaScript).

[![imagem-2025-09-19-144716554.png](https://i.postimg.cc/90GjXcTP/imagem-2025-09-19-144716554.png)](https://postimg.cc/q6MFjV1g)

Neste arquivo acharemos a terceira e última parte da flag, também no final dele e em forma de comentário.

#### Conclusão

Flag:
>`picoCTF{tru3_d3t3ct1ve_0r_ju5t_lucky?2e7b23e3}`

Este desafio nos familiariza com a exploração de arquivos que compõem uma página web, dado que temos que ir de um em um procurando cada parte da flag.