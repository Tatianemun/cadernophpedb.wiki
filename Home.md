# Caderno PHP e banco de dados da Tatii

## Tutorial 1: Olá mundo php
Como criar sua primeira página PHP:

* Tópicos:
* Baixar e Instalar o XAMPP

É preciso baixar o instalador do site: https://www.apachefriends.org/pt_br/index.html

* Rodar o Apache e o MySQL

Depois de instalado você acessa o Explorador de Arquivos do seu computador, entra no "Disco Local", acessa a pasta "xampp". Dentro da pasta "xampp" você procura o arquivo "xampp-control.exe". Com o xampp rodando você aperta "Star" nas opções Apache e MySQL.

* Criar arquivo index.php no VSCode

Abra o Explorador de Arquivos e crie uma pasta nova, de preferencia na aba "Documentos". Após, abra o aplicativo VSCode e adicione sua pasta nova no Workspace. Com a pasta adicionada você seleciona a opção "novo arquivo" e dar o nome do arquivo de "index.php".

* Criar um arquivo  básico HTML:5

Com a sua nova pasta aberta no Workspace e o arquivo "index.php" aberto, escreva na primeira linha do novo arquivo "html5" e selecione a opção "html:5".

* Inserir a tag PHP

Dentro do seu novo arquivo e com o HTML:5 criado, você vai até a tag "< body >" e escrever "<?php". No final, a tag irá fechar dessa maneira "?>". 

* Inserir comando ECHO

Abaixo da tag "<?php" você escreve o comando "echo" vai abrir aspas, e escreva o que deseja e fechar aspas.


## Tutorial 2: Como criar uma conexão entre o banco de dados mysql e uma página php
 Passo a passo para criar uma  conexão entre um banco de dados mysql e uma página php:

* Tópicos:
* Execute o tutorial 1 e faça uma pequena alteração no comando abaixo:

* Inserir comando ECHO

Abaixo da tag "<?php" você escreve o comando "echo" vai abrir aspas, e escreva o que deseja e fechar aspas. Depois coloque um ponto final e escreva "<br>" e coloque ponto e vírgula.

* Digitar o nome das variáveis 

Dentro do <?php, faça dessa maneira:
```
$servidor = "nome do arquivo" ;
$usuario = "nome do usuário" ;
$senha = "a senha" ;
$nomedb = "nome do banco de dados" ;
```
Sempre coloque ponto e vírgula após as aspas.

* Digitar a maneira que a conexão será estabelecida

Para isso, dê um espaço e escreva exatamente dessa forma:
```
$conn = new mysqli ($servidor, $usuario, $senha, $nomedb);

if ($conn->connect_error) {
     die ("Conecao falhou: " . $ conn ->connect_error) ;
}
echo"Conectado ao banco de dados" . "<br>" ;
```

* Colocar a pasta no lugar certo

Coloque a sua pasta no arquivo chamado "htdocs" e depois digite "https://localhost/". Troque o "localhost" pelo nome da sua pasta. Se tudo estiver certo, aparecerá a mensagem "Conectado ao banco de dados".

## Tutorial 3

* Tópicos:
* Inicie a conexão como você fez no tutorial 2;
* Abra o VSCode e abaixo da conexão, escreva esses códigos:

$sql = "SELECT * FROM agenda"; $result = $conn->query($sql);

if ($result->num_rows > 0) { // output data of each row while($row = $result->fetch_assoc()) { echo "id: " . $row["id"]. " - Name: " . $row["nome"]. " " . $row["sobrenome"]. "
"; } } else { echo "0 results"; } $conn->close(); ?>

* Agora teste no "localhost".

## Tutorial 4: Atividade 12 - Revisão

* Tópicos:
* Passo 1

  É necessário usar o Xampp, caso não tenha baixado, baixe o instalador do site através desse site: https://www.apachefriends.org/pt_br/index.html

  Depois de instalado você acessa o Explorador de Arquivos do seu computador, entra no "Disco Local", acessa a pasta "xampp". Dentro da pasta "xampp" você procura o arquivo "xampp-control.exe". Com o xampp rodando você aperta "Star" nas opções Apache e MySQL.

* Passo 2

  Acesse o site "http://localhost/", depois entre em "phpMyAdin" e na sua esquerda clique em "Novo". Em seguida, crie o banco de dados com o nome "escola2".

* Passo 3

  Crie uma tabela com o nome "agenda" e com 3 colunas.

  Preencha os campos solicitados desse modo:

```
ID INT AUTO_INCREMENT PRIMARY, Nome VARCHAR tamanho 50, Telefone VARCHAR tamanho 20;
``` 
  
  Usando o PRIMARY, os números do ID não serão repetidos e usando o VARCHAR você consegue adicionar caracteres.

* Passo 4

  Clique em SQL para inserir todos os dados na tabela. Há uma maneira mais prática de colocar os dados e é essa:

```
INSERT INTO agenda (nome, telefone) 
VALUES ('Fulano','11970807090'),
('Beltrano','11990009999'),
('Ciclano', '11988281121');
```
  A vírgula serve para separar um dado de outro e o ponto vírgula para poder executar o código.

* Passo 5
   Se quiser conferir se tudo está certo ou então consultar todos os registros da tabela, é só ir em SQL e colocar esse código:

```
 SELECT * FROM `agenda`;
```