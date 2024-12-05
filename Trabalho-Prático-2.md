# Sistema de Gerenciamento de Clientes  
Professor: Matheus Conrad  
Disciplina: Técnicas de Programação Avançada  
## Equipe

Ana Júlia Caetano Martins  
Davidson Carvalho dos Santos  



## Descrição do Problema

Com o crescimento contínuo das operações de empresas globais, a gestão eficiente de clientes tornou-se essencial para manter a competitividade no mercado. Este trabalho aborda o desafio de implementar um sistema robusto e eficiente para gerenciar o cadastro de clientes de uma empresa que lida com grandes volumes de dados. O principal objetivo é desenvolver um sistema capaz de realizar operações fundamentais, tais como:
- Listar clientes em ordem alfabética, permitindo uma visualização organizada.
- Pesquisar clientes, facilitando o acesso rápido a informações específicas.
- Inserir novos clientes, garantindo a atualização contínua da base de dados.
- Remover clientes, mantendo os registros consistentes e atualizados.

Devido ao grande volume de dados, a manipulação eficiente se torna um aspecto crítico. Para isso, o sistema deve:
- Utilizar algoritmos de ordenação externa, otimizando o uso de memória durante o processamento de grandes arquivos.
- Prover uma interface gráfica (GUI) baseada em JFrames, respeitando o estilo visual do Windows, para uma experiência de usuário intuitiva e consistente.

## Arquitetura da aplicação com diagrama de classes
![TPA](https://github.com/user-attachments/assets/a2acc72f-51a2-4022-9556-8fbf151a53d2)

## Descrição dos principais algoritmos utilizados
O método `ordenaClientes()` é responsável por ordenar os registros de clientes provenientes de um arquivo. Caso o arquivo ainda não tenha sido selecionado, o método exibe um diálogo para o usuário escolher o arquivo a ser carregado. Em seguida, utiliza um buffer para ler os clientes em blocos com tamanho definido, ordená-los usando o método Arrays.sort e armazená-los em arquivos temporários chamados de blocos. Cada bloco ordenado é gravado em um arquivo individual, e os nomes desses arquivos são armazenados em uma lista para uso posterior no processo de mesclagem.  

O método `merge()` realiza a fusão dos blocos ordenados gerados previamente, criando um único arquivo final chamado clientes_ordenados. Para isso, ele inicializa buffers de leitura para cada bloco e carrega o primeiro cliente de cada um. Em seguida, identifica o cliente com o menor valor entre os buffers e o escreve no buffer de saída, atualizando o cliente atual daquele bloco. O processo é repetido até que todos os registros tenham sido processados. Após concluir a fusão, o método fecha os buffers utilizados e apaga os arquivos temporários correspondentes aos blocos.  

O método `inserirCliente()` é responsável por adicionar um novo cliente ao arquivo de clientes carregado. Primeiro, verifica se há um arquivo carregado; caso contrário, exibe uma mensagem de erro ao usuário. Em seguida, abre o arquivo em modo de leitura, carrega todos os clientes existentes para uma lista em memória e fecha o buffer de leitura. O novo cliente é então adicionado à lista de clientes existentes. Posteriormente, o arquivo é aberto em modo de escrita, e todos os clientes (incluindo o novo) são reescritos no arquivo. Se ocorrer algum erro durante o processo, uma mensagem é exibida ao usuário. Após a operação, o método redefine o modelo da tabela e reabre o buffer em modo de leitura para atualizar a exibição dos dados.  

Os métodos `pesquisarNomeClientes()`, `pesquisarSobrenomeClientes()`, `pesquisarEnderecoClientes()`, `pesquisarTelefoneClientes()` e `pesquisarScoreClientes()` são responsáveis por buscar e exibir clientes que correspondam a um termo de pesquisa específico. Cada método inicia obtendo o termo de pesquisa a partir de um campo de texto (searchField) e verificando se ele não está vazio. Em seguida, o buffer de clientes é associado a um arquivo e inicializado no modo de leitura para acessar os dados do arquivo carregado. Antes de exibir os resultados, o modelo da tabela é resetado para remover dados de pesquisas anteriores. Se um cliente atende ao critério de pesquisa, seus dados são adicionados a uma nova linha no modelo da tabela, exibindo informações como nome, sobrenome, telefone, endereço e score de crédito. Esse processo se repete até que todos os registros tenham sido processados.   

O método `removerCliente()` é responsável por excluir um cliente específico do arquivo carregado. Inicialmente, verifica se um arquivo está carregado; caso contrário, exibe uma mensagem de erro. Em seguida, utiliza o buffer em modo de leitura para carregar todos os clientes existentes do arquivo para uma lista temporária, excluindo o cliente que corresponde ao fornecido como argumento. Durante esse processo, apenas os clientes diferentes do cliente a ser removido são adicionados à lista. Depois de filtrar os clientes, o método inicializa o buffer em modo de escrita para sobrescrever o arquivo original com os clientes atualizados (sem o cliente removido). Cada cliente da lista é adicionado ao buffer de escrita, que posteriormente grava os dados no arquivo. Se ocorrer algum erro no processo, uma mensagem de erro é exibida ao usuário. Finalmente, o modelo da tabela é redefinido, e o buffer de leitura é reaberto para garantir que as alterações sejam refletidas na interface do usuário.  

## Instruções de execução

### Requisitos
Java Development Kit (JDK): Versão 11 ou superior.
IDE recomendada: IntelliJ IDEA (ou qualquer outra compatível com projetos Java).
Maven: Para gerenciamento de dependências.
Sistema operacional: Windows, macOS ou Linux.

### Como Executar
Clone o Repositório:
`git clone https://github.com/anajcaetanom/tpa-trabalho-2.git`

Compile o Projeto com Maven: 
Navegue até a pasta do código (module) e execute:
`mvn clean install`	

Execute o Programa Principal: 
Use a IDE ou o seguinte comando:
`java -jar target/tpa-trabalho-2-1.0-SNAPSHOT.jar`