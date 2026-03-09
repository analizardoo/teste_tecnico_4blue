# teste_tecnico_4blue
Report de bugs detalhados encontrados

Sistema permite criar contas com campos obrigatórios vazios
•	Descrição: O sistema permite criar contas mesmo quando todos os campos obrigatórios (nome, telefone, e-mail e senha) estão vazios.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta sem os campos obrigatórios.
Passos para reproduzir:
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Deixar todos os campos vazios (nome completo, telefone, e-mail e senha);
4.	Clicar novamente em "Criar Conta".
•	Resultado atual: é possível que o usuário crie uma conta sem inserir dados obrigatórios.
•	Resultado esperado: não deveria haver a possibilidade de o usuário criar contas com campos vazios.
•	Severidade: Crítico.
•	Prioridade: Alta.

Sistema permite criação de conta com e-mail e telefone inválidos 
•	Descrição: O sistema permite a criação de uma conta mesmo com e-mail e telefone inválidos. Após o envio do formulário, o usuário é direcionado para a tela de sucesso, indicando que a conta foi criada.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta com e-mail e telefone inválidos.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos obrigatórios;
4.	Inserir um e-mail inválido (exemplo: teste@ ou teste.com);
5.	Inserir um número de telefone inválido (exemplo: 123 ou teste123);
6.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita os dados inválidos e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar os campos de e-mail e telefone antes de enviar o formulário. Caso os dados estejam inválidos, o cadastro deve ser bloqueado e o sistema deve exibir mensagens informando o erro ao usuário.
•	Severidade: Alta.
•	Prioridade: Alta.

Sistema permite criação de conta com caracteres especiais inválidos nos campos de nome, telefone e e-mail
•	Descrição: O sistema permite a criação de uma conta mesmo com os campos de nome, telefone e e-mail são preenchidos com caracteres especiais inválidos. Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.

•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta com caracteres especiais.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos do formulário utilizando caracteres especiais inválidos, como por exemplo:
Nome completo: !@#$%
Telefone: ^&*()
Email: <>:?/|
4.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita os caracteres especiais inválidos nos campos de nome, telefone e e-mail e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar os dados inseridos nos campos do formulário e impedir a criação da conta contendo caracteres inválidos. O sistema deve exibir mensagens informando o erro ao usuário.
•	Severidade: Média.
•	Prioridade: Média.

Sistema permite criação de conta com letras no campo de telefone 
•	Descrição: O sistema permite a criação de uma conta mesmo com o campo de telefone contendo letras. Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta contendo letras no campo de telefone.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos obrigatórios do formulário;
4.	Inserir letras no campo de telefone (exemplo: teste ou teste123abc);
5.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita letras no campo de telefone e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar o campo de telefone e permitir apenas números. Caso letras sejam inseridas,
o cadastro deve ser bloqueado e o sistema deve exibir uma mensagem informando o erro ao usuário.
•	Severidade: Média.
•	Prioridade: Média.

Sistema permite criação de conta com senha que não atende aos critérios mínimos de aceite
•	Descrição: O sistema permite a criação de uma conta mesmo quando a senha informada não atende aos critérios mínimos de aceite impostos pela interface, que indicam que a senha deve possuir no mínimo 8 caracteres e pelo menos 1 caractere especial. Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta sem seguir os critérios de aceite.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos obrigatórios do formulário;
4.	Inserir uma senha que não atenda aos critérios mínimos, por exemplo:
senha: 1234567
5.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita a senha que não atende aos critérios mínimos de aceite (menos de 8 caracteres e sem caractere especial) e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar o campo de senha antes de permitir o envio do formulário. Caso a senha não atenda aos critérios mínimos de aceite (mínimo de 8 caracteres e pelo menos 1 caractere especial), o cadastro deve ser bloqueado e o sistema
deve exibir uma mensagem informando o erro ao usuário.
•	Severidade: Alta.
•	Prioridade: Alta.

Sistema permite criação de múltiplas contas com o mesmo e-mail
•	Descrição: O sistema permite a criação de múltiplas contas utilizando o mesmo endereço de e-mail. Após o envio do formulário de cadastro com um e-mail já registrado, o usuário é redirecionado para a tela de sucesso, indicando que a nova conta foi criada.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Utilização do mesmo endereço de e-mail em duas ou mais contas.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher todos os campos obrigatórios com dados válidos;
4.	Inserir um endereço de e-mail válido (exemplo: teste@email.com);
5.	Clicar no botão "Criar Conta";
6.	Repetir o processo de criação de conta utilizando o mesmo e-mail;
7.	Clicar novamente no botão "Criar Conta".
•	Resultado atual: O sistema permite criar múltiplas contas utilizando o mesmo endereço de e-mail e redireciona o usuário para a tela de sucesso após cada tentativa de cadastro.
•	Resultado esperado: O sistema deve impedir a criação de contas com um endereço de e-mail já cadastrado anteriormente. Ao tentar utilizar um e-mail existente, o sistema deve exibir uma mensagem informando que o e-mail já está em uso e bloquear o cadastro.
•	Severidade: Alta.
•	Prioridade: Alta.

Sistema permite criação de conta com campos contendo apenas espaços em branco
•	Descrição: O sistema permite a criação de uma conta mesmo quando os campos obrigatórios do formulário são preenchidos apenas com espaços em branco. Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta contendo apenas espaços em branco em todos os campos.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos obrigatórios utilizando apenas espaços em branco
(exemplo: pressionar a tecla espaço várias vezes em cada campo)
4.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita valores compostos apenas por espaços em branco nos campos obrigatórios e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar os campos do formulário e impedir o cadastro quando os campos obrigatórios contiverem apenas espaços em branco. O sistema deve exibir uma mensagem informando que os campos precisam ser preenchidos com dados válidos.
•	Severidade: Alta.
•	Prioridade: Alta.

Campo "Confirmar Senha" não valida correspondência com o campo de senha
•	Descrição: O sistema permite a criação de uma conta mesmo quando o valor inserido no campo "Confirmar Senha" é diferente do valor inserido no campo "Senha". Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de validar o campo "Confirmar Senha".
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos obrigatórios do formulário;
4.	Inserir uma senha válida no campo "Senha" (exemplo: Senha@123);
5.	Inserir uma senha diferente no campo "Confirmar Senha" (exemplo: Senha@124);
6.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita valores diferentes nos campos "Senha" e "Confirmar Senha" e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar se os valores dos campos "Senha" e "Confirmar Senha" são iguais antes de permitir o envio do formulário. Caso os valores sejam diferentes, o cadastro deve ser bloqueado e o sistema deve exibir uma mensagem informando que as senhas não coincidem.
•	Severidade: Alta.
•	Prioridade: Alta.

Sistema permite envio do formulário com campos contendo valores excessivamente longos
•	Descrição: O sistema permite a criação de uma conta mesmo quando os campos do formulário são preenchidos com valores muito longos (grande quantidade de caracteres). Após o envio do formulário, o usuário é redirecionado para a tela de sucesso, indicando que o cadastro foi concluído.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Tentativa de criar conta contendo grande quantidade de caracteres em todos os campos.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Preencher os campos do formulário com valores excessivamente longos
(exemplo: inserir centenas ou milhares de caracteres no campo de nome)
4.	Preencher os demais campos obrigatórios;
5.	Clicar no botão "Criar Conta".
•	Resultado atual: O sistema aceita valores excessivamente longos nos campos do formulário e redireciona o usuário para a tela de sucesso, indicando que a conta foi criada.
•	Resultado esperado: O sistema deve validar o tamanho máximo permitido para os campos do formulário. Caso o limite de caracteres seja ultrapassado, o cadastro deve ser bloqueado e o sistema deve exibir uma mensagem informando o limite permitido.
•	Severidade: Média.
•	Prioridade: Média.

Botão "Criar Conta" permanece habilitado mesmo com campos obrigatórios vazios
•	Descrição: O botão "Criar Conta" permanece habilitado mesmo quando os campos obrigatórios não foram preenchidos. Isso permite que o usuário tente enviar o formulário sem inserir os dados obrigatórios.
•	Passos para reproduzir:
Funcionalidade: Criação de conta.
Cenário: Validar se o botão "Criar Conta" está habilitado mesmos quando os campos obrigatórios não foram preenchidos.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Não preencher os campos obrigatórios;
4.	Observar que o botão "Criar Conta" permanece habilitado
5.	Clicar no botão "Criar Conta" .
•	Resultado atual: O botão "Criar Conta" permanece habilitado mesmo quando os campos obrigatórios estão vazios, permitindo que o usuário tente enviar o formulário.
•	Resultado esperado: O botão "Criar Conta" deve permanecer desabilitado enquanto os campos obrigatórios não estiverem preenchidos com valores válidos.
•	Severidade: Alta.
•	Prioridade: Alta.

Botão "Entrar" permanece habilitado mesmo com campos de login vazios
•	Descrição: O botão "Entrar" permanece habilitado mesmo quando os campos obrigatórios não foram preenchidos. Isso permite que o usuário tente enviar o formulário sem inserir os dados obrigatórios.
•	Passos para reproduzir:
Funcionalidade: Fazer login.
Cenário: Validar se o botão "Entrar" está habilitado mesmos quando os campos obrigatórios não foram preenchidos.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Não preencher os campos obrigatórios;
3.	Observar que o botão "Entrar" permanece habilitado
4.	Clicar no botão "Entrar" .
•	Resultado atual: O botão "Entrar" permanece habilitado mesmo quando os campos obrigatórios estão vazios, permitindo que o usuário tente enviar o formulário.
•	Resultado esperado: O botão "Entrar" deve permanecer desabilitado enquanto os campos obrigatórios não estiverem preenchidos com valores válidos.
•	Severidade: Média.
•	Prioridade: Média.

Sistema permite login com e-mail inválido 
•	Descrição: O sistema permite que o usuário tente realizar login utilizando um endereço de e-mail inválido. Mesmo com o campo de e-mail contendo um valor que não segue o formato correto de e-mail, o sistema aceita o envio do formulário de login. Isso após criar conta com e-mail inválido.
•	Passos para reproduzir:
Funcionalidade: Fazer Login.
Cenário: Tentativa de fazer login com e-mail inválido cadastrado anteriormente.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Crie uma conta contendo um e-mail inválido (exemplo: teste@);
4.	Clicar no botão "Criar Conta";
5.	Navegue até a tela de login;
6.	Inserir o e-mail inválido cadastrado anteriormente no campo de e-mail;
7.	Inserir qualquer valor no campo de senha;
8.	Clicar no botão "Entrar".
•	Resultado atual: O sistema permite o envio do formulário de login mesmo quando o campo de e-mail está inválido.
•	Resultado esperado: O sistema deve validar o e-mail antes de permitir o envio do formulário de Criar Conta e, posteriormente, de Fazer Login. Caso o e-mail esteja inválido, o login deve ser bloqueado e o sistema deve exibir uma mensagem informando o erro ao usuário.
•	Severidade: Alta.
•	Prioridade: Alta.

Campo de e-mail aceita espaços extras sem validação ou aviso ao usuário
•	Descrição: O sistema permite que o usuário insira valores com espaços extras no campo de e-mail sem realizar qualquer tipo de validação ou exibir aviso ao usuário. Isso pode gerar inconsistências na autenticação ou dificultar o login caso os espaços sejam considerados como parte dos dados inseridos.
•	Passos para reproduzir:
Funcionalidade: Fazer Login.
Cenário: Tentativa de entrar na conta com um e-mail contendo espaço.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Inserir um e-mail válido com espaços extras antes ou depois do valor
(exemplo: " teste@email.com ")
3.	Inserir uma senha válida também sem espaços extras
(exemplo: " Senha@123 ")
4.	Clicar no botão "Entrar".
•	Resultado atual: O sistema aceita valores contendo espaços extras no campo de e-mail sem realizar validação ou informar o usuário sobre a presença desses espaços.
•	Resultado esperado: O sistema deve tratar ou validar automaticamente os espaços extras antes ou depois dos valores inseridos no campo de e-mail, ou exibir uma mensagem de validação informando ao usuário que os dados inseridos contêm espaços inválidos.
•	Severidade: Média.
•	Prioridade: Média.

 Sistema exibe mensagem de erro genérica após login sem informar claramente o problema
•	Descrição: Após tentar realizar login no sistema, é exibida uma mensagem de erro genérica (“Erro inesperado”) sem fornecer informações claras sobre o motivo do problema ou orientações para o usuário. Isso dificulta o entendimento da falha e prejudica a experiência do usuário.
•	Passos para reproduzir:
Funcionalidade: Fazer Login.
Cenário: Login com sucesso.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Inserir um e-mail válido no campo de e-mail;
3.	Inserir uma senha válida no campo de senha;
4.	Clicar no botão "Entrar";
5.	Observar a mensagem exibida no canto inferior direto pelo sistema após a tentativa de login.
•	Resultado atual: O sistema exibe uma mensagem genérica de erro (“Erro inesperado”) sem informar claramente o motivo da falha ou orientar o usuário sobre como proceder.
•	Resultado esperado: O sistema deve exibir mensagens de erro claras e específicas, informando o motivo da falha no login e, quando possível, orientando o usuário sobre como resolver o problema.
•	Severidade: Média.
•	Prioridade: Média.

Sistema permite realizar login com campos obrigatórios vazios
•	Descrição: O sistema permite que o usuário tente realizar login mesmo quando os campos obrigatórios de e-mail e senha estão vazios. Após o envio do formulário, o sistema capta no banco de dados a conta vazia criada anteriormente.
•	Passos para reproduzir:
Funcionalidade: Fazer Login.
Cenário: Tentativa de fazer login com os campos obrigatórios vazios.
1.	Acessar https://qa-play-sim.lovable.app/ ;
2.	Clicar no botão "Criar Conta";
3.	Crie uma conta sem inserir nenhum dado nos campos obrigatórios;
4.	Volte para a tela de login;
5.	Não preencha os campos de e-mail e senha;
6.	Clicar no botão "Entrar".
•	Resultado atual: O sistema permite o envio do formulário de login mesmo quando os campos obrigatórios de e-mail e senha estão vazios.
•	Resultado esperado: O sistema deve validar os campos obrigatórios antes de permitir o envio do formulário. Caso os campos de e-mail e senha estejam vazios, o login deve ser bloqueado e o sistema deve exibir mensagens informando que os campos precisam ser preenchidos.
•	Severidade: Alta.
•	Prioridade: Alta.

Inconsistências de Experiência (UX) e sugestões para melhorias de telas:
•	Mensagens de erro pouco claras;
•	Usuário digita senha errada e não recebe feedback imediato;
•	Campo de senha sem indicador de força;
•	Falta de mostrar/ocultar senha;
•	Não permite colar senha.

Problemas de segurança:
•	Sem limite de tentativas de login;
•	Falta de captcha após várias tentativas;
•	Senha aceita valores extremamente fracos;
•	Falta de verificação de e-mail;
•	Possibilidade de entrar em conta com login e senha vazios.


Quais 2 bugs você corrigiria primeiro e por quê?
Os bugs que eu corrigiria primeiro são os bugs que podem interferir à segurança do sistema como o "Sistema permite criação de conta com campos obrigatórios vazios". Esse bug afeta diretamente a integridade dos dados do sistema, pois permite a criação de registros incompletos no banco de dados. Isso pode causar alguns problemas, como inconsistência de dados, falhas em funcionalidades que dependem dessas informações e dificuldade na identificação ou comunicação com o usuário. Também, campos obrigatórios existem justamente para garantir que o sistema receba informações mínimas necessárias para funcionamento correto. Por esse motivo, considero esse bug de alta severidade e prioridade.
O segundo bug que eu corrigiria primeiro seria "Campo "Confirmar Senha" não valida correspondência com o campo de senha". Esse bug afeta diretamente o fluxo de autenticação e segurança da conta do usuário. Se o sistema permite que o campo de confirmação de senha seja diferente da senha original, pode gerar problemas como: usuários criando contas sem saber qual senha foi realmente registrada, erro de login posteriormente, aumento de solicitações de recuperação de senha e impacto negativo na experiência do usuário. Como esse problema compromete um mecanismo básico de segurança e validação de conta, também considero que deve ser tratado com alta prioridade.
