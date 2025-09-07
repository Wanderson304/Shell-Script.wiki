**Variáveis**

[Como ler e definir variáveis de ambiente e de shell no Linux](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-linux-pt) <br>

- Declarar uma variável <br>
  nome_variavel=valor_variavel

- Chamar uma variável <br>
  $nome_variavel

- Exibir todas as variáveis do sistema.<br>
  printenv

- Exibir todas as variáveis do sistema.<br>
  env

- Destruir uma variavel<br>
  unset [Nome_da_Variavel]

- Exibir informações de uma variavel<br>
  set | grep [Nome_da_variavel]

- Exportar uma variável para o sistema<br>
- Obs: A variavel será apagada após a sessão atual for encerrada.<br>
  export [Nome_da_variavel]

- Encontar uma variavel dentro das variaveis de ambiente do sistema em **evn**<br>
  evn | grep [Nome_da_variavel_procurada]<br>

- Encontar uma variavel dentro das variaveis de ambiente do sistema em **printenv**<br>
  printenv | grep [Nome_da_variavel_procurada]<br>

**Arrays**

- Declarar um Array com 4 elementos<br>
  frutas=("Maça","Manga","Jaca","Goiaba")

- Exibir o primeiro elemento de um Array<br>
  echo ${frutas[0]}

- Exibir quantos elementos tem um determinado Array<br>
  echo ${#frutas[@]}

- Exibir todos os elementos de um Array<br>
  echo ${frutas[*]}

- Exibir os elementos de um Array a partir da segunda posição<br>
  echo ${frutas[0]:1}

- Exibir os elementos de um Array a partir da terceira posição<br>
  echo ${frutas[0]:2}

- Exibir elementos de do Array a partir do 2º elemento até o 4º<br>
  :1:3 é espaço de elementos desejados<br>
  echo ${frutas[@]:1:3}

- Deletar o o terceiro elemento de um Array<br>
  unset frutas[2]

- Deletar todos os elementos do Array<br>
  unset frutas

