## Estúdio Ghibli API

### URL da Documentação:
- https://ghibliapi.vercel.app/#

### URL de Acesso a API:
- https://ghibliapi.vercel.app

### Endpoints:

 #### Lista de Endpoints da Aplicação:
| Função | Endpoint |
|:---|:---|
| Pega todos os filmes | https://ghibliapi.vercel.app/films |

| Atributos | Função |
|:---| :---|
| id | Identificador do filme |
| title | Título do filme |
| original_title | Título original do filme, ou seja, em japonês |
| original_title_romanised | Título original do filme, mas em outro estilo |
| image | Imagem do filme |
| movie_banner | Banner do filme|
| description | Descrição do filme |
| director | Nome do diretor do filme |
| producer | Nome do produtor do filme |
| release_date | Data de lançamento do filme |
| running_time | Duração do filme |
| rt_score | Pontuação do filme |
| people | Personagens do  filme |
| species | Espécies do filme |
| locations | Localizações do filme |
| vehicles | Veículos do filme |
| url | URL do filme |


 #### Lista de Endpoints da API:
 - Nota: todos são capazes de pegar um valor único (um único filme, um único personagem, uma única localização e assim por diante) através do id, sendo o "molde:" 'https://ghibliapi.vercel.app/<type>/<id>' (sendo "<type>" colocado por mim mesmo para representar os tipos de endpoints, veículos, pessoas, etc. E "<id>", especificado pela própria API).

| Função | Endpoint |
|:---|:---|
| Pega todos os filmes | https://ghibliapi.vercel.app/films |
| Pega todos os personagens | https://ghibliapi.vercel.app/people |
| Pega todas localizações| https://ghibliapi.vercel.app/locations |
| Pegar todas as espécies | https://ghibliapi.vercel.app/species |
| Pegar todos os veículos | https://ghibliapi.vercel.app/vehicles |


### Métodos da API:
| Método | Função |
|:---|:---|
| GET | Serve para puxarmos os dados da API, criando uma conexão com a mesma e seu conteúdo. |

### Dicionário de Dados (Films):
| Atributos | Função | Tipo de Dado |
|:---| :---| :--- |
| id | Identificador do filme | String | 
| title | Título do filme | String |
| original_title | Título original do filme, ou seja, em japonês | String |
| original_title_romanised | Título original do filme, mas em outro estilo | String |
| image | Imagem do filme | String |
| movie_banner | Banner do filme| String |
| description | Descrição do filme | String |
| director | Nome do diretor do filme | String |
| producer | Nome do produtor do filme | String |
| release_date | Data de lançamento do filme | String |
| running_time | Duração do filme | String |
| rt_score | Pontuação do filme | String |
| url | URL do filme | String |
| people | Personagens do  filme | List | 
| species | Espécies do filme | List |
| locations | Localizações do filme | List |
| vehicles | Veículos do filme | List |
