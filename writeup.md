# Writeup - Cybersec 2025/02 - Web Watchers Pwn2Win 2020
Escolhemos esse desafio pois seu exploit principal utilizava ReDoS, um método de ataque mais incomum que os outros desafios.

## ReDoS
O exploit principal utilizado para resolver esse desafio é ReDos - Regular Expression Denial of Service. Nesse tipo de ataque, o atacante cria Denial of Service através de uma expressão regular (Regex) que demora tempo demais para ser processada. Um atacante pode fazer com que o serviço fique ocupado tentando processar a Regex enviada, abrindo brechas para outros ataques. Nesse caso, o outro ataque é XSS - Cross-site Scripting.

## Contexto do Desafio
    Welcome to Static Web Host! During all these years of static website development, Rebellious Fingers found out that the biggest hole in our security is the use of insecure third-party applications. To help our members mitigate this problem, and not be compromised by our enemies, we decided to implement a third-party app to help them identify which technologies their pages are running so they can check whether there is anything vulnerable before deployment.

    Our service is still in beta, so please report any problems you find so our developers can analyze them.

Importante notar que em sua forma original, os competidores não tinham acesso ao código completo do desafio, apenas os detalhes do arquivo 'weaponlyzer.php'.

Após rodar o docker compose, podemos acessar o site em http://localhost:31337/

Abrindo a página principal, vemos que há três opções de páginas web, com uma caixa editável no meio. Ao clicar no botão 'WEAPONLYZER', recebemos um erro afirmando que o arquivo não pode ser analizado, e pedindo para falar com o admin para analizar a página desejada. Essa página representa o serviço principal do desafio, o analizador de páginas descrito acima.

![alt text](image.png)

Importante notar que na versão original do desafio, o erro apenas ocorreria caso fosse utilizado um exploit. Atualmente ele sempre mostra o erro independente do payload pois a biblioteca NPM do wappalyzer utilizada não está mais disponível. Em teoria isso faz com que o desafio possa ser resolvido apenas com XSS, mas por questões educacionais, explicaremos o exploit completo.

A página Check é similar, retornando um erro para qualquer url oferecido.

![alt text](image-1.png)

Finalmente, temos a página Bug Report, que 'envia uma página ao admin'. Ao tentar enviar uma página, aparece um pop-up que diz 'Invalid Captcha' e nada acontece.

![alt text](image-2.png)

## Analizando o código
Como padrão de desafios web, podemos assumir que o 'admin' é um bot que automaticamente visita os links enviados. Porém, nesse caso temos um empecilho, que é o tal dito 'captcha inválido'.
Olhando para o código fornecido para weaponlyzer.php, podemos observar o que está causando o erro ao apertar em 'WEAPONLYZER' na página inicial.

```
elseif ($output == '') {
    return 'Couldn\'t analyze your file, please ask the admin to try weaponlyze in your page - URL: ' . substr(parse_url($targets[$i])["path"], 1);
}
```
output depende da seguinte chamada:
```
$output = shell_exec('timeout -k 3s 20s wappalyzer -w 8 ' . escapeshellarg(escapeshellcmd($targets[$i])));
```
É utilizado o 'wappalyzer', uma ferramenta que retorna a stack de tecnologias utilizadas em um site. No caso de timeout, esse comando retornará vazio, o que faz com que possamos descobrir o link interno da página submetida, e enviá-la para o admin para recuperar a flag. Esse será o primeiro caminho de ataque, utilizando ReDoS para quebrar o funcionamento da biblioteca wappalyzer.

A versão do wappalyzer utilizada depende de expressões regulares para reconhecer cada tecnologia utilizada. Essas expressões são armazenadas no arquivo apps.json. É possível explorar esse arquivo aqui: https://app.unpkg.com/wappalyzer@5.5.3/files/apps.json

Utilizando o apps.json como inspiração, podemos achar uma Regex que leva a um loop infinito ou muito longo. O parser do wappalyzer, ao atingir essa expressão, irá demorar muito para analizá-la e exceder o timeout de 20 segundos. Esse será nosso primeiro exploit, o ReDoS.

A Regex escolhida foi:
```
/^(?:https?:)?\/\/(?:[^\/]+\.)*cdnjs\.cloudflare\.com\/ajax\/libs\/video\.js\/([\d\.]+)\/\;version:\1/
```
![alt text](image-3.png)
Essa Regex serve para detectar o uso da biblioteca VideoJS. No ciclo de análise, há um loop duplo `(?:[^\/]+\.)*`. Essa parte da Regex é propensa a Catastrophic Backtracking (https://www.regular-expressions.info/catastrophic.html): ele tenta reconhecer o máximo de subdomínios possíveis, e com uma sequencia longa de '.', a Regex Engine tenta repetidamente separar a string em subdomínios, gerando uma árvore de análise imensamente complexa, nesse caso levando a um timeout.
Utilizando essa Regex como base, construímos o primeiro payload:
``` 
<script
src="https://.....................................adnjs.cloudflare.com/ajax/libs/video.js/12312/">
</script>
```
Submetendo esse payload ao WEAPONLYZE, conseguimos o link interno: `pages/b699e61f9d5ce40a7caa8d7b3e66be98979a5b9f838073a833739c8b3f54d726/485029b1d2ac-home.html`


