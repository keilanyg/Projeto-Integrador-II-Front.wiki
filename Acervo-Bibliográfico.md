# Gerenciador de Bibliotecas

### 1. Introdução

O sistema será implementado visando atender todas as necessidades da biblioteca, dando suporte a todas as atividades inerentes ao ambiente da biblioteca. Tal sistema tem por finalidade controlar entrada e saída de acervos, controle de usuários, e emissão de relatórios gerenciais, pesquisa com direito a localização de onde existem determinados livros.

O sistema deve facilitar o gerenciamento da biblioteca, tornando os processos mais ágeis e eficazes, trazendo benefícios para os alunos, professores e para as instituições, melhorando assim o controle das movimentações de livros. Além disso, trará facilidades ao acesso das informações importantes para o auxílio na administração da biblioteca. Como a informática hoje é essencial em qualquer ramo de atividade, o software irá suprir toda necessidade de organização, fornecendo relatórios gerenciais que são de extrema importância para uma eventual tomada de decisão, assim garantindo a qualidade de serviço prestado. 

### 1.1 Funcionalidades:

Manter Livro : Criação, edição e exclusão do item citado.

Realizar Empréstimo: Criação e edição do item citado.

Realizar Devolução: Criar e editar registro de devolução de livros que foram emprestados, para constar no sistema.

Manter Categoria: Criação, edição e exclusão do item citado.

Pesquisar por categoria;

Autenticação: Efetuar login de usuários

Registro de Movimentação como: empréstimo e devolução de obras.

### 2. Requisitos funcionais( Caso de Uso ):

![caso de uso int  II](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/26a44276-f8a7-4f3e-8220-7ad519d96114)

![1](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/6bf8a742-68b8-4fdf-8dd3-ef7be5b26e9d)
![2](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/62dfa01c-41c3-4f4f-8231-798f4a61819a)
![3](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/9db35c02-b7ed-44ba-92ae-0581d40b479b)
![5](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/fbcdd95a-e332-4c16-a3eb-4765d2317e97)
![6](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/696deade-76b6-4855-a967-ce2a067343e2)
![7](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/d0c80011-2b15-41b7-9afe-058046089b40)
![8](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/f8c00114-f0bd-439e-ac53-00f195c147ba)

### 3. Requisitos Não Funcionais.

![9](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/133e45b5-16d1-439d-bc00-94035db76db8)
![10](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/4a04405c-d6c4-4b17-a129-560a3a609748)
![11](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/000830d0-311f-4d2c-ae50-fb380490c2ad)

### 4. Processo de Software - Desenvolvimento Incremental
O Processo de Desenvolvimento Incremental foi escolhido pois o sistema está sendo desenvolvido em partes menores, onde elas são entregues por etapas, e a cada etapa será acrescentado ou aprimorado uma nova funcionalidade.

### 5. Arquitetura de Software -  Arquitetura baseadas em multicamadas
Foi utilizada pois ela usa a interface para executar seus procedimentos, o que torna o sistema independente de localização, podendo estar tanto na mesma máquina como em máquinas separadas. A aplicação pode ser dividida por partes, cada uma responsável por determinadas funções. 
Uma aplicação desenvolvida neste modelo apresenta várias vantagens, dentre elas pode-se destacar a modularização, a facilidade de redistribuição, a economia de conexões no servidor e a escalabilidade.

### 6- Visões Arquiteturais:
### 6.1 - Visão funcional: 

![12](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/646964ac-7f1d-4a1d-90bf-c61c96cd67b2)

### 6.1 - Visão de desenvolvimento:

![13](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/3550d268-494b-4204-ad02-84f25120a793)

### 7- Algumas tabelas de Endpoints:

Livros

![14](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/81d8c8bf-9433-4843-a534-ce249bbe04e2)

Empréstimos

![15](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/0ced41ff-c58a-429b-866a-d057b99dca6b)

Categoria/Editora/Autor

![16](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/3dc99f6d-b1be-4dd7-a43e-195493ba1840)

Login

![17](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/4b3beae3-2435-4db7-a5d9-13b0f39f68a9)

### 8- Modelo Lógico

![Banco](https://github.com/keilanyg/Projeto-Integrador-II-Front/assets/112432902/903c29bc-4120-4ed0-a64d-e40ec283a7ea)
