# Codificação

 ### Main
```dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:dots_indicator/dots_indicator.dart';
import 'package:ghibliapi/films_table.dart';
import 'package:ghibliapi/persons.dart';
import 'firstpage.dart';
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'filmsclass.dart';
import 'Credits.dart';

void main() {
  runApp(const FilmsPage());
}

class FilmsPage extends StatelessWidget {
  const FilmsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Filmes',
      home: const MyHomePage(title: 'Ghibli Wiki'),
      debugShowCheckedModeBanner: false,
    );
  }
}


class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {  
  Film? FilteredFilm;
  List<Film> Favoritefilms = [];
  List<Film> films = [];

  List<Person> people = [];
//  List<Person> FindPersonFilm = [];

  int currentIndex = 0;

  bool HasImage = true;
  bool Carousel = true;
  bool Search = false;

@override
void initState(){
  super.initState();
  getFilm();
}
Future<void> getFilm() async{
  List url = [
  'https://ghibliapi.vercel.app/films',
  'https://ghibliapi.vercel.app/people',
  ];

  var filmsResponse = await http.get(Uri.parse(url[0]));
  var peopleResponse = await http.get(Uri.parse(url[1]));

  if (filmsResponse.statusCode == 200 && peopleResponse.statusCode == 200){
    final List<dynamic> FilmResponseData = jsonDecode(filmsResponse.body);
    final List<dynamic> PeopleResponseData = jsonDecode(peopleResponse.body);
    
    setState((){
  films = FilmResponseData.map((json) => Film.fromJson(json)).toList();
  people = PeopleResponseData.map((json) => Person.fromJson(json)).toList();
      List<String> FavoriteFilms = [
      'Ponyo',
      'Howl\'s Moving Castle',
      'The Wind Rises',
      'Spirited Away',
    ];

    setState(() {
      Favoritefilms = films.where((film) => FavoriteFilms.contains(film.title)).toList();
    });
    });
    }  
     }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          image: DecorationImage(image: AssetImage("Films_Background.png"),
          opacity: 1,
          ),
        ),
        child: Center(
         child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children:[

            Container(
              alignment: Alignment.center,
              width: 200,
              height: 60,
              child: Text(
                "Ghibli Wiki",
              style: TextStyle(
                fontSize: 30,
                color:  Colors.blue,
              ),
              ),
            ),
          
          Container(
            width: 300,
            decoration: BoxDecoration(
            color: Colors.white,
            borderRadius: BorderRadius.circular(30)
          ),

          child: TextField(
  onSubmitted: (String inputName) async {
    var filmFound = films.firstWhere(
    (film) => (film.title ?? '').toLowerCase() == inputName.toLowerCase(),
    );
    
 if (filmFound == ''){
     Carousel = true;
     Search = false;
     filmFound = films.first;
}
 else{
  setState((){
   FilteredFilm = filmFound;
   Carousel = false;
   Search = true;
 }
  );
}
},
            textAlign: TextAlign.left,
            decoration: InputDecoration(
              border: InputBorder.none,
              icon: Icon(Icons.zoom_in, color: Colors.black,),
              hintText: "buscar",
              hintStyle: TextStyle(
              color: Colors.grey,
              ),
            ),
          ),
          ),

          SizedBox(
            height: 10,
          ),
Visibility(
  visible: Carousel,
  child:
          Container(
            width: 300,
            height: 200,
            decoration: BoxDecoration(
              image: DecorationImage(image: AssetImage("Favorites_Background.png"), fit: BoxFit.fill)
            ),
            child: Row(
            children: [
            Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
              SizedBox(
                width: 80,
                height: 50,
                child: Text("Escolha dos Editores",
              style: TextStyle(
                fontWeight: FontWeight.bold,
                fontStyle: FontStyle.italic,
                fontSize: 12,
              ),
              textAlign: TextAlign.center,
              ),
              ),
              DotsIndicator(
              decorator: DotsDecorator(
              size: const Size(5, 5),
              activeColor: Colors.grey,
              activeSize: const Size(5,5),
              color: Colors.black,
              ),
              dotsCount: Favoritefilms.length,
              position: currentIndex.toDouble(),
            ),
            ],
            ),

            Container(
              width: 215,
              height: 220,
              child: CarouselSlider(
            options: CarouselOptions(
            viewportFraction: 1,
            enlargeCenterPage: true,
            enableInfiniteScroll: true,
            autoPlay: true,
            onPageChanged:(index, reason) => 
            setState((){
               currentIndex = index;
              }),
            
            
          ),
              items: Favoritefilms.map((favoritefilm) => Container( 
              decoration: BoxDecoration(
              image: DecorationImage(
              image: NetworkImage("${favoritefilm.image}"),
              fit: BoxFit.fill,
              )
              ),
            )
            ).toList(),
               ),	
            )
          
            ],
            )
          ),
          ),
          Visibility(
            visible: Search,
            child: Container(
              decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(20),
              image: DecorationImage(image: NetworkImage(FilteredFilm?.image ?? 'No Image'), opacity: 0.3, fit: BoxFit.fill)
              ),
              height: 500,
              width: 300,
            child: Column(
              children: [
                Row(children: [  
                IconButton(onPressed: (){
                      setState(() {
                        Carousel = true;
                        Search = false;
                        });

                },  
                 icon: Icon(Icons.arrow_back, color: const Color.fromARGB(255, 255, 255, 255),) ),],),
              
                 SizedBox(
                  width: 100,
                  child: Text(FilteredFilm?.title ?? "No Title",
                  textAlign: TextAlign.center, 
                  style: TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.bold,
                    fontSize: 16
                  ),
                  ),
                 ),
                SizedBox(
                  width: 200,
                  child: Text(FilteredFilm?.director ?? 'No Director',
                    textAlign: TextAlign.center, 
                    style: TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.bold,
                    fontSize: 16
                  ),),
                 ),
                SizedBox(
                  width: 200,
                  height: 300,
                  child: Text(FilteredFilm?.description ?? "No Description",
                  textAlign: TextAlign.justify,
                   style: TextStyle(
                    color: Colors.white,
                    fontSize: 14
                  ),),
                 ),
             

                
             
              ],
            ),
          ), ),
        

Visibility(
  visible: Carousel,
  child: Container(
          width: 300,
          height: 50,
          child: Row(
          children: [
            GestureDetector(
              child: Text("Tabela de filmes",
            style: TextStyle(
              fontSize: 20,
              color: Colors.white,
            )),
           
              onTap: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => FilmsTable(AllFilms: films)));
                  },
            ),
            Icon(Icons.arrow_circle_right, color: Colors.white, size: 20),
          ],
          ),
        ),),
      
        Visibility(
          visible: Carousel,
          child: Container(
            width: 302,
            height: 260,
          child: SizedBox(
            width: 300,
            height: 200,
            child: CarouselSlider(
            options: CarouselOptions(
            enlargeFactor: 0,
            viewportFraction: 0.6,
            enlargeCenterPage: true,
            enableInfiniteScroll: true,
            autoPlay: true,
          ),
              items: films.map((film) => 
              Column(
                children: [
                  Container(
                    width: 240,
                    height: 180,
                    child: Image.network("${film.image}", fit: BoxFit.fill,),
              ),
                  Text(film.title ?? 'No Title', 
                  style: TextStyle(
                    color: Colors.white),
                  ),
                  Text(film.director ?? "No Director",
                  style: TextStyle(
                    color: Colors.white),
                  ),
                  Text(film.releaseDate ?? "No Date", 
                  style: TextStyle(
                    color: Colors.white),
                  ),
                

               ],                
              ),
            ).toList(),
               ),
            ),
            ),
        ),
        
        Visibility(
          visible: Carousel,
          child: SizedBox(
              width: 300,
              child: GestureDetector(
          onTap: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => CreditsPage()));
                  },
          child: Text(
            "CRÉDITOS À API UTILIZADA",
             textAlign: TextAlign.center,
             style: TextStyle(
              fontWeight: FontWeight.bold,
              color: Colors.blue,
              fontSize: 10,
             ),),
            ),
            )),
            SizedBox(
              height: 36
            ),
            Visibility(
          visible: Carousel,
            child:
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
            color: Colors.white,
          ),
                child: Row(
                spacing: 80,
                mainAxisAlignment: MainAxisAlignment.center,
                children: [

                  IconButton(onPressed: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => StartPage()));
                  }, icon: Icon(Icons.home, color: Colors.black)),
                ],
              )
              
              )
              ) 
          ],
        
          
        ),
      ),
      ) 
    );
  }
}
```

 ### FirstPage
```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'main.dart';
import 'package:loading_animation_widget/loading_animation_widget.dart';

class StartPage extends StatelessWidget {
  const StartPage({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Página Inicial',
      home: const HomeStartPage(title: 'Ghibli App'),
      debugShowCheckedModeBanner: false,
    );
  }
}

class HomeStartPage extends StatefulWidget {
  const HomeStartPage({super.key, required this.title});
  final String title;

  @override
  State<HomeStartPage> createState() => _HomeStartPageState();
}

class _HomeStartPageState extends State<HomeStartPage> {
  @override
  Widget build(BuildContext context) {
        void iniciar() {
      Navigator.push(context, MaterialPageRoute(builder: (context) => MyHomePage(title: '',)));
    }
        Timer(const Duration(seconds: 15), iniciar);
    return Scaffold(
      body: Center(
        child: 
      Container(
        width: 300,
        decoration: const BoxDecoration(
          image: DecorationImage(
            image: AssetImage("Start_Background.png"),
            fit: BoxFit.cover,
          ),
        ),
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Text(
                "Ghibli Wiki",
                style: TextStyle(
                  fontSize: 36,
                  color: Colors.white,
                  fontWeight: FontWeight.bold,
                ),
              ),
          LoadingAnimationWidget.hexagonDots(
                color: const Color.fromARGB(255, 2, 26, 82),
                size: 50,
          )
            ],
          ),
        ),
      ),
      )
    );
  }
}
```

 ### Films_Table
```dart
import 'package:flutter/material.dart';
import 'filmsclass.dart';

class FilmsTable extends StatefulWidget {
  final List<Film> AllFilms;
  
  const FilmsTable({super.key, required  this.AllFilms});

  @override
  State<FilmsTable> createState() => _FilmsTableState();
}

class _FilmsTableState extends State<FilmsTable> {



  @override
  
  void initState() {
    super.initState();
    ();
  }



  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color.fromRGBO(10, 18, 60, 1),
      appBar: AppBar(
        title: const Text('Tabela de Filmes Ghibli', style: TextStyle(
          color: Colors.white,
          fontWeight: FontWeight.bold,
        ),
        ),
        backgroundColor: const Color.fromARGB(255, 4, 8, 59),
      ),
      body: ListView.builder(
        itemCount: widget.AllFilms.length,
        itemBuilder: (context, index) {
          final film = widget.AllFilms[index];
          return Card(
            margin: const EdgeInsets.symmetric(vertical: 8, horizontal: 16),
            child: ListTile(
              tileColor: const Color.fromARGB(255, 4, 8, 59),
              title: Text(
                film.title ?? 'Sem título',
                style: const TextStyle(
                    fontWeight: FontWeight.bold, color: Colors.white),
              ),
              subtitle: Text(
                film.description ?? 'Sem descrição',
                style: const TextStyle(color: Colors.white),
              ),
              trailing: Text(
                film.director ?? 'Sem diretor',
                style: const TextStyle(
                    fontStyle: FontStyle.italic, color: Colors.white),
              ),
              leading: Image.network(
                film.image ?? '',
                width: 100,
                height: 100,
                fit: BoxFit.cover,
              ),
            ),
          );
        },
      ),
    );
  }
}
```

 ### Persons
```dart
import 'package:flutter/material.dart';
import 'filmsclass.dart';

class Persons extends StatefulWidget {
  final List<Film> AllFilms;
  
  const Persons({super.key, required  this.AllFilms});

  @override
  State<Persons> createState() => _FilmsTableState();
}

class _FilmsTableState extends State<Persons> {



  @override
  
  void initState() {
    super.initState();
    ();
  }



  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color.fromRGBO(10, 18, 60, 1),
      appBar: AppBar(
        title: const Text('Tabela de Filmes Ghibli', style: TextStyle(
          color: Colors.white,
          fontWeight: FontWeight.bold,
        ),
        ),
        backgroundColor: const Color.fromARGB(255, 4, 8, 59),
      ),
      body: ListView.builder(
        itemCount: widget.AllFilms.length,
        itemBuilder: (context, index) {
          final film = widget.AllFilms[index];
          return Card(
            margin: const EdgeInsets.symmetric(vertical: 8, horizontal: 16),
            child: ListTile(
              tileColor: const Color.fromARGB(255, 4, 8, 59),
              title: Text(
                film.title ?? 'Sem título',
                style: const TextStyle(
                    fontWeight: FontWeight.bold, color: Colors.white),
              ),
              subtitle: Text(
                film.description ?? 'Sem descrição',
                style: const TextStyle(color: Colors.white),
              ),
              trailing: Text(
                film.director ?? 'Sem diretor',
                style: const TextStyle(
                    fontStyle: FontStyle.italic, color: Colors.white),
              ),
              leading: Image.network(
                film.image ?? '',
                width: 100,
                height: 100,
                fit: BoxFit.cover,
              ),
            ),
          );
        },
      ),
    );
  }
}
```

 ### Credits
```dart
import 'package:flutter/material.dart';
import 'firstpage.dart';
import 'package:url_launcher/url_launcher.dart';

void main() {
  runApp(const CreditsPage());
}

class CreditsPage extends StatelessWidget {
  const CreditsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Filmes',
      home: const MyHomePage(title: 'Ghibli Wiki'),
      debugShowCheckedModeBanner: false,
    );
  }
}


class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {  
  @override
  Future<void> AdicionarURL(String url) async {
  final Uri uri = Uri.parse(url);
  launchUrl(uri);
}

  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          image: DecorationImage(image: AssetImage("Films_Background.png"),

          opacity: 1,
          ),
        ),
        child: Center(
         child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children:[
            SizedBox(
              height: 46,
            ),
            Container(
              alignment: Alignment.center,
              width: 200,
              height: 60,
              child: Text(
                "Ghibli Wiki",
              style: TextStyle(
                fontSize: 30,
                color:  Colors.blue,
              ),
              ),
            ),
            SizedBox(
              height: 50,
            ),
            Container(
              decoration: BoxDecoration(
                borderRadius: BorderRadius.circular(20),
                color: const Color.fromARGB(255, 7, 33, 78),
              ),
              height: 400,
              width: 300,
              child: Column(
                mainAxisAlignment: MainAxisAlignment.start,
                children: [
                  SizedBox(
              height: 50,
            ),
                  Text("API UTILIZADA:", style: TextStyle(
                    fontSize: 15,
                    fontWeight: FontWeight.bold,
                    color: Colors.white
                  ),),
                  GestureDetector(
                    onTap:() {
                    AdicionarURL("https://ghibliapi.vercel.app/#section/Studio-Ghibli-API");
                    },
                    child: Text("https://ghibliapi.vercel.app/#section/Studio-Ghibli-API", textAlign: TextAlign.center, style: TextStyle(
                    fontSize: 12,
                    fontWeight: FontWeight.bold,
                    color: const Color.fromARGB(255, 0, 195, 255)
                    ),),
                  ),
                    Text("Descrição:", style: TextStyle(
                    fontSize: 15,
                    fontWeight: FontWeight.bold,
                    color: Colors.white
                  ),),

                    Text("API destinada à filmes do Estúdio Ghibli. Dessa forma, possui o título do filme, diretor, ano de lançamento, imagem, personagens, espécies, veículos, dentre muitos outros dados. Pegamos algumas dessas informações para trazer um breve resumo de cada filme dentro dessa API, além de seu título, diretor e descrição, pegamos também as próprias imagens do filme respectivo.",  textAlign: TextAlign.justify, style: TextStyle(
                    fontSize: 12,
                    color: Colors.white
                  ),),


                    Text("Comandos:", style: TextStyle(
                    fontSize: 15,
                    fontWeight: FontWeight.bold,
                    color: Colors.white
                  ),),
              
                    Text("Para a construção do conteúdo desse aplicativo, foi-se utilizado do GET para pegar dados da API.", textAlign: TextAlign.justify, style: TextStyle(
                    fontSize: 12,
                    color: Colors.white
                  ),),


                ],
              ),
            ),
            SizedBox(
              height: 100,
            ),
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
            color: Colors.white,
          ),
          
              child: Row(
                spacing: 80,
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  IconButton(onPressed: null, icon: Icon(Icons.notifications, color: Colors.black)),

                  IconButton(onPressed: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => StartPage()));
                  }, icon: Icon(Icons.home, color: Colors.black)),

                  IconButton(onPressed: null, icon: Icon(Icons.person, color: Colors.black)),
                ],
              )
              
              )  
          
        
          ]
         ),
      ),
      )
      
      

    );
  }
}
```

 ### FilmsClass
```dart

class Film {
  String? id;
  String? title;
  String? originalTitle;
  String? image;
  String? originalTitleRomanised;
  String? description;
  String? director;
  String? producer;
  String? releaseDate;
  String? runningTime;
  String? rtScore;
  List<String>? people;
  List<String>? species;
  List<String>? locations;
  List<String>? vehicles;
  String? url;

  Film({
    this.id,
    this.title,
    this.originalTitle,
    this.image,
    this.originalTitleRomanised,
    this.description,
    this.director,
    this.producer,
    this.releaseDate,
    this.runningTime,
    this.rtScore,
    this.people,
    this.species,
    this.locations,
    this.vehicles,
    this.url,
  });

  /// Construtor para inicialização padrão (vazio)
  Film.empty()
      : id = '',
        title = '',
        originalTitle = '',
        originalTitleRomanised = '',
        description = '',
        director = '',
        producer = '',
        releaseDate = '',
        runningTime = '',
        rtScore = '',
        image = '',
        people = const [],
        species = const [],
        locations = const [],
        vehicles = const [],
        url = '';

  /// Construtor resumido (para mostrar apenas o título)
  Film.fromJsonResumido(Map<String, dynamic> data)
      : title = (data['title'] as String?) ?? '';

  /// Construtor completo — converte um JSON em um objeto Film
  Film.fromJson(Map<String, dynamic> data)
      : id = data['id'] as String?,
        title = data['title'] as String?,
        originalTitle = data['original_title'] as String?,
        originalTitleRomanised = data['original_title_romanised'] as String?,
        image = data['image'] as String?,
        description = data['description'] as String?,
        director = data['director'] as String?,
        producer = data['producer'] as String?,
        releaseDate = data['release_date'] as String?,
        runningTime = data['running_time'] as String?,
        rtScore = data['rt_score'] as String?,
        people = (data['people'] is List)
            ? List<String>.from(data['people'])
            : <String>[],
        species = (data['species'] is List)
            ? List<String>.from(data['species'])
            : <String>[],
        locations = (data['locations'] is List)
            ? List<String>.from(data['locations'])
            : <String>[],
        vehicles = (data['vehicles'] is List)
            ? List<String>.from(data['vehicles'])
            : <String>[],
        url = data['url'] as String?;
}
```

## Widgets Utilizados:

 - Card: Widget para a estilização de uma determinada área como se fosse um cartão.

 - Center: Widget que centraliza o elemento"filho", ou seja, deixa esse elemento no centro da tela verticalmente e horizontalmente.

 - Column: Widget que, além de aceitar vários "filhos", ou seja, é Children. Funciona para alinhar os seus "filhos" verticalmente, em formato de coluna.

 - Container: O container podemos exemplificar como uma "Div" no HTML, é um espaço determinado por nós que permite personalizações (se utilizar do BoxDecoration, dentre outros atributos desse widget). É um elemento fixo, ou seja, não é alterado conforme a proporção da tela e aceita um "filho".

 - SizedBox: Como o anterior, pode ser exemplificado como uma "Div", sendo utilizado no projeto para delimitar espaços para os textos e outros elementos.  Aceita somente um "filho".

 - Row:  O Row faz uma função semelar ao do Column, porém, invés de alinhar verticalmente, alinha horizontalmente. É utilizado no projeto quando se tem a necessidade de deixar algum elemento na horizontal, como no Container com os IconButtons. Aceita diversos "filhos", ou seja, é Children.
 
 - AssetImage: AssetImage é um Widget que, resumidamente, serve para pegar imagens que estejam no projeto localmente. É utilizado para os Backgrounds.

 - NetWorkImage: Semelhante ao anterior, porém, pega imagens na internet através de uma URL. É utilizado para exibir as imagens dos filmes vindos da API.

 - Text: Widget que permite inserirmos um texto na aplicação. No projeto existe duas formas: um Text que é um texto escrito por nós mesmos, e aqueles que são pegos diretamente da API.

 - TextField: Similar ao Text, porém, permite que o usuário da aplicação escreva algo e envie. No caso do nosso projeto, o usuário pode escrever os nomes de cada filme (em inglês) e assim, puxar um Card pequeno que apresenta uma descrição, título e produtor do mesmo, isso através de uma variável "InputName" que é utilizada para fazer um "comparativo", digamos assim, procurando na lista "films" um filme de mesmo nome do "InputName". Essa verificação é feita com os caracteres de cada um em minúsculo, conforme a função "tolowercase", para impedir complicações na hora da filtragem. Também está sendo feita uma verificação para caso o usuário escreva incorretamente, para assim, não travar a aplicação.
 
 - IconButton: Esse Widget serve para a criação de um ícone que sirva como botão, ou seja, por exemplo, se eu apertar no ícone de casa dentro da aplicação, eu ativarei um método específico após o clique, que nesse caso, é uma navegação até a página inicial de carregamento.

 - GestureDetector: O GestureDetector serve para que possamos verificar o "contato" do usuário com elementos da nossa aplicação. Para exemplificar, utilizaremos o seu uso no nosso projeto: Através de um texto com o link da API, na página de créditos, o usuário poderá ser direcionado ao site da API utilizada através do clique no texto. Em resumo, permite verificarmos o toque do usuário para fazermos determinada ação. Possui outros atributos como o "onDoubleTap", que nesse caso, fará uma ação específica ou não, quando tal elemento for apertado duas vezes. Possui somente um "filho", ou seja, é child. Esse child será o "Widget" que ativará a função quando clicado.
 
 - ListView: Permite criarmos uma lista de Widgets infinitos, nesse caso, cria uma lista de "Cards". O ListView é similar ao Carousel em funcionamento, nós determinamos a quantidade de elementos visuais (no nosso caso, baseado na quantidade de filmes da API) e logo depois, determinamos o tipo de Widget a ser retornado para cada filme existente na lista.

 - DotsIndicator: O DotsIndicator vem de um package, ele serve para que possarmos criar um widget de pontos e manipularmos para, por exemplo (baseado em nosso projeto), mude o ponto e a cor o ponto atual conforme o elemento passado do carousel, fazendo uma conexão "visual" do carousel de imagens (que nesse caso, são os filmes favoritos) com o ponto atual.

 - CarouselSlider: Widget pego de package que permite criarmos um carousel de imagens, textos, dentre outros elementos. No nosso caso, utilizarmos de dados da própria API, utilizando a lista que recebe esses dados com o MAP, para mapear (semelhante a um index) os elementos que aparecerão em cada "caixa" do carousel.

 - LoadingAnimationWidget: Widget vindo de um package que permite criarmos elementos visuais de "Loading". É utilizado para fazer o carregamento na primeira página da aplicação.

- Visibily: O Visibilty, que aceita somente um "filho" (child), é um Widget que permite, através de um boolean, determinar se tal elemento estará visível ou não.


## Conexão com a API e Uso de Dados:

- Método getFilm(): através de uma URL fixa (a qual, descrita pela própria API, serve para pegar todos os filmes e não um único), faz um get para tentar se conectar e pegar os elementos da API. Se o código for "200", ou seja, positivo para a conexão, fará a decodificação do body do responseData (uma lista que vai servir para manter os dados pegos da API para depois ser decodificado). Logo depois, uma lista "films" mapeia os dados advindos desse responseData, enviando para um método que irá, digamos assim, "organizar" e "limpar" o JSON recebido (esse método está dentro da classe "Film", em outra página dart), depois enviando para a lista. Outras funções desse método são a filtragem de 4 filmes específicos, escolhido por nós, desenvolvedores dessa aplicação, para serem mostrados em um carousel específico, assim, é feita uma procura dos filmes com os mesmos títulos especificados pouco antes em uma lista chamada "FavoriteFilms".
 A filtragem para o filme único após ser pesquisado é feita dentro do próprio TextField, após ser "submitado" o texto escrito pelo usuário, conforme descrito anteriormente nos Widgets.

- Classe Film: A classe filme terá a função específica de pegar todos os filmes enviados pelo getFilm e tira-los do Json recebendo de parâmetro o "Data" (vindo da variável Json que recebe do responsedata), permitindo assim, escolhermos filmes específicos ou todos.