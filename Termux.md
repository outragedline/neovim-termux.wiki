# Termux
---
## Sobre
Termux é um aplicativo pra  android que roda um terminal linux,e te permite fazer quase tudo que um computador faria



## Instalação


Ele está disponível pra download na  play store,porém essa versão é completamente desatualizada e não deve ser baixada

Você deve instalar diretamente no  github ou pelo f-droid


Os links abaixo levam diretamente aos apks do fdroid,baixe ambos e os instale através do seu gerenciador de arquivos

[clique aqui para baixar o termux](https://f-droid.org/repo/com.termux_118.apk)

[clique aqui para baixar o termux styling](https://f-droid.org/repo/com.termux.styling_29.apk)

[Clique aqui para instalar o termux api](https://f-droid.org/repo/com.termux.api_51.apk)


Após instalar o termux,abra e cole o comando
```
apt update
```

Dê  enter,e após o processo terminar cole o comando

```
apt upgrade --fix-missing
```

Uma confirmação será necessária,confirme digitando **y**

Esses dois comandos vão atualizar os pacotes do termux e  garantir que tudo está como deveria estar

Após confirmar ele  irá continuar atualizando tudo,porém ira parar pra pedir algumas configurações,só ignore e dê **enter** toda vez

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

# Pacotes recomendados

## ncdu

###  Sobre
O ncdu é um pacote que te permite ver o tamanho de cada arquivo e pode ser bem útil no seu dia a dia

### Instalação

```
pkg install ncdu
```

### Uso
Utilizando o comando `ncdu` ele irá abrir uma tela com todos os arquivos e diretórios dentro do diretório atual e mostrar o peso de cada um deles
![ncdu](https://user-images.githubusercontent.com/81770118/173487759-c3546f81-97dd-47f8-894b-f11ba2612e64.jpg) 

Para sair do ncdu aperte `CTRL+c`

## tree
### Sobre
O tree é um pacote que mostra todos os seus  arquivos de maneira organizada


### Instalação
```
pkg install tree
```
### Uso
Utilizando o comando `tree` todos os arquivos dentro do diretório atual serão mostrados da seguinte maneira

![tree](https://user-images.githubusercontent.com/81770118/173488839-0fbda044-27c6-4bb8-a7ed-9466e8a23ace.jpg)

É um pacote que me ajuda bastante então recomendo instalar

## lazygit

### Sobre
lazygit é um pacote  muito interessante pra trabalhar com git pois fornece uma visualização fácil de commits,stashs,branches,etc

### Instalação
```
pkg install lazygit
```

### Uso
Utilizando o comando `lazygit` será aberta uma interface onde você pode navegar usando as setinhas da  base de ferramentas

![lazygit](https://user-images.githubusercontent.com/81770118/173488035-50bcda11-e1dd-4ac1-91cb-bede1dc35b6a.jpg) 

Com as setas você pode trocar entre as seções,com as setas pra cima e pra baixo você navega entre as opções da seção atual

As informações do arquivo ou opção selecionada aparecem do lado direito ,nessa grande tela

Para fechar aperte `CTRL+c`

## Pandoc

### Sobre
Pandoc é uma ferramenta que consegue converter **markdown** em **html**

Ele não é muito útil se  você não usa linguagem markdown,mas caso você use,isso pode te ajudar bastante a entender como as coisas fucionam e desenvolver páginas melhores usando markdown

### Instalação
```
pkg install pandoc
```

### Uso
utilize o comandov`pandoc arquivo.md` e a conversão pra html erá  mostrada na tela

## live-server

###  Sobre
Essa é a mesma extensão que existe no vscode e serve para rodar um servidor local,te possibilitando por exemplo rodar um arquivo html

### Instalação
O live server não pode ser baixado usando pkg ou apt pois ele só está disponível no gerenciador de pacote **npm**

Primeiro nós precisamos instalar o nodejs

```
pkg install  nodejs-lts
```
Com o node instalado,agora sim podemos instalar o  live-server
```
npm i  -g live-server
```

### Uso
Para usar o live-server você pode abrir um arquivo  diretamente ou abrir um diretório
`live-server arquivo`

Caso não seja especificado nenhum arquivo ou diretório,o servidor será  aberto no diretório atual

Normalmente o navegador abre logo após rodar o comando,caso contrário vc pode abrir manualmente através do link informado (localhost)

