# Cookie Monster Secret Recipe (picoCTF)
###### Solved by @biancarsouza

> This is a CTF about Web Exploitation

## Desafio: Cookie Monster Secret Recipe (exploração web)
#### Introdução

Este é um desafio de nível fácil disponibilizado na plataforma [picoCTF](https://picoctf.org), relacionado a segurança web (mais especificamente o uso de [cookies](https://www.kaspersky.com.br/resource-center/definitions/cookies). Seu objetivo é familiarizar o estudante com a inspeção e análise de informações armazenadas pelo navegador além técnicas básicas de decodificação de dados.

- [Página do desafio](https://play.picoctf.org/practice/challenge/469)

A questão consiste em achar uma [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) ao inspecionar uma página e decodificá-la.

#### Análise Inicial

O enunciado do desafio apresenta inicialmente a frase:

> *"Cookie Monster has hidden his top-secret cookie recipe somewhere on his website."*  
> *(O Monstro de Biscoito escondeu sua receita secreta de biscoitos em algum lugar do seu site.)*

Também é possível ver três dicas:

>*"Sometimes, the most important information is hidden in plain sight. Have you checked all parts of the webpage?"*
>*(Às vezes, as informações mais importantes estão escondidas à vista de todos. Você verificou todas as partes da página?)*

>*"Cookies aren't just for eating - they're also used in web technologies!"*
>*(Os cookies não servem apenas para comer: eles também são usados em tecnologias da web!)*

>*"Web browsers often have tools that can help you inspect various aspects of a webpage, including things you can't see directly."*
>*(Os navegadores da Web geralmente têm ferramentas que podem ajudar você a inspecionar vários aspectos de uma página da Web, incluindo coisas que você não pode ver diretamente.)*

O conjunto formado pelo enunciado e pelas dicas dadas nos leva a pensar que iremos achar algo ao inspecionar uma página web, mais especificamente os cookies da página.

#### Solução

Ao abrirmos o desafio nós vemos um botão escrito "Launch Instance", que ao apertarmos fornece o link da página que inspecionaremos.

- [Link da página](http://verbal-sleep.picoctf.net:58597)

[![imagem-2025-09-08-170148013.png](https://i.postimg.cc/527KzwMC/imagem-2025-09-08-170148013.png)](https://postimg.cc/HrMtD8nY)

Primeiro foi feita uma tentativa de logar no site usando a palavra "test" tanto como *username* quanto *password*, o que nos redireciona para a seguinte página:

[![imagem-2025-09-08-170447263.png](https://i.postimg.cc/vTCHD1ZF/imagem-2025-09-08-170447263.png)](https://postimg.cc/1VcZj3FJ)

Ou seja, apesar do sistema de login presente na página, apenas precisamos inspecionar seus cookies. Ao fazermos isto, dentro de seus cookies achamos apenas uma coisa armazena, que ao abrirmos nos fornece a seguinte string: *cGljb0NURntjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzX0M0MzBBRTIwfQ%3D%3D*.

[![imagem-2025-09-08-234736327.png](https://i.postimg.cc/0jCtW9xx/imagem-2025-09-08-234736327.png)](https://postimg.cc/N257Lq5P)

Para prosseguir, primeiro analisaremos a string: ela termina com "%3D%3D", que é uma sintaxe típica de [URL encoding](https://driftweb.com.br/glossario/o-que-e-url-encoding-entenda-sua-importancia). Para decriptografar usaremos o [CyberChef](https://gchq.github.io/CyberChef).

[![imagem-2025-09-08-235423929.png](https://i.postimg.cc/bNy8zJZx/imagem-2025-09-08-235423929.png)](https://postimg.cc/rzP7jqCs)

O resultado dela é a string *cGljb0NURntjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzX0M0MzBBRTIwfQ==*, que ainda não é a nossa flag. Dessa vez percebemos que ela termina com "==", comum em [Base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64), sem contar que todos os caracteres presentes nela estão dentro do alfabeto utilizado pela Base 64. Usando novamente o CyberChef, vamos decriptografar novamente.

[![imagem-2025-09-08-235821260.png](https://i.postimg.cc/VLqRFfgV/imagem-2025-09-08-235821260.png)](https://postimg.cc/YhSYrwJ6)

#### Conclusão

Flag:
>`picoCTF{c00k1e_m0nster_l0ves_c00kies_C430AE20}`

Este desafio foi nos mostra que informações importantes podem estar armazenadas em locais de simples acesso, como nos cookies do navegador, e que, além de técnicas avançadas, é importante inspecionar o básico e aplicar decodificações comuns, como URL encoding e Base64. Ele é um bom introdutório para desafios de maior complexidade.