# Termux
---
## Sobre
O termux é um emulador de terminal open source desenvolvido para dispositivos android

Com ele Você pode fazer quase tudo que uma pessoa faz em um computador linux comum

Não é necessário root para usa-lo, porem tem suas limitações

## Personalização

A primeira coisa que você deve fazer após instalar é trocar a fonte do termux,pois a fonte padrão não exibe maior parte dos ícones

Para trocar a fonte você só precisa apertar e segurar em qualquer lugar da tela até que apareçam as opções _copy,paste,more..._ , selecione a opção _more_ e irá abrir um menu com algumas possíveis opções

Procure pela opção _style_ (ela só vai aparecer se o termux styling estiver instalado) ,ao selecionar _style_ vão aparecer opções de mudar fonte e mudar cor de fundo

Você pode  escolher a fonte e cor que mais te agradarem,tambem é possível instalar novas fontes e cores caso queira

Eu particularmente utilizo a cor _one dark_ com a fonte _firacode_

Isso só é possível com o _Termux styling_ instalado

O termux, assim como em qualquer outro terminal bash, pode ser personalizado com um arquivo .bashrc

Esse é um assunto que entra mais no shell script então não vamos abordar muito, mas recomendo que pesquise sobre

## Interface
A interface do termux é a de um terminal comum,simplesmente uma tela onde você pode utilizar comandos linux

### Caixa de ferramentas
[mais informações](https://wiki.termux.com/wiki/Touch_Keyboard) 
Acima do teclado você verá uma caixa com ferramentas e teclas úteis  que não estão no teclado comum ou estão ali pra facilitar o acesso

#### Teclas Extras
Com as teclas _HOME_ e _END_ você pode navegar diretamente pro começo ou final de uma linha de forma rápida

Caso você aperte as teclas _CTRL_ ou _ALT_ por alguns segundos,ela irá ficar pressionada até que você aperte novamente para desativar


Essas teclas podem ser personalizadas no arquivo  `~/.termux/termux.properties` seguindo o tutorial na [wiki oficial do termux](https://wiki.termux.com/wiki/Touch_Keyboard)

Também existem outros botões como _F1,F2,F3 e assim por diante_

Isso tambem pode ser visto na [wiki oficial do termux](https://wiki.termux.com/wiki/Touch_Keyboard), mas os principais que são as teclas _FN_, você pode acessar apertando _aumentar volume + o numero que você quer_

_Aumentar volume+1 = F1_ , _aumentar volume+2 = F2_ e assim por diante

_Aumentar volume+0 representa a tecla F10_


#### Área de texto
Arrastando a caixa de ferramentas da direita pra esquerda você irá abrir uma área de texto,onde você poderá utilizar as ferramentas comuns do teclado

Tudo  que for digitado na área  de texto ficará nela até que você aperte _Enter_

Caso o seu teclado suma,abrir a área de texto irá faze-lo voltar

A área de texto é muito útil em certas situações,porém pode causar alguns bugs,principalmente se você estiver  usando o terminal  dentro do neovim

### Abrindo vários terminais
No termux é possível abrir msis de um terminal por vez

Para fazer isso você deve arrastar a tela na parte superior esquerda e então selecionar _new session_

Note que ao lado de _new session_ tem um botão  que ativa e desativa o teclado,você pode usar ele ao invés da área de texto quando seu teclado sumir.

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
`cd` | abre o diretório home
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

## Proot distro
Proot distro é uma ferramenta que te permite instalar uma distro linux no Termux

Utilizando essa ferramenta você pode baixar um ubuntu, fedora, manjaro, arch, etc e usar no seu celular pra extender ainda mais seus horizontes

Se você seguiu o metodo de instalação completo no README então você já tem um archlinux baixado e funcionando

O archlinux é a melhor distro dentre as disponiveis no proot-distro, então recomendo continuar com ela
