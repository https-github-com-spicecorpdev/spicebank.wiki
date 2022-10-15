# AVISAR ANTES E APÓS SUBIR UM NOVO PUSH PARA EVITAR CONFLITO DE PULL REQUEST.
# NÃO DAR PUSH AO MESMO TEMPO QUE OUTRA PESSOA.

# 1.0 Clonar repositório

### $`git clone <copiar link do repositório no github(https ou ssh)>` <nome da pasta que ficará o clone>(opcional)
### Entrar na pasta do repositório clonado.

# 1.1 Se o clone do repositório já foi feito em outro momento
### $`git pull`

**SEMPRE FAZER O COMANDO $`git pull` QUANDO FOR FAZER QUALQUER ALTERAÇÃO NO PROJETO**

# 2.0 Criar branch

- **SEMPRE CRIAR UMA NOVA BRANCH QUANDO FOR FAZER QUALQUER NOVA FUNCIONALIDADE NO PROJETO**

- **NÃO ENVIAR VÁRIAS PÁGINAS OU FUNCIONALIDADES DIFERENTES EM UMA ÚNICA BRANCH**

- **PARA CADA ATIVIDADE FAZER UMA NOVA BRANCH**

### $`git checkout -b <feature/nome-da-area-traço-nome-da-branch>`

 - Exemplo: feature/backend-function-login

**``NUNCA`` colocar / (barra) ou espaço no nome da branch, separar o nome por - (traço) e SEMPRE EM INGLÊS**

QUANDO HOUVER CORREÇÃO EM ALGUMA FUNCIONALIDADE
criar nova branch com o padrão a seguir:

### $`git checkout -b <fix/nome-da-area-traço-nome-da-branch>`
 - Exemplo: feature/backend-function-login

# 3.0 Adicionar seus arquivos na pasta do projeto clonado dentro das respectivas pastas ou fazer suas alterações nos arquivos existentes

# 4.0 Comando para verificar status, adicionar alterações no git, commitar e dar push das alterações:

### $`git status` **Verificar os arquivos alterações, os arquivos estarão na cor vermelha!!**

### $`git add .`
O `. (ponto)` adiciona todos os arquivos alterados, para adicionar somente um arquivo(uma alteração):

### $`git add <nomedapasta/arquivo>`

### $`git status` **Verificar se as alterações foram adicionadas, os arquivos mudam para a cor verde!!**

### $`git commit -m"mensagem curta do que foi feito, não ultrapassar 1 linha"`

### $`git status` ** Verificar se há commits a serem feitos. **
Se não foi adicionado todos os arquivos(caso queira fazer commmit de alguns arquivos para o git) é normal aparecer arquivos que foram alterados e não commitados em vermelho!!

### $`git push origin <nomedabranch>` **Envia para o github na branch desejada**

# 5.0 Entrar no github pelo navegador e ir no repositório do projeto
### Aparecerá um botão em verde `compare & pull request`
### Ao clicar neste botão aparecerá uma tela, na qual deverá descrever no padrão a baixo as alterações feitas no projeto:

-[x] Descrição das alterações feitas em poucas palavras.

-[x] Exemplo de mensagem:

-[x] Adição da tela de login no frontend.

Concluir a operação no botão de commit no fim da página.


