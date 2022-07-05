# Termux
---
## Sobre
O termux é um emulador de terminal baseado em debian, e seu maior aliado ao programar  usando o celular

É uma ótima  ferramenta e com poucas limutações

Não é necessário fazer root no aparelho para utiliza-lo, porém algumas fucionalidades necessitam de  super usuario

## Personalização

A primeira coisa que você deve fazer após instalar é trocar a fonte do termux,pois a fonte padrão não exibe maior parte dos ícones

Para trocar a fonte você só precisa apertar e segurar em qualquer lugar da tela até que apareçam as opções _**copy,paste,more...**_ , selecione a opção **more** e irá abrir um menu com algumas possíveis opções

Procure pela opção **style** (ela só vai aparecer se o termux styling estiver instalado) ,ao selecionar **style** vão aparecer opções de mudar fonte e mudar cor de fundo

Você pode  escolher a fonte e cor que mais te agradarem,tambem é possível instalar novas fontes e cores caso queira

Eu particularmente utilizo a cor **one dark** com a fonte **Hack**

Isso só é possível com o **Termux styling** instalado

O termux também pode ser personalizado usando um arquivo `.bashrc`

## Interface
A interface do termux é a de um terminal comum,simplesmente uma tela onde você pode utilizar comandos linux

### Caixa de ferramentas

Acima do teclado você verá uma caixa com ferramentas e teclas úteis  que não estão no teclado comum ou estão ali pra facilitar o acesso

#### Teclas
Com as teclas **HOME** e **END** você pode navegar diretamente pro começo ou final de uma linha de forma rápida

Caso você aperte as teclas **CTRL** ou **ALT** por alguns segundos,ela irá ficar pressionada até que você aperte novamente para desativar

#### Área de texto
Arrastando a caixa de ferramentas da direita pra esquerda você irá abrir uma área de texto,onde você poderá utilizar as ferramentas comuns do teclado

Tudo  que for digitado na área  de texto ficará nela até que você aperte **Enter**

Caso o seu teclado suma,abrir a área de texto irá faze-lo voltar

A área de texto é muito útil em certas situações,porém pode causar alguns bugs,principalmente se você estiver  usando o terminal  dentro do neovim

### Abrindo vários terminais
No termux é possível abrir msis de um terminal por vez

Para fazer isso você deve arrastar a tela na parte superior esquerda e então selecionar **new session**

Note que ao lado de **new session** tem um botão  que ativa e desativa o teclado,você pode usar ele ao invés da área de texto quando seu teclado sumir.

### zoom
Você pode aumentar ou diminuir o zoom no termux fazendo movimento de pinça com 2 dedos


## Conceitos básicos

### Gerenciador de pacotes

Você pode instalar e gerenciar pacotes no termux usando `pkg` ou `apt` ,o apt possui algumas fucionalidades extras mas eu costumo usar pkg

comandos | execução
---|---
`pkg install pacote` | instala o pacote , você pode instalar vários pacotes de  uma vez
`pkg in pacote` | mesma  coisa que pkg install porem mais facil de escrever
`pkg install pacote=1.0` | instala o pacote na versão informada
`pkg upgrade pacote` | atualiza o pacote informado
`pkg  uninstall pacote` | desinstala o pacote informado,  você pode desinstalar vários de uma vez
`pkg search nome` | vai procurar por todos os pacotes com esse nome e os lista
`pkg help` | lista os comandos que você pode  usar com `pkg`


Esses comandos são o suficiente pra começar,porém você pode ver os outros com `pkg help` e `apt help`

### Comandos básicos

Agora alguns comandos básicos que você precisa saber

comando | execução
---|---
`mkdir nome` | cria um diretório com o nome passado
`touch nome` | cria um arquivo com o nome especificado
`cd diretorio` | abre o diretório especificado
`rm arquivo` | apaga o arquivo especificado
`rm -r diretorio` | apaga o diretório especificado
`rm  -rf diretorio` | apaga qualquer  coisa,mesmo que esteja protegido por algo
`mv antigo novo` | move ou renomeia um arquivo mudando o caminho dele
`mv  -r antigo novo` | move ou renomeia um diretório mudando seu caminho
`cp arquivo cópia` | cria uma cópia de um arquivo no caminho especificado
`cp -r diretório cópia` | cria uma cópia de um diretório no caminho especificado
`ls` | mostra os arquivos do diretorio atualiza
`ls -a` | mostra todos os arquivos do diretório atual,mesmo que ocultos
`ls diretório` | mostra os arquivos do diretório especificado
`ls -a diretório` | mostra todos os arquivos do diretório  especificado,mesmo que ocultos
`pwd` | mostra o caminho até o diretorio atual

Existe uma infinidade de outros comandos que você pode e deve pesquisar sobre,mas com esses você já consegue fazer a maioria das coisas sem problema

