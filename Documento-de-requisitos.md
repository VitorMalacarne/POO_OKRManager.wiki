# Documento de Requisitos: OKR Manager

## Resumo

O OKR Manager é um aplicativo de software desenvolvido em C# com o uso do Entity Framework Core (EF Core) para permitir que os usuários gerenciem e acompanhem o progresso de seus Objetivos e Resultados-Chave (OKRs) pessoais. Este projeto foi concebido para ajudar indivíduos a adotar e implementar uma abordagem baseada em OKRs para o gerenciamento de projetos e metas pessoais.

## Requisitos Funcionais

**RF01:** Gerenciamento de Objetivos
- Os usuários devem poder criar, visualizar, editar e excluir seus Objetivos pessoais.
- Cada Objetivo deve permitir que o usuário defina um título, descrição, data de início e data de conclusão.
- Os usuários devem poder associar resultados-chave a cada Objetivo.
- A medida que os Resultados-Chave são todos concluídos, o Objetivo e marcado como concluído.

**RF02:** Gerenciamento de Resultados-chave
- Os usuários devem poder criar, visualizar, editar e excluir seus  Resultados-Chave para determinado Objetivos.
- Cada Resultado-chave deve permitir que o usuário defina um título, descrição, data de início e data de conclusão.
- Deve ser possível marcar os Resultados-chave como concluídos à medida em que as metas são alcançadas.

**RF03:** Operacionalização de Metas
- Os usuários devem ter a capacidade de dividir cada Resultado-Chave em etapas ou tarefas menores.
- Os usuários devem poder criar, visualizar, editar e excluir suas Sub-Tarefas para determinado Resultado-Chave.
- Deve ser possível marcar as etapas ou tarefas como concluídas à medida que são realizadas.

**RF03:** Acompanhamento de Progresso
- O sistema deve fornecer uma visualização clara do progresso de cada OKR, incluindo o status de conclusão e o desempenho em relação às metas estabelecidas.


## Requisitos Não Funcionais

**RNF01:** Tecnologias Principais
- O sistema deve ser desenvolvido em C# utilizando o Entity Framework Core (EF Core) para a persistência de dados.

**RNF02:** Usabilidade e Interface do Usuário
- A interface do usuário deve ser intuitiva e fácil de usar, garantindo uma curva de aprendizado mínima para os usuários.
- O sistema será um aplicativo console.

**RNF03:** Segurança
- Deve ser implementada uma autenticação segura para proteger os dados dos usuários.
- A autenticação controla quais dados o usuário precisa acessar.

