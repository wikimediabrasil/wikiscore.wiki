Ao criar um novo concurso, as configurações são inseridas no arquivo de dados (`data.php`). Para cada concurso uma nova array deve ser inserida no final do arquivo, tal como o seguinte exemplo:

```php
'name_id' => array(
    'start_time'            => "1615766399",
    'end_time'              => "1621123200",
    'name'                  => "Example Contest 2020",
    'revert_time'           => "24",
    'official_list_pageid'  => "6496164",
    'category_pageid'       => "6517644",
    'category_petscan'      => "231212",
    'endpoint'              => "https://domain/w/index.php",
    'api_endpoint'          => "https://domain/w/api.php",
    'outreach_name'         => 'Museu/Wikiconcurso',
    'bytes_per_points'      => "3000",
    'max_bytes_per_article' => "90000",
    'pictures_per_points'   => "5",
    'pictures_mode'         => "0",
    'max_pic_per_article'   => "3",
    'minimum_bytes'         => "200",
    'theme'                 => "color",
    'color'                 => "6667AB"
)
```

## Parâmetros

### name_id - Obrigatório

Nome abrevidado do concurso. Procure manter esse nome simples e sem caracteres especiais.

### start_time / end_time (Horário de início/término) - Obrigatório

Horários que a ferramenta deve utilizar para considerar as edições feitas pelos participantes. Tais horários devem ser inseridos no formato "unix". Para calcular o horário, [clique aqui].(https://www.epochconverter.com/)

### name (Nome do concurso) - Obrigatório

Nome do concurso. Para fins de clareza, recomenda-se inserir o nome sem prefixos (tal como "Wikiconcurso X").

### revert_time (Tempo de reversão) - Obrigatório

O prazo, em horas, que a ferramenta deve "segurar" a disponibilização das edições para avaliação. Esse prazo é útil para que a edição realizada seja apreciada pela própria comunidade de editores, onde o conteúdo inserido possa ser revertido ou eliminado. Esse valor deve ser preferencialmente associado com o prazo de atualização do banco de dados, para que as alterações realizadas na wiki sejam refletidas no banco de dados. Recomenda-se um prazo padrão de 24 horas.

### official_list_pageid (ID de página da lista oficial) - Obrigatório

ID da página da wiki onde os artigos participantes devem estar listados. Esses artigos devem estar devidamente linkados para que sejam reconhecidos pela ferramenta. O ID da página pode ser encontrado no menu lateral "Informações da página".

### category_pageid (ID da categoria oficial) - Obrigatório

ID da categoria onde os artigos participantes devem estar categorizados. O ID da categoria pode ser encontrado no menu lateral "Informações da página".

### category_petscan (PetScan ID) - Opcional

Caso desejado, é possível designar um [PetScan ID](https://meta.wikimedia.org/wiki/PetScan/en#PetScan_ID_(PSID)) ao invés de uma categoria. Note que se ambos forem fornecidos, apenas o PetScan ID será considerado.

### endpoint (Ponto de acesso) - Obrigatório

Endereço do ponto de acesso principal da wiki. Por exemplo, o ponto de acesso da Wikipédia em português é https://pt.wikipedia.org/w/index.php. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Index.php).

### api_endpoint (Ponto de acesso da API) - Obrigatório

Endereço do ponto de acesso da API da wiki. Por exemplo, o ponto de acesso da API da Wikipédia em português é https://pt.wikipedia.org/w/api.php. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Api.php).

### outreach_name (Nome do concurso no Outreach Dashboard) - Obrigatório

URL do concurso no Outreach Dashboard. Se o link for "https://outreachdashboard.wmflabs.org/courses/Foo/Bar", o valor que deve ser inserido será "Foo/Bar".

### bytes_per_points (Bytes por ponto) - Obrigatório

Valor necessário de bytes para que seja conferido 1 ponto ao participante. 

### max_bytes_per_article (Máximo de bytes por artigo-participante) - Obrigatório

Valor máximo de bytes que será considerado por cada artigo e por cada participante.

### minimum_bytes (Mínimo de bytes por edição) - Opcional

Valor mínimo de bytes necessário para que uma edição seja avaliável. Caso seja informado o valor `-1`, o sistema disponibilizará edições com número de bytes negativos para avaliação.

### pictures_per_points (Imagens por ponto) - Obrigatório

Número necessário de imagens inseridas nos artigos para que seja conferido 1 ponto ao participante.

### max_pic_per_article (Máximo de imagens por artigo-participante) - Obrigatório

Valor máximo de imagens que será considerado por cada artigo e por cada participante.

### pictures_mode (Modo de imagem) - Obrigatório

Configuração de contabilização das imagens. Três modos são aceitos nesse campo:
* 0 = Sistema booleano por artigo. Contabiliza apenas a inserção de uma imagem em um artigo, ignorando outras imagens adicionadas no mesmo artigo. 
* 1 = Sistema booleano por edição. Contabiliza apenas a inserção de uma imagem em uma edição, ignorando outras imagens adicionadas na mesma edição. 
* 2 = Sistema integer. Contabiliza cada imagem inserida no artigo até o máximo estabelecido em 'max_bytes_per_article'.

### theme (Tema) - Obrigatório

Esquema de cores que será utilizado internamente na ferramenta. Consulte a lista completa [aqui](https://www.w3schools.com/w3css/w3css_colors.asp).

### color (Cor) - Opcional

Caso necessite de mais opções de cores, defina o parâmetro do tema como `color` e insira nesse parâmetro um valor de cor hexadecimal sem #.