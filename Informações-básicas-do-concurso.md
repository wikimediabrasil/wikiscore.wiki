Ao criar um novo concurso, as configurações são inseridas no arquivo de dados (`data.php`). Para cada concurso uma nova array deve ser inserida no final do arquivo, tal como o seguinte exemplo:

'name_id' => array(
        'start_time'            => "1615766399",           //Unix time
        'end_time'              => "1621123200",           //Unix time
        'name'                  => "Example Contest 2020", //Long name of the contest
        'revert_time'           => "24",            //Recommended, but can be changed
        'official_list_pageid'  => "6496164",              //Page ID of the list of articles
        'category_pageid'       => "6517644",              //Category containing the articles
        'endpoint'              => "https://domain/w/index.php",
        'api_endpoint'          => "https://domain/w/api.php",
        'outreach_name'         => 'Museu/Wikiconcurso',   //Course address at outreachdashboard.wmflabs.org/courses/
        'bytes_per_points'      => "3000",                 //Number of bytes needed to reach 1 point
        'max_bytes_per_article' => "90000",                //Maximum number of bytes allowed per article, per participant
        'pictures_per_points'   => "5",                    //Number of images needed to reach 1 point
        'pictures_mode'         => "0",                    //See below
        'max_pic_per_article'   => "3",                    //Maximum number of pictures allowed per article, per participant
        'theme'                 => "amber"                 //See list: https://www.w3schools.com/w3css/w3css_colors.asp
)

Observando cada parâmetro:

## name_id

Nome abrevidado do concurso. Procure manter esse nome simples e sem caracteres especiais.

## start_time / end_time (Horário de início/término)

Horários que a ferramenta deve utilizar para considerar as edições feitas pelos participantes. Tais horários devem ser inseridos no formato "unix".

## name (Nome do concurso)

Nome do concurso. Para fins de clareza, recomenda-se inserir o nome sem prefixos (tal como "Wikiconcurso X").

## revert_time (Tempo de reversão)

O prazo, em horas, que a ferramenta deve "segurar" a disponibilização das edições para avaliação. Esse prazo é útil para que a edição realizada seja apreciada pela própria comunidade de editores, onde o conteúdo inserido possa ser revertido ou eliminado. Esse valor deve ser preferencialmente associado com o prazo de atualização do banco de dados, para que as alterações realizadas na wiki sejam refletidas no banco de dados. Recomenda-se um prazo padrão de 24 horas.

## official_list_pageid (ID de página da lista oficial)

ID da página da wiki onde os artigos participantes devem estar listados. Esses artigos devem estar devidamente linkados para que sejam reconhecidos pela ferramenta. O ID da página pode ser encontrado no menu lateral "Informações da página".

## category_pageid (ID da categoria oficial)

ID da categoria onde os artigos participantes devem estar categorizados. O ID da categoria pode ser encontrado no menu lateral "Informações da página".

## endpoint (Ponto de acesso)

Endereço do ponto de acesso principal da wiki. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Index.php).

## api_endpoint (Ponto de acesso da API)

Endereço do ponto de acesso da API da wiki. Consulte mais informações no [manual da MediaWiki](https://www.mediawiki.org/wiki/Manual:Api.php).

## outreach_name (Nome do concurso no Outreach Dashboard
