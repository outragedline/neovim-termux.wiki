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


