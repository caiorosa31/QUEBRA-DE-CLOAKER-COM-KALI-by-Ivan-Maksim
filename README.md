VAMOS  COMEÇAR DO PRINCÍPIO, O NECESSÁRIO PARA QUEBRAR QUALQUER CLOACKER

1º UMA MÁQUINA VIRTUAL PARA INSTALAR O S.O (KALI)

<a href="https://www.virtualbox.org/">ENTRE NESSE LINK AQUI </a>

<img width="1902" height="890" alt="Captura de tela 2025-09-03 135618" src="https://github.com/user-attachments/assets/1a876660-c37f-4296-8580-e64392b481d6" />

DENTRO DO SITE DO VB CLIQUE ALI NO BOTÃO, ACREDITO QUE NÃO PRECISO ESPECIFICAR QUAL NÉ?

SELECIONE ALI COM BASE NO S.O QUE ESTÁ UTILIZANDO E FAÇA O DOWNLOAD, APÓS ISSO FAÇA A INSTALAÇÃO!

CONTINUANDO... ⬇️

FEZ O DOWNLOAD E INSTALOU TUDO CERTINHO? VAMOS PARA O SEGUNDO PASSO

2º INSTALANDO O KALI LINUX

AQUI PODE SER ATÉ SUA MÃE, DESDE QUE SEJA UMA DISTRO DO LINUX TÁ TUDO CERTO

<a href="https://www.kali.org/" >DOWNLOAD DO KALI </a>

<img width="1785" height="820" alt="Captura de tela 2025-09-03 135833" src="https://github.com/user-attachments/assets/cd2ae3f2-2b7d-4f55-9428-500426782f23" />

NA PÁGINA DO KALI CLIQUE EM "DOWNLOAD"

<img width="1241" height="586" alt="Captura de tela 2025-09-03 135857" src="https://github.com/user-attachments/assets/bc657031-d0ec-4e85-b2f1-a1791811c832" />

OPÇÃO DE "VIRTUAL MACHINES", SE QUISER USAR COMO PRINCIPAL FIQUE A VONTADE - A MÁQUINA É SUA

<img width="1763" height="486" alt="Captura de tela 2025-09-03 135922" src="https://github.com/user-attachments/assets/ac688ddf-caa0-4619-91af-9eec1f534909" />

SELECIONE A ARQUITETURA DA MÁQUINA E FAÇA O DOWNLOAD DO S.O PARA "VIRTUAL BOX"

WIN + R NO SEU TECLADO

<img width="443" height="264" alt="Captura de tela 2025-09-03 140030" src="https://github.com/user-attachments/assets/9ea70596-3f46-4ba4-a9ad-f9e3a0e06f53" />

DIGITE "cmd"

DENTRO DO PROMPT DE COMANDO, DOS OU QUALQUER NOME QUE TU DEU (LÁ ELE), DIGITE O SEGUINTE COMANDO]

```
wmic os get osarchitecture
```
<img width="122" height="33" alt="Captura de tela 2025-09-03 140150" src="https://github.com/user-attachments/assets/defffd32-6fc4-4d22-b970-ee5617b1f1b1" />

A SAÍDA SERÁ A ARQUITETURA DE HARDWARE (PROCESSADOR) DA SUA MÁQUINA

COM ESSA INFORMAÇÃO, CONTINUE A INSTALAÇÃO DO KALI NA SUA VB

NÃO VOU EXTENDER MAIS ESSE ASSUNTO PARA NÃO PERDERMOS O FOCO,

NÃO SABE, PESQUISE ATÉ APRENDER!

------ DENTRO DO KALI LINUX ------

<img width="998" height="473" alt="Captura de tela 2025-09-03 140220" src="https://github.com/user-attachments/assets/368f4334-1c15-4fff-8e9b-29270e2a3fa5" />

DENTRO DO KALI LINUX (BASTANTE ATENÇÃO AGORA) VOCÊ VAI INSTALAR O GO

ABRA SEU TERMINAL (CTRL + ALT + T)

ISSO MESMO A LINGUAGEM "GOLANG", E PARA ISSO VOCÊ VAI DIGITAR NO TERMINAL

```
sudo apt install -y golang
```

APÓS ISSO VERIFIQUE SE OCORREU TUDO CERTO, AINDA NO TERMINAL

```
go version
```

<img width="270" height="53" alt="Captura de tela 2025-09-03 140339" src="https://github.com/user-attachments/assets/e4932510-3486-4c35-a062-2ce1b542c4fb" />

RANQUILO ATÉ AQUI? BELEZA ENTÃO!

AGORA NÓS VAMOS PRECISAR DE UMA "wordlist" PARA UTILIZAR A FERRAMENTA!

🙋 O QUE SÃO WORDLISTS?

🕵️ RESUMIDAMENTE, WORDLISTS SÃO COLEÇÕES DE PALAVRAS USADAS PARA DIFERENTES PROPÓSITOS, COMO ANÁLISES LINGUÍSTICAS, PROCESSAMENTO DE LINGUAGEM NATURAL E SEGURANÇA DA INFORMAÇÃO. EM CONTEXTOS LINGUÍSTICOS E DE PROGRAMAÇÃO, ELAS PODEM SERVIR COMO DICIONÁRIOS PARA CORRETORES ORTOGRÁFICOS, ANÁLISES DE TEXTO E APRENDIZADO DE MÁQUINA PARA ENTENDER E PROCESSAR IDIOMAS. EM SEGURANÇA DA INFORMAÇÃO, WORDLISTS SÃO FREQUENTEMENTE UTILIZADAS EM TENTATIVAS DE QUEBRA DE SENHA, ONDE UM ATACANTE TENTA ADIVINHAR SENHAS ATRAVÉS DE UM PROCESSO CHAMADO DE ATAQUE DE FORÇA BRUTA OU ATAQUE POR DICIONÁRIO, USANDO LISTAS PRÉ-COMPILADAS DE SENHAS COMUNS E VARIAÇÕES. ESSAS LISTAS PODEM VARIAR EM COMPLEXIDADE, DESDE COMBINAÇÕES SIMPLES DE PALAVRAS E NÚMEROS ATÉ COLEÇÕES EXTENSAS DE POSSÍVEIS SENHAS E FRASES USADAS PARA TESTAR A SEGURANÇA DE SISTEMAS CRIPTOGRAFADOS.

🕵️ SE VOCÊ PEGOU AS PALAVRAS CHAVES ALI SIGNIFICA QUE PEGOU 80% DO QUE VAMOS FAZER,

🕵️ COM A FERRAMENTA CERTA, VAMOS UTILIZAR DESTE RECURSO PARA FAZERMOS UM "ATAQUE DE FORÇA BRUTA (BRUTE FORCE)" E TESTAR SUBDOMINIOS QUE FERRAMENTAS COMUNS NÃO ENCONTRAM FACILMENTE, OU SEJA, VAMOS IDENTIFICAR OUTROS DOMINIOS E TECNICAMENTE QUEBRAR A PORR@ DO CLOACKER,

VAMOS CONTINUAR ENTÃO ⬇️

GO INSTALADO, AGORA É HORA DE INSTALAR AS WORDLISTS, PARA ISSO, DENTRO DO TERMINAL COPIE E COLE O SEGUINTE COMANDO

```
git clone https://github.com/danielmiessler/SecLists.git
```

ESPERE A "CLONAGEM" DO REPOSITÓRIO

APÓS CONCLUIR, VAMOS VERIFICAR SE ESTÁ TUDO OK

<img width="290" height="38" alt="Captura de tela 2025-09-03 140535" src="https://github.com/user-attachments/assets/dc11f496-c400-44d9-8912-bf5a4e3df252" />

DENTRO DO DIRETÓRIO /home/kali DIGITE "ls -1" PARA LISTAR TODOS OS DIRETÓRIOS ALI PRESENTE

<img width="122" height="35" alt="Captura de tela 2025-09-03 140556" src="https://github.com/user-attachments/assets/fa61cde5-1c5d-4432-a761-1470d1a9f7ba" />

UMA VEZ LISTADO, PROCURE PELO DIRETÓRIO "SecLists" PARA VER SE TÁ TUDO OK

SE QUISER NAVEGAR POR LÁ E VERIFICAR TUDO É SÓ IR DANDO

```
$ cd SecLists ; $ ls -1 ; $ cd "nome do diretório"
```

🙋 BELEZA, ATÉ AQUI TUDO CERTO - GOLANG INSTALADO, WORDLISTS OK, E AGORA?

🕵️ AGORA MEU QUERIDO, VAMOS INSTALAR A FERRAMENTINHA 👹

🕵️ ESSA FERRAMENTA É COMUMENTE CONHECIDA COMO <a href="https://github.com/OJ/gobuster">"GOBUSTER"</a>

AGORA VAMOS INTALAR A ÚLTIMA VERSÃO DA FERRAMENTA

```
go install github.com/OJ/gobuster/v3@latest
```

SE NÃO DER CERTO ESSA, TENTA O MÉTODO TRADICIONAL 

```
sudo apt update
sudo apt install gobuster
```

BELEZA ATÉ AQUI NÉ?

INSTALOU CERTINHO, HORA DE VERIFICAR A VERSÃO

```
gobuster version
```

<img width="273" height="61" alt="Captura de tela 2025-09-03 140858" src="https://github.com/user-attachments/assets/2ce14e25-93e0-4dee-abc4-e2d7469212fd" />

ABAIXO VOU DEIXAR UMA BREVE EXPLICAÇÃO DAS FUNCIONALIDADES E COMANDOS ⬇️

```
Modos de Operação

dir: Utilizado para brute-force de diretórios e arquivos em websites.
dns: Utilizado para a enumeração de subdomínios através do brute-force.
vhost: Utilizado para a enumeração de virtual hosts através do brute-force.

Comandos Comuns

-u, --url: Especifica a URL base para o modo dir ou o domínio base para o modo dns. É necessário para iniciar a enumeração.
-w, --wordlist: Caminho para a lista de palavras que será usada para o brute-force.
-t, --threads: Número de threads para executar em paralelo (default é 10). Aumentar o número de threads pode acelerar a enumeração, mas também pode sobrecarregar o servidor alvo.
-x, --extensions: Especifica as extensões de arquivo para procurar no modo dir. Pode ser uma lista separada por vírgulas (por exemplo, .php,.html).
-s, --status-codes: Lista de códigos de status HTTP para considerar como uma "página encontrada". Por padrão, o Gobuster inclui 200, 204, 301, 302, 307, 401, 403.
-o, --output: Especifica o arquivo para salvar os resultados da enumeração.

Exemplos de Uso

Enumeração de Diretórios e Arquivos
Para procurar diretórios e arquivos em um website, você pode usar o modo dir:

gobuster dir -u http://exemplo.com -w /caminho/para/lista-de-palavras.txt -x php,html -t 20

Neste exemplo, -u especifica a URL do alvo, -w especifica o caminho para a lista de palavras, -x adiciona extensões de arquivo específicas à procura, e -t define o número de threads.

Enumeração de Subdomínios

Para enumerar subdomínios de um domínio específico, utilize o modo dns:

gobuster dns -d exemplo.com -w /caminho/para/lista-de-palavras.txt -t 20
Aqui, -d especifica o domínio base para a enumeração de subdomínios, -w para a lista de palavras, e -t para o número de threads.

Enumeração de Virtual Hosts

Embora menos comum, o modo vhost pode ser útil para identificar hosts virtuais (vhosts) em um servidor:

gobuster vhost -u http://exemplo.com -w /caminho/para/lista-de-palavras.txt
A opção -u aqui define a URL do servidor, enquanto -w indica a lista de palavras dos possíveis nomes de vhost.

```

SE QUISER SE APRODUNDAR MAIS É SÓ PESQUISAR, OU NO TERMINAL DIGITAR 

```
gobuster -h
```
AGORA REALMENTE VAMOS PARA O QUE INTERESSA, QUEBRAR CLOACKER ⬇️

https://segredocerto.com/

NO TERMINAL DO KALI VOCÊ VAI DIGITAR

```
gobuster dir -u https://segredocerto.com -w /home/kali/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

SE VOCÊ PRESTOU ATENÇÃO ATÉ AQUI VAI ENTENDER QUE ESPECIFIQUEI A URL "-u" E O CAMINHO DA WORLIST "-w"

APÓS ISSO É APERTAR ENTER E SER FELIZ

<img width="999" height="395" alt="Captura de tela 2025-09-03 141205" src="https://github.com/user-attachments/assets/06d4cf5d-391d-4042-9c60-0659d694489a" />

PONTO DE ATENÇÃO NO "https", SE VOCÊ DEIXAR UMA LETRA FALTANDO ALI ELE VAI ACUSAR ERRO DE PROTOCOLO

<img width="903" height="455" alt="Captura de tela 2025-09-03 141256" src="https://github.com/user-attachments/assets/b80d0c48-063e-42fd-b1c1-923f3973fdd4" />

DENTRO DOS RESULTADOS É POSSÍVEL ENCONTRAR PÁGINA DE DOWNSELL, UPSELL...

<img width="880" height="40" alt="Captura de tela 2025-09-03 141320" src="https://github.com/user-attachments/assets/6d174591-4186-4e72-9254-76d6a019a627" />

ELE VAI TESTANDO...TESTANDO E TESTANDO, ATÉ VOCÊ APERTAR "CTRL + C" PARA PARAR A OPERAÇÃO

<img width="989" height="61" alt="Captura de tela 2025-09-03 141352" src="https://github.com/user-attachments/assets/4c22621d-1131-4b15-bb5a-86cfb110e3f3" />

<img width="898" height="44" alt="Captura de tela 2025-09-03 141404" src="https://github.com/user-attachments/assets/9d5cb82e-7be3-455a-afd4-c3800d6370fe" />

<img width="828" height="43" alt="Captura de tela 2025-09-03 141417" src="https://github.com/user-attachments/assets/42e542da-ec7a-486c-bb2d-2cd96751896e" />













