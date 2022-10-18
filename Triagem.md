A página de triagem (`triage.php`) é a página principal do sistema de avaliação. Ao realizar o login, o avaliador será direcionado para essa página e será exibida, se disponível, uma edição participante do concurso para avaliação.

# Diferencial de edição
![image](https://user-images.githubusercontent.com/40328018/194776020-d7b7570c-e66f-4f6e-a0ec-a071f8001f2c.png)

Tal como visualizável na Wikipédia, é exibido ao avaliador o diferencial da edição com a marcação de linhas removidas/inseridas.

# Painel
![image](https://user-images.githubusercontent.com/40328018/196536306-c9b51279-33e7-4b79-bd77-9280fb4f97a8.png)

No painel é exibido a situação da fila de edições pendentes de avaliação, quantas edições ainda estão pendentes para serem avaliadas (nas quais o prazo de delay já transcorreu), quantas edições estão em espera (nas quais o prazo de delay ainda não transcorreu) e o dia da avaliação em tela. Em seguida são exibidos os botões para as demais páginas do sistema de wikiconcursos:
* Contador: Gera uma tabela com as estatísticas de pontuação de cada participante.
* Modificar: Abre uma página para modificar uma avaliação feita anteriormente.
* Comparador: Verificador de integridade, exibe ao avaliador possíveis inconsistências no concurso.
* Avaliadas: Gera uma planilha em CSV com todas as edições avaliadas até então.
* Retroceder: Permite marcar como válidas edições realizadas por participantes que tenham efetuado a inscrição depois da edição.
* Avaliadores: Exibe os avaliadores cadastrados no concurso e permite que os gestores do concurso habilitem ou desabilitem avaliadores.
* Pular: Adia a avaliação da edição atual para que seja disponibilizada para avaliação no dia seguinte.
* Sair: Faz o logout do avaliador.

# Avaliação
![image](https://user-images.githubusercontent.com/40328018/194775409-e7da503b-eea2-4a53-ac84-9fc929ad6f07.png)

Menu de avaliação da edição em tela. Possui 4 perguntas:
* Edição válida (Sim/Não): Para informar se a edição foi considerada dentro do escopo do concurso.
* Imagem (Sim/Não): Para informar se o participante inseriu alguma imagem no artigo de acordo com as regras do concurso.
* Alterar bytes: Ao clicar, é exibida uma caixa para que o avaliador modifique a quantidade de bytes que deve ser computada.
* Observação: Para inserir algum comentário que o avaliador julgue pertinente. O preenchimento do campo é obrigatório quando a edição for marcada como inválida e/ou quando a quantidade de bytes for modificada.

# Detalhes da edição
![image](https://user-images.githubusercontent.com/40328018/194776005-bf2a24b6-f357-44ed-8a1c-5c6572b16016.png)

Exibe informações básicas sobre a edição em tela, tal como o nome do participante, o nome do artigo, a quantidade de bytes adicionados, o horário da edição e o sumário informado pelo participante. Adicionalmente, disponibiliza um link para visualização da edição na Wikipédia e outro link para Copyvio Detector.

# Histórico recente
![image](https://user-images.githubusercontent.com/40328018/194775835-b6229571-62c2-4925-88a2-dc8b49c02492.png)

Exibe o histórico do artigo a partir do início do concurso, com o nome do editor, horário e diferença de bytes entre a edição realizada e a edição anterior.

# Última avaliação
![image](https://user-images.githubusercontent.com/40328018/194776085-a3e610c0-3dc1-475c-8417-c25162d16f2b.png)

Exibe os parâmetros da última avaliação realizada e o link da edição na Wikipédia. Um botão é exibido para modificar os parâmetros da avaliação, caso necessário.

# Informações gerais
![image](https://user-images.githubusercontent.com/40328018/194775926-150b465e-cfea-4134-ac0d-54cad15da2f0.png)

Exibe informações básicas sobre as configurações do concurso.