## Codificação
- Códigos para o projeto inicial da aplicação utilizando-se dos dados da API. Baseado nos protótipos desenvolvidos no Figma.

### Conexão com a API

- Método getFilm(): através de uma URL fixa (a qual, descrita pela própria API, serve para pegar todos os filmes e não um único), faz um get para tentar se conectar e pegar os elementos da API. Se o código for "200", ou seja, positivo para a conexão, fará a decodificação do body do responseData (uma lista que vai servir para manter os dados pegos da API para depois ser decodificado). Logo depois, uma lista "films" mapeia os dados advindos desse responseData, enviando para um método que irá, digamos assim, "organizar" e "limpar" o JSON recebido (esse método está dentro da classe "Film", em outra página dart), depois enviando para a lista. Outras funções desse método são a filtragem de 4 filmes específicos, escolhido por nós, desenvolvedores dessa aplicação, para serem mostrados em um carousel específico, assim, é feita uma procura dos filmes com os mesmos títulos especificados pouco antes em uma lista chamada "FavoriteFilms".
 A filtragem para o filme único após ser pesquisado é feita dentro do próprio TextField, após ser "submitado" o texto escrito pelo usuário, conforme descrito anteriormente nos Widgets.

- Classe Film: A classe filme terá a função específica de pegar todos os filmes enviados pelo getFilm e tira-los do Json recebendo de parâmetro o "Data" (vindo da variável Json que recebe do responsedata), permitindo assim, escolhermos filmes específicos ou todos.

### Widgets Utilizados

| Widget| Função |
|:---|:---|
| Center | Utilizado para a centralização de elementos "filhos" |
| Column | Widget que, além de aceitar vários "filhos", ou seja, é Children. Funciona para alinhar os seus "filhos" verticalmente, em formato de coluna |
| Container | O container podemos exemplificar como uma "Div" no HTML, é um espaço determinado por nós que permite personalizações (se utilizar do BoxDecoration, dentre outros atributos desse widget). É um elemento fixo, ou seja, não é alterado conforme a proporção da tela e aceita um "filho" |
| SizedBox | Como o anterior, pode ser exemplificado como uma "Div", sendo utilizado no projeto para delimitar espaços para os textos e outros elementos.  Aceita somente um "filho |
| Row | O Row faz uma função semelar ao do Column, porém, invés de alinhar verticalmente, alinha horizontalmente. É utilizado no projeto quando se tem a necessidade de deixar algum elemento na horizontal, como no Container com os IconButtons. Aceita diversos "filhos", ou seja, é Children |
| AssetImage | AssetImage é um Widget que, resumidamente, serve para pegar imagens que estejam no projeto localmente. É utilizado para os Backgrounds |
| NetworkImage | Semelhante ao anterior, porém, pega imagens na internet através de uma URL. É utilizado para exibir as imagens dos filmes vindos da API |
| Text | Widget que permite inserirmos um texto na aplicação. No projeto existe duas formas: um Text que é um texto escrito por nós mesmos, e aqueles que são pegos diretamente da API |
| TextField | Similar ao Text, porém, permite que o usuário da aplicação escreva algo e envie. No caso do nosso projeto, o usuário pode escrever os nomes de cada filme (em inglês) e assim, puxar um Card pequeno que apresenta uma descrição, título e produtor do mesmo, isso através de uma variável "InputName" que é utilizada para fazer um "comparativo", digamos assim, procurando na lista "films" um filme de mesmo nome do "InputName". Essa verificação é feita com os caracteres de cada um em minúsculo, conforme a função "tolowercase", para impedir complicações na hora da filtragem. Também está sendo feita uma verificação para caso o usuário escreva incorretamente, para assim, não travar a aplicação |
| IconButton | Esse Widget serve para a criação de um ícone que sirva como botão, ou seja, por exemplo, se eu apertar no ícone de casa dentro da aplicação, eu ativarei um método específico após o clique, que nesse caso, é uma navegação até a página inicial de carregamento |
| GestureDetector | O GestureDetector serve para que possamos verificar o "contato" do usuário com elementos da nossa aplicação. Para exemplificar, utilizaremos o seu uso no nosso projeto: Através de um texto com o link da API, na página de créditos, o usuário poderá ser direcionado ao site da API utilizada através do clique no texto. Em resumo, permite verificarmos o toque do usuário para fazermos determinada ação. Possui outros atributos como o "onDoubleTap", que nesse caso, fará uma ação específica ou não, quando tal elemento for apertado duas vezes. Possui somente um "filho", ou seja, é child. Esse child será o "Widget" que ativará a função quando clicado |
| ListView | Permite criarmos uma lista de Widgets infinitos, nesse caso, cria uma lista de "Cards". O ListView é similar ao Carousel em funcionamento, nós determinamos a quantidade de elementos visuais (no nosso caso, baseado na quantidade de filmes da API) e logo depois, determinamos o tipo de Widget a ser retornado para cada filme existente na lista |
| DotsIndicator| O DotsIndicator vem de um package, ele serve para que possarmos criar um widget de pontos e manipularmos para, por exemplo (baseado em nosso projeto), mude o ponto e a cor o ponto atual conforme o elemento passado do carousel, fazendo uma conexão "visual" do carousel de imagens (que nesse caso, são os filmes favoritos) com o ponto atual |
| CarouselSlider | Widget pego de package que permite criarmos um carousel de imagens, textos, dentre outros elementos. No nosso caso, utilizarmos de dados da própria API, utilizando a lista que recebe esses dados com o MAP, para mapear (semelhante a um index) os elementos que aparecerão em cada "caixa" do carousel |
| LoadingAnimationWidget | Widget vindo de um package que permite criarmos elementos visuais de "Loading". É utilizado para fazer o carregamento na primeira página da aplicação |
| Visibility |  O Visibilty, que aceita somente um "filho" (child), é um Widget que permite, através de um boolean, determinar se tal elemento estará visível ou não |

### Métodos Utilizados 

| Nome | Função|
|:---|:---|
| FROMJSON() | Serve para "abrir o json", convertendo o arquivo json para um objeto que depois é utilizado na aplicação |
| ADICIONARURL() |  Método que recebe de parâmetro uma string. Sua função é abrir a URL com base na string recebida, levando o usuário para o site da API. |
| INICIAR() | Método dentro da página inicial que serve para iniciar a aplicação após passar um determinado tempo, conforme no "Timer(const Duration(...)..." |

### Códigos
 ### Main
```dart
import 'package:flutter/material.dart';
import 'package:formattingapi/home.dart';
import 'dart:async';
import 'package:loading_animation_widget/loading_animation_widget.dart';
import 'methods.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Página Inicial',
      home: const StartPage(title: 'Ghibli App'),
      debugShowCheckedModeBanner: false,
    );
  }
}

class StartPage extends StatefulWidget {
  const StartPage({super.key, required this.title});
  final String title;

  @override
  State<StartPage> createState() => _StartPage();
}

class _StartPage extends State<StartPage> {

  @override
  Widget build(BuildContext context) {
        void iniciar() {
      Navigator.push(context, MaterialPageRoute(builder: (context) => MyHomePage(title: 'Ghibli Wiki',)),
      );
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
               buildText("Ghibli Wiki", fontSize: 36, fontColor: Colors.white, fontWeight: FontWeight.bold),
          LoadingAnimationWidget.hexagonDots(
                color: Colors.blue,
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

 ### home
```dart
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:dots_indicator/dots_indicator.dart';
import 'package:url_launcher/url_launcher.dart';
import 'dart:convert';
import 'package:http/http.dart' as http;

import 'class.dart';
import 'FilmsTable.dart';
import 'Credits.dart';
import 'main.dart';
import 'methods.dart';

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
  State<MyHomePage> createState() => Home();
}

class Home extends State<MyHomePage> {  
  Future<void> AdicionarURL(String url) async {
  final Uri uri = Uri.parse(url);
  launchUrl(uri);
}

  Film? FilteredFilm;
  List<Film> Favoritefilms = [];
  List<Film> films = [];

  List<Person> people = [];

  int currentIndex = 0;

  bool HasImage = true;
  bool Carousel = true;
  bool Search = false;

@override
void initState(){
  super.initState();
  getFilm();
  currentIndex = Favoritefilms.length;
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
      if(FavoriteFilms.isNotEmpty){
      Favoritefilms = films.where((film) => FavoriteFilms.contains(film.title)).toList();
      currentIndex = Favoritefilms.isNotEmpty ? 0 : 1;
      }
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
              child: buildText("Ghibli Wiki", fontSize: 30, fontColor:  Colors.blue, fontWeight: FontWeight.normal),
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
           if (filmFound.title!.isEmpty){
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
                child: buildText("Escolha dos Editores", fontSize: 12, fontWeight: FontWeight.bold, alignment: TextAlign.center, fontStyle: FontStyle.italic, fontColor: Colors.black),
              ),
              DotsIndicator(
              decorator: DotsDecorator(
              size: const Size(5, 5),
              activeColor: Colors.grey,
              activeSize: const Size(5,5),
              color: Colors.black,
              ),
              dotsCount: Favoritefilms.length,
              position: (currentIndex.clamp(0, Favoritefilms.length - 1)).toDouble(), // Garante que não ultrapasse do limite ao delimitar um período (valores) que serão passados para double depois.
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
                  child:
                   buildText(FilteredFilm?.title ?? "No Title", fontSize: 16, fontWeight: FontWeight.bold, fontColor: Colors.white, alignment: TextAlign.center)
                 ),
                SizedBox(
                  width: 200,
                  child: buildText(FilteredFilm?.director ?? 'No Director', fontSize: 16, fontWeight: FontWeight.bold, fontColor: Colors.white, alignment: TextAlign.center)
                 ),
                SizedBox(
                  width: 200,
                  height: 300,
                  child: buildText(FilteredFilm?.description ?? "No Description", fontSize: 14, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify)    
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
              child: buildText("Tabela de filmes", fontSize: 20, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),   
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
                    child: GestureDetector(
                      onTap: (){
                        //AdicionarURL(film.url ?? 'No Url'); 
                      },
                      child: Image.network("${film.image}", fit: BoxFit.fill,),
                    ) 
              ),
              buildText(film.title ?? "No Title", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
              buildText(film.director ?? "No Director", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
              buildText(film.releaseDate ?? "No Date", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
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
            height: 40,
              width: 200,
              child: GestureDetector(
          onTap: (){      
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => CreditsPage()));
                  },
          child: Container(
            alignment: AlignmentDirectional.center,
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(200),
              color: const Color.fromARGB(122, 10, 35, 78)
            ),
            child: buildText("CRÉDITOS À API UTILIZADA", fontSize: 10, fontWeight: FontWeight.bold, fontColor: Colors.blue, alignment: TextAlign.center),
            )
            ),
            )),

            Visibility(
          visible: Carousel,
            child:
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
          ),
                child: Row(
                spacing: 80,
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  IconButton(onPressed: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => MyApp()));
                  }, icon: Icon(Icons.home, color: Colors.white,)),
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

 - ```currentIndex = Favoritefilms.isNotEmpty ? 0 : 1;
```: O ? Faz a função de um if-else, atribuindo o valor da esquerda se for verdadeiro(0). Se for falso, aplica o da direita (1) ao Index utilizado nos "dots" (pontos) da main.

- ```position: (currentIndex.clamp(0, Favoritefilms.length - 1)).toDouble(),
```: Esse trecho está criando um limite para o valor do "position" dos "dots". Esse limite sendo entre 0 e o tamanho dos filmes favoritos (que são 5, porém, o valor limite será 4, já que os elementos de um array começam em 0). 

 ### FilmsTable
```dart
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:dots_indicator/dots_indicator.dart';
import 'package:url_launcher/url_launcher.dart';
import 'dart:convert';
import 'package:http/http.dart' as http;

import 'class.dart';
import 'FilmsTable.dart';
import 'Credits.dart';
import 'main.dart';
import 'methods.dart';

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
  State<MyHomePage> createState() => Home();
}

class Home extends State<MyHomePage> {  
  Future<void> AdicionarURL(String url) async {
  final Uri uri = Uri.parse(url);
  launchUrl(uri);
}

  Film? FilteredFilm;
  List<Film> Favoritefilms = [];
  List<Film> films = [];

  List<Person> people = [];

  int currentIndex = 0;

  bool HasImage = true;
  bool Carousel = true;
  bool Search = false;

@override
void initState(){
  super.initState();
  getFilm();
  currentIndex = Favoritefilms.length;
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
      if(FavoriteFilms.isNotEmpty){
      Favoritefilms = films.where((film) => FavoriteFilms.contains(film.title)).toList();
      currentIndex = Favoritefilms.isNotEmpty ? 0 : 1;
      }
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
              child: buildText("Ghibli Wiki", fontSize: 30, fontColor:  Colors.blue, fontWeight: FontWeight.normal),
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
           if (filmFound.title!.isEmpty){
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
                child: buildText("Escolha dos Editores", fontSize: 12, fontWeight: FontWeight.bold, alignment: TextAlign.center, fontStyle: FontStyle.italic, fontColor: Colors.black),
              ),
              DotsIndicator(
              decorator: DotsDecorator(
              size: const Size(5, 5),
              activeColor: Colors.grey,
              activeSize: const Size(5,5),
              color: Colors.black,
              ),
              dotsCount: Favoritefilms.length,
              position: (currentIndex.clamp(0, Favoritefilms.length - 1)).toDouble(), // Garante que não ultrapasse do limite ao delimitar um período (valores) que serão passados para double depois.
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
                  child:
                   buildText(FilteredFilm?.title ?? "No Title", fontSize: 16, fontWeight: FontWeight.bold, fontColor: Colors.white, alignment: TextAlign.center)
                 ),
                SizedBox(
                  width: 200,
                  child: buildText(FilteredFilm?.director ?? 'No Director', fontSize: 16, fontWeight: FontWeight.bold, fontColor: Colors.white, alignment: TextAlign.center)
                 ),
                SizedBox(
                  width: 200,
                  height: 300,
                  child: buildText(FilteredFilm?.description ?? "No Description", fontSize: 14, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify)    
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
              child: buildText("Tabela de filmes", fontSize: 20, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),   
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
                    child: GestureDetector(
                      onTap: (){
                        //AdicionarURL(film.url ?? 'No Url'); 
                      },
                      child: Image.network("${film.image}", fit: BoxFit.fill,),
                    ) 
              ),
              buildText(film.title ?? "No Title", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
              buildText(film.director ?? "No Director", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
              buildText(film.releaseDate ?? "No Date", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white, alignment: TextAlign.justify),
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
            height: 40,
              width: 200,
              child: GestureDetector(
          onTap: (){      
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => CreditsPage()));
                  },
          child: Container(
            alignment: AlignmentDirectional.center,
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(200),
              color: const Color.fromARGB(122, 10, 35, 78)
            ),
            child: buildText("CRÉDITOS À API UTILIZADA", fontSize: 10, fontWeight: FontWeight.bold, fontColor: Colors.blue, alignment: TextAlign.center),
            )
            ),
            )),

            Visibility(
          visible: Carousel,
            child:
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
          ),
                child: Row(
                spacing: 80,
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  IconButton(onPressed: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => MyApp()));
                  }, icon: Icon(Icons.home, color: Colors.white,)),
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

 ### Credits
```dart

import 'package:flutter/material.dart';
import 'package:formattingapi/home.dart';
import 'package:url_launcher/url_launcher.dart';
import 'methods.dart';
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
  Future<void> AdicionarURL(String url) async {
  final Uri uri = Uri.parse(url);
  launchUrl(uri);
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
            SizedBox(
              height: 46,
            ),
            Container(
              alignment: Alignment.center,
              width: 200,
              height: 60,
              child: buildText("Ghibli Wiki", fontSize: 30, fontColor: Colors.blue)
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
                  buildText("Descrição", fontSize: 15, fontWeight: FontWeight.bold, fontColor: Colors.white, alignment: TextAlign.justify),
                  buildText("API destinada à filmes do Estúdio Ghibli. Dessa forma, possui o título do filme, diretor, ano de lançamento, imagem, personagens, espécies, veículos, dentre muitos outros dados. Pegamos algumas dessas informações para trazer um breve resumo de cada filme dentro dessa API, além de seu título, diretor e descrição, pegamos também as próprias imagens do filme respectivo.", fontSize: 12, fontWeight: FontWeight.normal, fontColor: Colors.white),
                  buildText("Comandos.", fontSize: 15, fontWeight: FontWeight.bold, fontColor: Colors.white),
                  buildText("Para a construção do conteúdo desse aplicativo, foi-se utilizado do GET para pegar dados da API.", fontSize: 15, fontWeight: FontWeight.normal, fontColor: Colors.white),
                ],
              ),
            ),
            SizedBox(
              height: 122,
            ),
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
          ),
          
              child: Row(
                spacing: 80,
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
            Container(
            width: 330,
            height: 50,
            decoration: BoxDecoration(
          ),
                child: Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  IconButton(onPressed: (){
                  Navigator.push(context,
                  MaterialPageRoute(builder: (context) => FilmsPage()));
                  }, icon: Icon(Icons.home, color: const Color.fromARGB(255, 255, 255, 255))),
                ],
              )
              
              )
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

 ### class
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
  String? url;
  List<String>? people;
  List<String>? species;
  List<String>? locations;
  List<String>? vehicles;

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
    this.url,
    this.people,
    this.species,
    this.locations,
    this.vehicles,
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
        url = '';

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
        rtScore = data['rt_score'] as String?, // Abaixo estão alguns atributos que poderão ser utilizados futuramente.
        people = const [],
        species = const [],
        locations = const [],
        vehicles = const [],
        url = data['url'] as String?;
}
```

## MethodsClass
```csharp
import 'package:flutter/material.dart';

Widget buildText(String content,
  {
double fontSize = 10,
Color fontColor = Colors.white,
FontWeight fontWeight = FontWeight.bold,
TextAlign alignment = TextAlign.center,
FontStyle fontStyle = FontStyle.normal,
  }) {
    return Text(
      content,
      textAlign: alignment,
      style: TextStyle(
        fontSize: fontSize,
        color: fontColor,
        fontWeight: fontWeight,
        fontStyle: fontStyle,
      ),
    );
  }
```
 - Foi criado um construtor para os textos da página, para assim, otimizar e organizar melhor o código. Ele possui atributos previamente definidos que serão aplicados caso não seja passada outra definição ao mesmo.

## Vídeo do Protótipo Funcional em Dart:

https://github.com/user-attachments/assets/ebde11fd-4cfd-410d-935e-dca9e3cdbe61