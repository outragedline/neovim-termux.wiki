# Possíveis bugs e erros
Usar o neovim no termux pode ter alguns bugs e erros desagradáveis,aqui estarão os erros já conhecidos por mim e como  eu resolvo

## Erros de interface
Os erros de interface são os mais comuns e ocorrem o tempo todo,porém são fáceis de resolver

Esses erros ocorrem principalmente por causa do teclado virtual ,algo que o neovim não espera

Texto sumindo e a parte lualine bugada são os "sintomas" comuns desse bug

Para resolver você pode abrir e fechar a área de texto,mudar o zoom do termux ,girar a tela do celular e navegar pelo arquivo pra cima e pra baixo

## segmentation fault error
Esse é um erro realmente perigoso pois pode te fazer perdee mudanças não salvas no arquivo

As causas principais são abrir terminais dentro do neovim,seja com o comando `:term` ou com o plugin ToggleTerm,o Github Copilot támbem já apresentouvesse erro ao tentar usar o comando `:Copilot panel`

![segmentation fault error](https://user-images.githubusercontent.com/81770118/173489615-c9d90eb4-ea14-4669-a6e5-8bbcea14381f.jpg) 

A imagem acima mostra o erro ocorrendo

Basicamente o terminal passa a descrever o local onde o ponteiro do mouse está,por isso ele escreve ao tocar ou arrastar na tela

Não há uma solução pra esse erro,você vai ter que  fechar esse terminal , aperte CTRL+c pra cancelar a operaçao atual e então digite **exit**

Para evitar esse erro é recomendado que ao invés de abrir o terminal direto no vim,abra  vários terminais no termux ,isso será muito melhor e não tem chance de dar erro


