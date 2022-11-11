Após concluir as configurações do concurso e a ativação do banco de dados, é necessário incluir o usuário responsável por habilitar os demais avaliadores. Para tal, siga uma das opções abaixo.

### Via pré-cadastro

1. Entre na página de login e realize o pré-cadastro do gestor.
2. Entre no banco de dados, acesse a tabela `__credentials` e altere o `user_status` do usuário de `P` para `G`

### Diretamente no banco de dados

1. Entre no banco de dados e acesse a tabela `__credentials`.
2. Insira um nome (recomenda-se a parte inicial do e-mail, antes do arroba)
3. Insira o e-mail
4. Insira o hash da senha (recomenda-se a geração do hash da senha em https://phppasswordhash.com/)
5. Insira a letra `G` como status

> Por conflitos de codificação, as senhas geradas externamente poderão não funcionar ao realizar login. Prefira senhas contendo apenas letras ou números, sem acentos e nem códigos especiais. Uma vez cadastrado, o usuário poderá trocar a senha posteriormente.