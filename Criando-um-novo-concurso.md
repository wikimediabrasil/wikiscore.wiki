![image](https://user-images.githubusercontent.com/40328018/201189773-9119cf51-65b0-4a2f-b102-b87057f71c6a.png)

## Parâmetros

### Nome do concurso - Obrigatório

Nome do concurso. Para fins de clareza, recomenda-se inserir o nome sem prefixos (tal como "Wikiconcurso X").

### Código interno - Obrigatório

Nome abreviado do concurso. Procure manter esse nome simples e curto. São aceitos apenas 'underlines' e letras minúsculas sem acentos.

### Horário de início/término - Obrigatório

Horários que a ferramenta deve utilizar para considerar as edições feitas pelos participantes.

### Endereço do endpoint - Obrigatório

Endereço do ponto de acesso principal da wiki. Por exemplo, o ponto de acesso da Wikipédia em português é https://pt.wikipedia.org/w/index.php. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Index.php).

### Endereço do API - Obrigatório

Endereço do ponto de acesso da API da wiki. Por exemplo, o ponto de acesso da API da Wikipédia em português é https://pt.wikipedia.org/w/api.php. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Api.php).

### Tempo de reversão em horas - Obrigatório

O prazo, em horas, que a ferramenta deve "segurar" a disponibilização das edições para avaliação. Esse prazo é útil para que a edição realizada seja apreciada pela própria comunidade de editores, onde o conteúdo inserido possa ser revertido ou eliminado. Esse valor deve ser preferencialmente associado com o prazo de atualização do banco de dados, para que as alterações realizadas na wiki sejam refletidas no banco de dados. Recomenda-se um prazo padrão de 24 horas.

### ID da lista de artigos - Obrigatório

ID da página da wiki onde os artigos participantes devem estar listados. Esses artigos devem estar devidamente linkados para que sejam reconhecidos pela ferramenta. O ID da página pode ser encontrado no menu lateral "Informações da página".

### ID da categoria de artigos - Obrigatório

ID da categoria onde os artigos participantes devem estar categorizados. O ID da categoria pode ser encontrado no menu lateral "Informações da página".

### PetScan ID dos artigos - Opcional

Caso desejado, é possível designar um [PetScan ID](https://meta.wikimedia.org/wiki/PetScan/en#PetScan_ID_(PSID)) ao invés de uma categoria. Note que se ambos não podem ser fornecidos em um mesmo concurso.

### Nome do concurso no Outreach Dashboard - Obrigatório

URL do concurso no [Outreach Dashboard](https://outreachdashboard.wmflabs.org/). Se o link for "https://outreachdashboard.wmflabs.org/courses/Foo/Bar", o valor que deve ser inserido será "Foo/Bar".

### Bytes por ponto - Obrigatório

Valor necessário de bytes para que seja conferido 1 ponto ao participante. 

### Máximo de bytes por artigo-participante - Obrigatório

Valor máximo de bytes que será considerado por cada artigo e por cada participante.

### Mínimo de bytes por edição - Opcional

Valor mínimo de bytes necessário para que uma edição seja avaliável. Caso seja informado o valor `-1`, o sistema disponibilizará edições com número de bytes negativos para avaliação.

### Imagens por ponto - Obrigatório

Número necessário de imagens inseridas nos artigos para que seja conferido 1 ponto ao participante.

### Máximo de imagens por artigo-participante - Opcional

Valor máximo de imagens que será considerado por cada artigo e por cada participante.

### Modo de imagem - Obrigatório

Configuração de contabilização das imagens. Três modos são aceitos nesse campo:
* Por artigo. Contabiliza apenas a inserção de uma imagem em um artigo, ignorando outras imagens adicionadas no mesmo artigo. 
* Por edição. Contabiliza apenas a inserção de uma imagem em uma edição, ignorando outras imagens adicionadas na mesma edição. 
* Por imagem. Contabiliza cada imagem inserida no artigo até o máximo estabelecido no campo acima.

### Tema - Obrigatório

Esquema de cores que será utilizado internamente na ferramenta.

### Cor personalizada (hex) - Opcional

Caso necessite de mais opções de cores, defina o parâmetro do tema como `Personalizado` e insira nesse parâmetro um valor de cor hexadecimal sem #.

### E-mail do gestor - Obrigatório

E-mail do avaliador responsável por gerir o concurso. A senha de acesso será enviada por e-mail.