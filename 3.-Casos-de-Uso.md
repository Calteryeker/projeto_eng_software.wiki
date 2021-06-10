**[UC001] Logar no sistema**

**Ator**: Usuário (Joana)

**Pré-condições**: O login e a senha existem no sistema

**Pós-condições:** A operação de login é realizada com sucesso

**Requisitos relacionados**: [RF001]

* **Fluxo Principal**

  1. O usuário insere os dados (login e senha) e clica no botão “entrar” [FA01] [FE01] [FE02];
  2. A tela principal do serviço é carregada.


* **Fluxo Alternativo**

   * [FA01] - Fechar tela / cancelar login
      1. O usuário clica no botão “fechar”;
      1. O serviço encerra a sua atividade.


* **Fluxo Excepcional**

  * [FE01] - Usuário não encontrado
      1.  O sistema informa que o login não foi encontrado e retorna para a tela inicial.
  * [FE02] - Senha não corresponde ao login
      1.  O sistema informa que a senha está errada para o acesso do respectivo login.


***

**[UC002] Adicionar uma despesa**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** A despesa é adicionada com sucesso

**Requisitos relacionados**: [RF002]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário insere os dados (nome da despesa, valor, data da criação da despesa e categoria) da despesa e clica na opção “adicionar” [FA01] [FE01] [FE02] [FE03];
  1. Lista ordenada com todas as despesas, incluindo a recém adicionada, é carregada.



* **Fluxo Alternativo**

   * [FA01] Fechar tela de criação de nova despesa
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de adição de despesas é encerrado.


* **Fluxo Excepcional**

  * [FE01] Categoria de despesa inválida
      1. O sub serviço informa que não existe uma categoria com o número inserido e pede que o usuário altere o campo “categoria” ou crie uma nova categoria com o nome inserido para prosseguir com a operação
  * [FE02] Valor inválido
      1.  O sub serviço informa que é preciso que o valor seja maior que “0”
  * [FE03] Data inválida
      1. O sub serviço informa que a data inserida é inválida (a data da despesa deve ser anterior ou a mesma do dia da criação)


***

**[UC003] Remover uma despesa**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** A despesa é removida com sucesso

**Requisitos relacionados**: [RF002]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário informa o número da categoria correspondente a despesa a ser removida [FE01];
  1. O sistema lista ordenadamente as despesas da categoria selecionada;
  1. O usuário informa o número da despesa a ser removida [FE02];
  1. O sistema pergunta se o usuário realmente deseja remover a despesa selecionada [FA01];
  1. O usuário clica na opção “confirmar”;
  1. A despesa é removida com sucesso da lista do serviço.

* **Fluxo Alternativo**

   * [FA01]  Cancelar a operação
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de remoção é encerrado.


* **Fluxo Excepcional**

  * [FE01] Categoria inexistente
      1.  O sub serviço informa que não existe nenhuma categoria com o número informado e pede para o usuário digitá-lo novamente.
  * [FE02] Despesa inexistente
      1.  O sub serviço informa que não existe nenhuma despesa com o número informado e pede para o usuário digitá-lo novamente.


***

**[UC004] Alterar uma despesa**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** A despesa é alterada com sucesso

**Requisitos relacionados**: [RF002]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário informa o número da categoria correspondente a despesa a ser alterada [FE01];
  1. O sistema lista ordenadamente as despesas da categoria selecionada;
  1. O usuário informa o número da despesa a ser alterada [FE02];
  1. O usuário informa os novos dados da despesa selecionada [FE03] [FE04] ;
  1. O sistema pergunta se o usuário realmente deseja alterar a despesa selecionada [FA01];
  1. O usuário clica na opção “confirmar”;
  1. A despesa é alterada com sucesso da lista do serviço.

* **Fluxo Alternativo**

   * [FA01]  Cancelar a operação
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de alteração é encerrado.


* **Fluxo Excepcional**

  * [FE01] Categoria inexistente
      1.  O sub serviço informa que não existe nenhuma categoria com o número informado e pede para o usuário digitá-lo novamente
  * [FE02] Despesa inexistente
      1.  O sub serviço informa que não existe nenhuma despesa com o número informado e pede para o usuário digitá-lo novamente.
  * [FE03] Novo valor inválido
      1. O sub serviço informa que é preciso que o valor seja maior que “0”.
  * [FE04] Nova data inválida
      1. O sub serviço informa que a data inserida é inválida (a data da despesa deve ser anterior ou a mesma do dia da criação).


***

**[UC005] Criar uma categoria**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** A categoria é criada com sucesso

**Requisitos relacionados**: [RF002]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário insere o nome da categoria e clica na opção “criar” [FA01] [FE01]
  1. Lista ordenada com todas as categorias, incluindo a recém adicionada, é carregada


* **Fluxo Alternativo**

   * [FA01] Fechar tela de criação de nova categoria
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de adição de categoria é encerrado.


* **Fluxo Excepcional**

  * [FE01] Categoria já cadastrada
      1.  O sub serviço informa que não existe uma categoria com o nome inserido e pede que o usuário altere o campo “nome”.


***

**[UC006] Abrir a visualização geral das despesas**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** O usuário visualiza as suas despesas de forma geral com sucesso.

**Requisitos relacionados**: [RF003]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Visualização geral”;
  1. O sistema gera um arquivo com todas as despesas cadastradas[FE01].

* **Fluxo Alternativo**

* **Fluxo Excepcional**

  * [FE01] Não existem despesas cadastradas
      1. O sistema informa que não existe nenhuma despesa cadastrada.


***

**[UC007] Abrir a visualização gráfica das despesas**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:** O usuário tem acesso a um arquivo .csv de todas as despesas.

**Requisitos relacionados**: [RF003]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Visualizar gráficos”;
  1. O sistema gera um arquivo .csv de todas as despesas cadastradas [FE01].

* **Fluxo Alternativo**

* **Fluxo Excepcional**

  * [FE01] Não existem despesas cadastradas
      1. O sistema informa que não existe nenhuma despesa cadastrada.


***

**[UC008] Criar uma nova meta**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:**  A meta é criada com sucesso

**Requisitos relacionados**: [RF004]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Criar nova meta”;
  1. O usuário digita os dados relativos à nova meta (valor desejado e descrição - o último item pode ser vazio) [FE01] [FE02];
  1. O usuário clica na opção “criar” [FA01];
  1. A nova meta é criada com sucesso.


* **Fluxo Alternativo**

   * [FA01] Fechar tela de criação de nova categoria
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de criação de metas é encerrado.


* **Fluxo Excepcional**

  * [FE01] Já existe uma meta criada no mês inserido
      1.  Cada mês deve ter apenas uma meta associada.
  * [FE02] Valor inválido
      1. O sub serviço informa que é preciso que o valor seja maior que “0”.


***

**[UC009] Remover uma meta**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:**   A meta é removida com sucesso

**Requisitos relacionados**: [RF004]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Remover meta”;
  1. O sistema lista ordenadamente as metas de todos os meses do ano (se algum mês não houver metas haverá uma indicação);
  1. O usuário informa o mês da meta a ser removida [FE01];
  1. O sistema pergunta ao usuário se este realmente deseja excluir a meta daquele mês [FA01];
  1. O usuário clica na opção “confirmar”;
  1. A meta é removida com sucesso.


* **Fluxo Alternativo**

   * [FA01] Fechar tela de criação de nova categoria
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de remoção de metas é encerrado.


* **Fluxo Excepcional**

  * [FE01] Mês inválido
      1.  O sub serviço informa que não existe um mês com o valor informado (o mesmo deve ser entre os valores 1 e 12) e pede que o usuário o digite novamente.
  * [FE02] Não existe uma meta criada no mês inserido
      1. O sub serviço informa que não existe meta no mês com o número informado.


***

**[UC010] Alterar uma meta**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:**  A meta é alterada com sucesso

**Requisitos relacionados**: [RF004]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Alterar meta”;
  1. O sistema lista ordenadamente as metas de todos os meses do ano (se algum mês não houver metas haverá uma indicação);
  1. O usuário informa o mês da meta a ser alterada [FE01];
  1. O usuário informa os novos dados da meta selecionada (valor e descrição) [FE02];
  1. O sistema pergunta se o usuário realmente deseja alterar a meta selecionada [FA01];
  1. O usuário clica na opção “confirmar”;
  1. A meta é alterada com sucesso da lista do serviço


* **Fluxo Alternativo**

   * [FA01] Fechar tela de criação de nova categoria
      1. O usuário clica na opção “cancelar”;
      1. O sub serviço de alteração é encerrado.


* **Fluxo Excepcional**

  * [FE01] Mês inválido
      1.  O sub serviço informa que não existe um mês com o valor informado (o mesmo deve ser entre os valores 1 e 12) e pede que o usuário o digite novamente.
  * [FE02] Valor inválido
      1.  O sub serviço informa que é preciso que o valor seja maior que “0”.


***

**[UC011] Visualizar metas**

**Ator**: Usuário (Joana)

**Pré-condições**: O usuário precisa estar logado no sistema para realizar a operação

**Pós-condições:**   andamento da meta desejada é apresentado ao usuário

**Requisitos relacionados**: [RF004]

* **Fluxo Principal**

  1. O usuário loga no sistema **(Aqui se aplica todo UC001)**;
  1. O usuário clica na opção “Visualizar metas”;
  1. O sistema exibe detalhes sobre as metas de todos os meses do ano (meta definida, meta alcançada e percentual alcançado) (se algum mês não houver metas haverá uma indicação).


* **Fluxo Alternativo**

* **Fluxo Excepcional**











  









    




