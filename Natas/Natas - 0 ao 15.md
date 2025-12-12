# Natas (OverTheWire)
###### Solved by @biancarsouza

> This is a CTF about Web Exploitation

## Desafio: Natas - nível 0 ao 15 (exploração web)

Página do desafio: https://overthewire.org/wargames/natas.

> O Natas consiste em um desafio dividido em 33 níveis onde, por meio de exploração web, devemos achar a senha de cada nível para passarmos de um para o outro, sendo que o login sempre será "natas" + o número do desafio.

---

### Natas 0

Nós acharemos a senha para o [nível 1](http://natas1.natas.labs.overthewire.org) dentro do [nível 0](http://natas0.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 0 com as credenciais que a plataforma nos forneceu.

🔑 **Usuário 0:** `natas0`  
🧩 **Senha 0:** `natas0`

[![imagem-2025-11-05-220715470.png](https://i.postimg.cc/8CGR7Wpf/imagem-2025-11-05-220715470.png)](https://postimg.cc/pm0h7mnP)

Para acharmos a senha do nível 1, basta [inspecionarmos a página](https://kinsta.com/pt/blog/ferramenta-inspecionar) (podemos clicar com o botão direito na página e depois em "inspecionar elemento" ou usar o atalho CTRL + I). A senha está escondida em um comentário no seu [HTML](https://developer.mozilla.org/pt-BR/docs/Web/HTML).

💡 **Senha encontrada:** `0nzCigAq7t2iALyvU9xcHlYN4MlkIwlq`

[![imagem-2025-11-05-221305956.png](https://i.postimg.cc/PqF127b1/imagem-2025-11-05-221305956.png)](https://postimg.cc/kVKV5fp5)

---

### Natas 1

Agora nós acharemos a senha para o [nível 2](http://natas2.natas.labs.overthewire.org) dentro do [nível 1](http://natas1.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 1 com as seguintes credenciais:

🔑 **Usuário 1:** `natas1`  
🧩 **Senha 1:** `0nzCigAq7t2iALyvU9xcHlYN4MlkIwlq`

[![imagem-2025-11-05-222603396.png](https://i.postimg.cc/KvypPKvd/imagem-2025-11-05-222603396.png)](https://postimg.cc/XXQg3Y58)

Para acharmos a senha do nível 2, basta inspecionarmos a página novamente, mas dessa vez tem um pequeno detalhe: nós não conseguimos clicar com o botão direito na página.

[![imagem-2025-11-05-222909829.png](https://i.postimg.cc/nzGjNwB9/imagem-2025-11-05-222909829.png)](https://postimg.cc/wy3jm2W9)

A única forma de inspecionar a página é usando o atalho CTRL + I. A senha está escondida em um comentário no seu HTML tal como no nível 0.

💡 **Senha encontrada:** `TguMNxKo1DSa1tujBLuZJnDUlCcUAPlI`

[![imagem-2025-11-05-223506001.png](https://i.postimg.cc/B6jZBYNb/imagem-2025-11-05-223506001.png)](https://postimg.cc/vgddQvJw)

---

### Natas 2

Agora nós acharemos a senha para o [nível 3](http://natas3.natas.labs.overthewire.org) dentro do [nível 2](http://natas2.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 2 com as seguintes credenciais:

🔑 **Usuário 2:** `natas2`  
🧩 **Senha 2:** `TguMNxKo1DSa1tujBLuZJnDUlCcUAPlI`

[![imagem-2025-11-05-223951714.png](https://i.postimg.cc/pVQ41Q7t/imagem-2025-11-05-223951714.png)](https://postimg.cc/MXT9nBqs)

Se apenas olharmos a tela, nós confirmaremos o que ela mesma nos diz: que não tem nada na página. Mas, se inspecionarmos a página e dermos uma olhada em seu código, perceberemos a presença de uma [tag de imagem](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Reference/Elements/img) logo ao lado do texto que mostra um único [pixel](https://tecnoblog.net/responde/o-que-e-um-pixel) que está armazenado dentro de uma página "files".

[![imagem-2025-11-05-224723311.png](https://i.postimg.cc/jdFpzxm4/imagem-2025-11-05-224723311.png)](https://postimg.cc/tYFvbjXs)

Nós acessaremos essa pasta colocando um "/files" ao final do link da página.

[![imagem-2025-11-05-224845964.png](https://i.postimg.cc/9FZkqdd8/imagem-2025-11-05-224845964.png)](https://postimg.cc/ZCYHGyDp)

Podemos notar a presença de um [arquivo de texto](https://www.adobe.com/br/acrobat/resources/document-files/text-files/txt.html) "users.txt". Ao entrarmos nele, acharemos as credenciais para o nível 3.

💡 **Senha encontrada:** `3gqisGdR0pjm6tpkDKdIWO2hSvchLeYH`

[![imagem-2025-11-05-225553158.png](https://i.postimg.cc/3rSL4LDh/imagem-2025-11-05-225553158.png)](https://postimg.cc/0rSGh0fX)

---

### Natas 3

Agora nós acharemos a senha para o [nível 4](http://natas4.natas.labs.overthewire.org) dentro do [nível 3](http://natas3.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 3 com as seguintes credenciais:

🔑 **Usuário 3:** `natas3`  
🧩 **Senha 3:** `3gqisGdR0pjm6tpkDKdIWO2hSvchLeYH`

[![imagem-2025-11-06-155208312.png](https://i.postimg.cc/GhXF6pzq/imagem-2025-11-06-155208312.png)](https://postimg.cc/GHsTydWy)

Como a página não tem nenhum elemento além do texto que diz que não tem nada nela, vamos inspecioná-la. Ao fazermos isto, achamos um comentário no meio de seu HTML que diz que não terá mais nenhum vazamento de informações, que dessa vez nem mesmo o Google achará.

[![imagem-2025-11-06-155811153.png](https://i.postimg.cc/sDzzbj15/imagem-2025-11-06-155811153.png)](https://postimg.cc/Z0wXdh8q)

Para mantermos um arquivo fora do Google, utilizamos o [robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=pt-br). Para acessá-lo, vamos adicionar um "/robots.txt" no final do link da página.

[![imagem-2025-11-06-160326435.png](https://i.postimg.cc/bvp2Jc6n/imagem-2025-11-06-160326435.png)](https://postimg.cc/w14BfPYx)

Podemos ver que ele foi utilizado para desabilitar a pasta "s3cr3t". Vamos remover o "/robots.txt" do link e adicionar "/s3cr3t" no lugar.

[![imagem-2025-11-06-160519663.png](https://i.postimg.cc/fbzvJg5m/imagem-2025-11-06-160519663.png)](https://postimg.cc/PC7D7yg5)

Dentro dessa pasta nós temos um arquivo chamado "users.txt". No final do link, adicionaremos "/users.txt" sem remover o "/s3cr3t". Acharemos a senha para o próximo nível dentro dele.

💡 **Senha encontrada:** `QryZXc2e0zahULdHrtHxzyYkj59kUxLQ`

[![imagem-2025-11-06-160651049.png](https://i.postimg.cc/Dzp1mf8L/imagem-2025-11-06-160651049.png)](https://postimg.cc/FfcYB4bH)

---

### Natas 4

Agora nós acharemos a senha para o [nível 5](http://natas5.natas.labs.overthewire.org) dentro do [nível 4](http://natas4.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 4 com as seguintes credenciais:

🔑 **Usuário 4:** `natas4`  
🧩 **Senha 4:** `QryZXc2e0zahULdHrtHxzyYkj59kUxLQ`

[![imagem-2025-11-06-161839624.png](https://i.postimg.cc/Y0HNBnvd/imagem-2025-11-06-161839624.png)](https://postimg.cc/CBcnj4H8)

A página nos diz que nosso acesso foi desabilitado, que os usuários autorizados vêm do nível 5. Para podermos acessá-la completamente, usaremos uma ferramenta chamada [Burp Suite](https://blog.solyd.com.br/o-que-e-o-burp-suite) para que possamos alterar o [referer](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Reference/Headers/Referer) da [requisição HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Guides/Overview) de quando acessarmos o site. Assim que formos reconhecidos como usuário autorizado, no próprio Burp já aparecerá o HTML com a senha em um texto.

💡 **Senha encontrada:** `0n35PkggAPm2zbEpOU802c0x0Msn1ToK`

[![Screenshot-2025-11-06-14-39-15.png](https://i.postimg.cc/Y07pNgP4/Screenshot-2025-11-06-14-39-15.png)](https://postimg.cc/Kk9SxKxF)

---

### Natas 5

Agora nós acharemos a senha para o [nível 6](http://natas6.natas.labs.overthewire.org) dentro do [nível 5](http://natas5.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 5 com as seguintes credenciais:

🔑 **Usuário 5:** `natas5`  
🧩 **Senha 5:** `0n35PkggAPm2zbEpOU802c0x0Msn1ToK`

[![imagem-2025-11-06-164931210.png](https://i.postimg.cc/kXdc84gr/imagem-2025-11-06-164931210.png)](https://postimg.cc/Z0VpzJNj)

Nos é dito que não estamos realmente logados na página. Ao inspecioná-la, não achamos nada no seu HTML, então teremos que analisar seus outros arquivos para achar uma dica. Quando entramos nos seus [cookies](https://www.kaspersky.com.br/resource-center/definitions/cookies) vemos um chamado "loggedin" com valor "0"; vamos alterar esse valor para "1".

[![imagem-2025-11-06-165303455.png](https://i.postimg.cc/FzhYr2h9/imagem-2025-11-06-165303455.png)](https://postimg.cc/HcPY3vJK)

Assim que alteramos o seu valor e recarregamos a página ela já muda seu texto, agora nos dando a senha do próximo nível.

💡 **Senha encontrada:** `0RoJwHdSKWFTYR5WuiAewauSuNaBXned`

[![imagem-2025-11-06-165431247.png](https://i.postimg.cc/PfKxbVtC/imagem-2025-11-06-165431247.png)](https://postimg.cc/MXMqqDfw)

---

### Natas 6

Agora nós acharemos a senha para o [nível 7](http://natas7.natas.labs.overthewire.org) dentro do [nível 6](http://natas6.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 6 com as seguintes credenciais:

🔑 **Usuário 6:** `natas6`  
🧩 **Senha 6:** `0RoJwHdSKWFTYR5WuiAewauSuNaBXned`

[![imagem-2025-11-07-141407187.png](https://i.postimg.cc/LX9QZXyf/imagem-2025-11-07-141407187.png)](https://postimg.cc/sBL4kVCD)

Temos que achar o que devemos inserir na entrada para que o site nos retorne a senha. Vamos clicar no botão "view sourcecode" para achar algo no meio de seu código.

[![imagem-2025-11-07-141641629.png](https://i.postimg.cc/1RLTv94Z/imagem-2025-11-07-141641629.png)](https://postimg.cc/23726N4H)

Por meio dele, é possível ver que existe uma pasta chamada "includes" e um arquivo chamado "secret.inc". Vamos acessar este arquivo apagando o "/index-source.html" no final do link da página e adicionando "/includes/secret.inc" no seu lugar.

[![imagem-2025-11-07-142017057.png](https://i.postimg.cc/RFwf9Q1P/imagem-2025-11-07-142017057.png)](https://postimg.cc/zbX3FhcW)

Achamos o secret que deve ser inserido na entrada da página inicial: `FOEIUWGHFEEUHOFUOIU`. Vamos voltar para a página inicial. Assim que escrevermos o secret na entrada e clicarmos em "enviar", o texto atualizará e nos retornará a senha para o próximo nível.

💡 **Senha encontrada:** `bmg8SvU1LizuWjx3y7xkNERkHxGre0GS`

[![imagem-2025-11-07-142507529.png](https://i.postimg.cc/Bv4fMJYb/imagem-2025-11-07-142507529.png)](https://postimg.cc/68jPQxNx)

---

### Natas 7

Agora nós acharemos a senha para o [nível 8](http://natas8.natas.labs.overthewire.org) dentro do [nível 7](http://natas7.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 7 com as seguintes credenciais:

🔑 **Usuário 7:** `natas7`  
🧩 **Senha 7:** `bmg8SvU1LizuWjx3y7xkNERkHxGre0GS`

[![imagem-2025-11-07-142906777.png](https://i.postimg.cc/XJyMvXXG/imagem-2025-11-07-142906777.png)](https://postimg.cc/2bm9ckQr)

Ao tentarmos entrar em qualquer uma das duas páginas nada acontece, então vamos inspecionar a inicial. Nas tags que nos levam aos links das outras página podemos ver que se segue a mesma estrutura de "/index.php?page=" + nome da página, além de que tem um comentário no código falando que a senha se encontra em "/etc/natas_webpass/natas8".

[![imagem-2025-11-07-145939936.png](https://i.postimg.cc/8zjm9Y5X/imagem-2025-11-07-145939936.png)](https://postimg.cc/ZWzNyV66)

Vamos adicionar um "/index.php?page=/etc/natas_webpass/natas8" no final do link para acessar o lugar onde está a senha.

💡 **Senha encontrada:** `xcoXLmzMkoIP9D7hlgPlh9XD7OgLAe5Q`

[![imagem-2025-11-07-150106484.png](https://i.postimg.cc/pXyjLFHW/imagem-2025-11-07-150106484.png)](https://postimg.cc/BX9bhtbk)

---

### Natas 8

Agora nós acharemos a senha para o [nível 9](http://natas9.natas.labs.overthewire.org) dentro do [nível 8](http://natas8.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 8 com as seguintes credenciais:

🔑 **Usuário 8:** `natas8`  
🧩 **Senha 8:** `xcoXLmzMkoIP9D7hlgPlh9XD7OgLAe5Q`

[![imagem-2025-11-11-160522661.png](https://i.postimg.cc/C1TdskCm/imagem-2025-11-11-160522661.png)](https://postimg.cc/qtwkkt53)

Quando entramos na página nós só vemos uma entrada e um botão chamado "view sourcecode". Vamos clicar neste botão para termos uma dica de qual o *secret* que usaremos para achar a flag.

[![imagem-2025-11-11-160905187.png](https://i.postimg.cc/jjQYBf06/imagem-2025-11-11-160905187.png)](https://postimg.cc/HJxNyVLj)

Com base na seguinte linha, sabemos que o *secret* foi codificado em [base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64), depois invertido e convertido para [hexadecimal](https://canaltech.com.br/produtos/o-que-e-sistema-hexadecimal).

``` PHP
return bin2hex(strrev(base64_encode($secret)));
```

Se analisarmos o resto do código, também veremos que, depois de codificar o *secret* temos a [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) `3d3d516343746d4d6d6c315669563362`. Vamos seguir esses 3 passos para acharmos o *secret*:

1. Utilizando o [CyberChef](https://gchq.github.io/CyberChef), decodificar a string de hexadecimal. Resultado: `==QcCtmMml1ViV3b`.
2. Escrever de trás para frente a string que achamos depois de decodificar. Resultado: `b3ViV1lmMmtCcQ==`.
3. Ainda utilizando o [CyberChef](https://gchq.github.io/CyberChef), decodificar a última string que achamos. Resultado: `oubWYf2kBq`.

Agora que achamos o *secret*,  vamos voltar para a página inicial e usá-lo para liberar a senha.

💡 **Senha encontrada:** `ZE1ck82lmdGIoErlhQgWND6j2Wzz6b6t`

[![imagem-2025-11-11-163810594.png](https://i.postimg.cc/BvVYtQ0d/imagem-2025-11-11-163810594.png)](https://postimg.cc/67CLmKT0)

---

### Natas 9

Agora nós acharemos a senha para o [nível 10](http://natas10.natas.labs.overthewire.org) dentro do [nível 9](http://natas9.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 9 com as seguintes credenciais:

🔑 **Usuário 9:** `natas9`  
🧩 **Senha 9:** `ZE1ck82lmdGIoErlhQgWND6j2Wzz6b6t`

[![imagem-2025-11-11-201421399.png](https://i.postimg.cc/905wtBn7/imagem-2025-11-11-201421399.png)](https://postimg.cc/ZBHqJ6Zb)

O sistema tem uma entrada de dados, susposta a ler palavras para realizar buscas, que recebe qualquer string e lê como um comando. Nós podemos usar essa falha para ler e acessar arquivos fora do diretório esperado; vulnerabilidade conhecida como [path traversal](https://portswigger.net/web-security/file-path-traversal). No começo e no final de cada comando precisamos utilizar ";". Vamos usar o seguinte comando para ver quais arquivos estão no diretório em que a página se encontra (mesmo os arquivos escondidos):

```bash
; ls -a;
```

[![imagem-2025-11-18-161812085.png](https://i.postimg.cc/GhPKXB40/imagem-2025-11-18-161812085.png)](https://postimg.cc/svX5XgPK)

Não temos nenhum arquivo que possa nos ajudar. Vamos tentar usar o comando *cd* seguido de *../* algumas vezes para chegarmos a raiz do diretório e, novamente, *ls -a* para checarmos quais arquivos estão na sua raiz.

```bash
; cd ../../../../ ; ls -a;
```

[![imagem-2025-11-18-162715408.png](https://i.postimg.cc/brnh7x7f/imagem-2025-11-18-162715408.png)](https://postimg.cc/Fkh8cLFT)

O diretório "etc" é usado para armazenar arquivos de configuração do Linux. Vamos entrar nele e ver o que temos dentro.

```bash
; cd ../../../../etc/ ; ls -a;
```

[![imagem-2025-11-18-164307376.png](https://i.postimg.cc/T3FZ6LcG/imagem-2025-11-18-164307376.png)](https://postimg.cc/87dydC3n)

Lendo os nomes das pastas dentro de *etc* podemos notar a existência de uma chamada "natas_webpass". Vamos entrar nela.

```bash
; cd ../../../../etc/natas_webpass/ ; ls -a;
```

[![imagem-2025-11-18-164403840.png](https://i.postimg.cc/4NF067qf/imagem-2025-11-18-164403840.png)](https://postimg.cc/HVX3HxTR)

Como nós queremos a senha do Natas 10 nós iremos utilizar o *[cat](https://www.hostinger.com/br/tutoriais/comando-cat-linux)* para ler o arquivo em questão:

```bash
; cat ../../../../etc/natas_webpass/natas10;
```

💡 **Senha encontrada:** `t7I5VHvpa14sJTUGV0cbEsbYfFP2dmOu`

[![imagem-2025-11-18-165221147.png](https://i.postimg.cc/SQL2YcX7/imagem-2025-11-18-165221147.png)](https://postimg.cc/Wt3bQFwh)

---

### Natas 10

Agora nós acharemos a senha para o [nível 11](http://natas11.natas.labs.overthewire.org) dentro do [nível 10](http://natas10.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 10 com as seguintes credenciais:

🔑 **Usuário 10:** `natas10`  
🧩 **Senha 10:** `t7I5VHvpa14sJTUGV0cbEsbYfFP2dmOu`

[![imagem-2025-11-19-154502808.png](https://i.postimg.cc/5yMN52HH/imagem-2025-11-19-154502808.png)](https://postimg.cc/G8qCdrxr)

Esse desafio é parecido com o último, mas ele nos diz que a entrada filtra certos caracteres. Vamos clicar em "view sourcecode" para vermos quais caracteres são bloqueados.

[![imagem-2025-11-19-154655252.png](https://i.postimg.cc/FzFwXM8p/imagem-2025-11-19-154655252.png)](https://postimg.cc/FdqTjB9k)

Não conseguiremos usar os comandos como antes, vamos ter que driblar o filtro. Como podemos ver, o comando enviado pelo usuário é inserido diretamente no [grep](https://www.hostinger.com/br/tutoriais/comando-grep-linux). O filtro não bloqueia espaços, então é possível adicionar um segundo parâmetro que o grep interpreta como um arquivo adicional. Vamos incluir o caminho do arquivo que contém a senha, assim o grep vai ler como parte da busca. Como a senha possui letras que combinam com o padrão fornecido, o grep imprime o conteúdo desse arquivo; revelando a senha.

```bash
a /etc/natas_webpass/natas11
```

💡 **Senha encontrada:** `UJdqkK1pTu6VLt9UHWAgRZz6sVUZ3lEk`

[![imagem-2025-11-19-160222306.png](https://i.postimg.cc/qRpC0wwk/imagem-2025-11-19-160222306.png)](https://postimg.cc/t1mgNh8f)

---

### Natas 11

Agora nós acharemos a senha para o [nível 12](http://natas12.natas.labs.overthewire.org) dentro do [nível 11](http://natas11.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 11 com as seguintes credenciais:

🔑 **Usuário 11:** `natas11`  
🧩 **Senha 11:** `UJdqkK1pTu6VLt9UHWAgRZz6sVUZ3lEk`

[![imagem-2025-11-19-162845225.png](https://i.postimg.cc/NMHYJ9ZH/imagem-2025-11-19-162845225.png)](https://postimg.cc/2brP36kk)

Sua página inicial já nos dá a dica que conseguiremos achar a senha utilizando os [cookies](https://www.kaspersky.com.br/resource-center/definitions/cookies) e [encriptação XOR](https://www.101computing.net/xor-encryption-algorithm). Vamos analisar seu *sourcecode*.

[![imagem-2025-11-19-163240175.png](https://i.postimg.cc/x1JsbvmC/imagem-2025-11-19-163240175.png)](https://postimg.cc/fVs7G0Bn)

Vamos dar uma olhada também em seus cookies para vermos se tem algum dado pertinente.

[![imagem-2025-11-28-144412583.png](https://i.postimg.cc/W1xhtQsz/imagem-2025-11-28-144412583.png)](https://postimg.cc/XrcVz1G6)

Vamos pegar o valor do cookie data.

`HmYkBwozJw4WNyAAFyB1VUcqOE1JZjUIBis7ABdmbU1GIjEJAyIxTRg=`

Nós decodificaremos essa [string](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/String) de [Base 64](https://developer.mozilla.org/pt-BR/docs/Glossary/Base64) e, logo em seguida, decriptografar o XOR. O XOR pede um texto para isso e, analisando o código, chegamos a conclusão de que essa nossa "chave" será `{"showpassword":"no","bgcolor":"#ffffff"}`.

**Resultado:** `eDWoeDWoeDWoeDWoeDWoeDWoeDWoeDWoeDWoeDWoe`

Para conseguirmos acesso a senha, vamos fazer o seguinte: encriptar com XOR o texto `{"showpassword":"yes","bgcolor":"#ffffff"}` utilizando como chave `eDWo` (texto que se repete no resultado) e logo em seguida para Base 64. Substituiremos o resultado no cookie.

**Resultado:** `HmYkBwozJw4WNyAAFyB1VUc9MhxHaHUNAic4Awo2dVVHZzEJAyIxCUc5`

💡 **Senha encontrada:** `yZdkjAYZRd3R7tq7T5kXMjMJlOIkzDeB`

[![imagem-2025-11-28-150529177.png](https://i.postimg.cc/W1KzHxKv/imagem-2025-11-28-150529177.png)](https://postimg.cc/4Y6XK2sL)

---

### Natas 12

Agora nós acharemos a senha para o [nível 13](http://natas13.natas.labs.overthewire.org) dentro do [nível 12](http://natas12.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 12 com as seguintes credenciais:

🔑 **Usuário 12:** `natas12`  
🧩 **Senha 12:** `yZdkjAYZRd3R7tq7T5kXMjMJlOIkzDeB`

[![imagem-2025-12-02-153222787.png](https://i.postimg.cc/nhn4fMs1/imagem-2025-12-02-153222787.png)](https://postimg.cc/gnBXvzHw)

A página desse desafio nos pede para subir um arquivo [JPEG](https://ticoopbrasil.coop.br/dicionario-ti/o-que-e-jpeg/). Vamos dar uma olhada no seu sourcecode.

[![imagem-2025-12-02-153446061.png](https://i.postimg.cc/tCBT7gSD/imagem-2025-12-02-153446061.png)](https://postimg.cc/ZCyZMJhy)

Ele recebe um arquivo via formulário, verifica se tem no máximo 1 KB, gera um nome aleatório único, salva o arquivo na pasta *upload* e exibe um link para ele.Vamos tentar subir um arquivo [PHP](https://www.hostinger.com/br/tutoriais/o-que-e-php-guia-basico).

[![imagem-2025-12-02-153933474.png](https://i.postimg.cc/90vLB217/imagem-2025-12-02-153933474.png)](https://postimg.cc/H890pfqY)

Ele converteu nosso arquivo PHP para [JPG](https://tecnoblog.net/responde/o-que-e-jpeg/). Observando o HTML da página inicial, podemos ver que ele já deixa pré setado que a entrada vai ter um nome aleatório com a extensão JPG.

```HTML
<input type="hidden" name="filename" value="kr5gp3m04j.jpg">
```

Vamos alterar esse JPG para HTML e tentar subir um arquivo.

[![imagem-2025-12-02-154739533.png](https://i.postimg.cc/7ZMybtYW/imagem-2025-12-02-154739533.png)](https://postimg.cc/756RWVz3)

[![imagem-2025-12-02-154822735.png](https://i.postimg.cc/T3G3kDyd/imagem-2025-12-02-154822735.png)](https://postimg.cc/567JyjqT)

Conseguimos subir um arquivo PHP sem alterar a extensão! Vamos agora escrever o seguinte comando no arquivo PHP que subiremos para obtermos a senha.

```PHP
<?php
passthru('cat /etc/natas_webpass/natas13');
?>
```

[![imagem-2025-12-02-155125270.png](https://i.postimg.cc/CxKWLhXG/imagem-2025-12-02-155125270.png)](https://postimg.cc/qz9m1Tkq)

Agora, clicando em "upload/oaohykkl27.php", nosso código será executado e nos retornará a senha.

💡 **Senha encontrada:** `trbs5pCjCrkuSknBBKHhaBxq6Wm1j3LC`

[![imagem-2025-12-02-155306805.png](https://i.postimg.cc/pr2sGktJ/imagem-2025-12-02-155306805.png)](https://postimg.cc/wyG53XM1)

---

### Natas 13

Agora nós acharemos a senha para o [nível 14](http://natas14.natas.labs.overthewire.org) dentro do [nível 13](http://natas13.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 13 com as seguintes credenciais:

🔑 **Usuário 13:** `natas13`  
🧩 **Senha 13:** `trbs5pCjCrkuSknBBKHhaBxq6Wm1j3LC`

[![imagem-2025-12-02-212351466.png](https://i.postimg.cc/g06zvN7J/imagem-2025-12-02-212351466.png)](https://postimg.cc/7Cwr4Mw8)

Esse nível é parecido com o anterior, exceto pela parte que o próprio código agora nos impede de subir arquivos que não sejam JPEG. Vamos tentar subir uma imagem.

[![imagem-2025-12-02-212913837.png](https://i.postimg.cc/Y0DZDw4D/imagem-2025-12-02-212913837.png)](https://postimg.cc/7J7KbdnS)

Nada acontece e quando tentamos abrir a imagem que subimos apenas a visualizamos. Utilizando o burpsuite, vamos tentar subir uma imagem. Pelo browser do burpsuite, tentaremos enviar uma imagem normalmente, porém antes de fazer seu upload vamos interceptar. Nessa hora, iremos alterar tudo que verifique se é imagem para permitir um PHP e, no final dela, iremos colocar o seguinte comando:

```PHP
<?php echo exec("cat /etc/natas_webpass/natas14"); ?>
```

Depois, cliclaremos em *forward*, o que fará o upload da imagem. Clicando no updload, poderemos ver a senha no final do arquivo.

💡 **Senha encontrada:** `z3UYcr4v4uBpeX8f7EZbMHlzK4UR2XtQ`

[![Screenshot-2025-12-02-20-20-25.png](https://i.postimg.cc/sXbm8DjK/Screenshot-2025-12-02-20-20-25.png)](https://postimg.cc/2bFnLYBB)

---

### Natas 14

Agora nós acharemos a senha para o [nível 15](http://natas15.natas.labs.overthewire.org) dentro do [nível 14](http://natas14.natas.labs.overthewire.org). Para isso, nós acessaremos a página do nível 14 com as seguintes credenciais:

🔑 **Usuário 14:** `natas14`  
🧩 **Senha 14:** `z3UYcr4v4uBpeX8f7EZbMHlzK4UR2XtQ`

[![imagem-2025-12-02-222310610.png](https://i.postimg.cc/28DFBtVc/imagem-2025-12-02-222310610.png)](https://postimg.cc/XXsyRQKd)

Nós até podemos resolver o problema usando o formulário da página, mas observando o sourcecode podemos notar um parâmetro de debug no GET. Vamos adicionar um `/index.php?username=&password=&debug` no final do URL.

[![imagem-2025-12-02-223735349.png](https://i.postimg.cc/G2Z0QCZR/imagem-2025-12-02-223735349.png)](https://postimg.cc/bDHFyKyV)

Pesquisando um pouco mais sobre PHP, o payload SQL Injection (OR "1"="1") faz a verificação de senha sempre retornar verdadeira, permitindo o login sem credenciais. Usamos username=test e password=test" OR "1"="1 porque o valor test serve apenas para completar a sintaxe da query. Com &debug, o nível mostra a query e o resultado retornado pelo banco, revelando a senha do próximo nível. Vamos colocar `/index.php?username=test&password=test"+OR+"1"="1&debug` no final do link.

💡 **Senha encontrada:** `SdqIqBsFcz3yotlNYErZSZwblkm0lrvx`

[![imagem-2025-12-02-224528277.png](https://i.postimg.cc/nzxBQjLB/imagem-2025-12-02-224528277.png)](https://postimg.cc/2qHVs5hS)

---

## Conclusão

Os níveis 0 ao 15 do Natas demonstram como vulnerabilidades web simples podem ser exploradas quando não há validação adequada, quando arquivos e diretórios são expostos ou quando mecanismos de segurança são implementados de forma incompleta. Ao longo dos desafios, foi possível aplicar conceitos fundamentais como inspeção de código-fonte, manipulação de cookies, exploração de path traversal, modificação de cabeçalhos HTTP, codificação/decodificação e interpretação de scripts. Cada Natas reforça a importância da leitura cuidadosa do código e da compreensão dos fluxos de aplicação, já que cada um deles mostra como pequenas falhas podem abrir portas para acessos indevidos — e, de quebra, nos ensina como compreender essas falhas é essencial para desenvolver aplicações mais seguras.
