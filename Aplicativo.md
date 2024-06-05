# Códigos utilizados

## main.dart

```Dart 


import 'package:flutter/material.dart'; 
// Importa o pacote Flutter Material para uso de widgets e recursos visuais
import 'historia.dart'; 
// Importa o arquivo "historia.dart" que contém a página de História
import 'jogabilidade.dart'; 
// Importa o arquivo "jogabilidade.dart" que contém a página de Jogabilidade
import 'novidades.dart'; 
// Importa o arquivo "novidades.dart" que contém a página de Novidades

void main() {
  runApp(MyApp()); 
  // Inicia a aplicação Flutter chamando o widget MyApp
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: MyHomePage(), 
      // Define a página inicial como MyHomePage
    );
  }
}

class MyHomePage extends StatefulWidget { 
  // Define a classe MyHomePage como um StatefulWidget
  @override
  _MyHomePageState createState() => _MyHomePageState(); 
  // Cria o estado da página inicial
}

class _MyHomePageState extends State<MyHomePage> { 
  // Define o estado da página inicial como uma classe privada
  int _selectedIndex = 0; 
  // Índice da página selecionada

  final List<Widget> _pages = [ 
    // Lista de páginas disponíveis
    HistoriaPage(), 
    // Página de História
    JogabilidadePage(), 
    // Página de Jogabilidade
    NovidadesPage(), 
    // Página de Novidades
  ];

  void _onItemTapped(int index) { 
    // Função para lidar com o toque nos itens da barra de navegação
    setState(() { 
      // Atualiza o estado da página
      _selectedIndex = index; 
      // Define o índice da página selecionada como o índice tocado
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold( 
      // Scaffold para estrutura básica do aplicativo
      body: Stack( 
        // Empilha widgets um sobre o outro
        children: [
          // Imagem de fundo
          Container(
            decoration: BoxDecoration(
              image: DecorationImage(
                image: AssetImage('img/fundo_asteroids.png'), 
                // Define a imagem de fundo
                fit: BoxFit.cover, 
                // Ajusta a imagem para cobrir toda a área
              ),
            ),
          ),
          // Página atual
          _pages[_selectedIndex], 
          // Exibe a página atual com base no índice selecionado
        ],
      ),
      bottomNavigationBar: BottomNavigationBar( 
        // Barra de navegação inferior
        items: const <BottomNavigationBarItem>[ 
          // Itens da barra de navegação
          BottomNavigationBarItem(
            icon: Icon(Icons.home), 
            // Ícone de Home
            label: '', 
            // Rótulo vazio para o ícone
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.history), 
            // Ícone de História
            label: '', 
            // Rótulo vazio para o ícone
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.info), 
            // Ícone de Informações
            label: '', 
            // Rótulo vazio para o ícone
          ),
        ],
        currentIndex: _selectedIndex, 
        // Índice da página atualmente selecionada
        onTap: _onItemTapped, 
        // Função chamada ao tocar em um item da barra de navegação
        backgroundColor: Colors.black, 
        // Cor de fundo da barra de navegação
        selectedIconTheme: IconThemeData(color: Colors.grey), 
        // Estilo do ícone selecionado
        unselectedIconTheme: IconThemeData(color: Color.fromARGB(255, 73, 73, 73)), 
        // Estilo do ícone não selecionado
      ),
    );
  }
 }
```

## historia.dart


``` Dart
import 'package:flutter/material.dart'; 
// Importa o pacote Flutter Material para uso de widgets e recursos visuais
class HistoriaPage extends StatelessWidget { 
  // Define a classe HistoriaPage como um StatelessWidget
  @override
  Widget build(BuildContext context) { 
    // Método responsável por construir o widget
    return Stack(
      // Usa um Stack para sobrepor widgets
      children: [
        Image.asset(
          // Widget de imagem com recurso local
          'img/fundo.png',
          // Caminho da imagem de fundo
          fit: BoxFit.cover, 
          // Ajusta a imagem para cobrir todo o espaço disponível
          height: double.infinity,
          // Define a altura da imagem para ocupar toda a tela
          width: double.infinity,
          // Define a largura da imagem para ocupar toda a tela
        ),
        Center(
          // Centraliza o conteúdo do container
          child: Column( 
            // Coluna de widgets
            mainAxisAlignment: MainAxisAlignment.center, 
            // Alinha os widgets verticalmente ao centro
            children: [ 
              // Lista de widgets filhos da coluna
              Text( 
                // Widget de texto
                'História', 
                // Conteúdo do texto
                style: TextStyle( 
                  // Estilo do texto
                  fontSize: 30, 
                  // Tamanho da fonte
                  fontWeight: FontWeight.bold,
                  // Peso da fonte (negrito)
                  color: Colors.white,
                  // Cor do texto
                ),
              ),
              SizedBox(height: 20), 
              // Espaçamento vertical
              Image.network( 
                // Widget de imagem com URL da imagem
                'img/historia.jpg', 
                // URL da imagem
                height: 400, 
                // Altura da imagem
                width: 300, 
                // Largura da imagem
              ),
              SizedBox(height: 20), 
              // Espaçamento vertical
              Padding( 
                // Widget de preenchimento para espaçamento lateral
                padding: EdgeInsets.symmetric(horizontal: 50),
                // Preenchimento horizontal
                child: Text( 
                  // Widget de texto com preenchimento lateral
                  'Asteroids foi lançando pela Atari em 1979 e produzido por Lyle Rains e Ed Logg. Fruto da época de ouro do “Vale do Silício” na Califórnia, Estados Unidos, o jogo foi criado para a plataforma mais sofisticada da época, o famoso Atari 2600. O jogo Asteroids empregava gráficos vetoriais, resultando em mira e controles fluidos, ao contrário dos gráficos rasterizados que frequentemente apresentavam problemas de estabilidade. Seu visual simples, ausente de cores vibrantes ou padrões elaborados, e a falta de trilha sonora foram compensados pela jogabilidade viciante.',
                  // Conteúdo do texto
                  style: TextStyle( 
                    // Estilo do texto
                    fontSize: 14, // Tamanho da fonte
                    color: Colors.white, 
                    // Cor do texto
                  ),
                  textAlign: TextAlign.left, 
                  // Alinhamento do texto (Alinhamento à esquerda)
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }
}

```

## jogabilidade.dart
```Dart
import 'package:flutter/material.dart'; 
// Importa o pacote Flutter Material para uso de widgets e recursos visuais

class JogabilidadePage extends StatelessWidget { 
  // Define a classe JogabilidadePage como um StatelessWidget
  @override
  Widget build(BuildContext context) { 
    // Método responsável por construir o widget
    return Stack(
      // Usa um Stack para sobrepor widgets
      children: [
        Image.asset(
          // Widget de imagem com recurso local
          'img/fundo.png',
          // Caminho da imagem de fundo
          fit: BoxFit.cover, 
          // Ajusta a imagem para cobrir todo o espaço disponível
          height: double.infinity,
          // Define a altura da imagem para ocupar toda a tela
          width: double.infinity,
          // Define a largura da imagem para ocupar toda a tela
        ),
        Center(
          // Centraliza o conteúdo do container
          child: Column( 
            // Coluna de widgets
            mainAxisAlignment: MainAxisAlignment.center, 
            // Alinha os widgets verticalmente ao centro
            children: [ 
              // Lista de widgets filhos da coluna
              Text( 
                // Widget de texto
                'Jogabilidade', 
                // Conteúdo do texto
                style: TextStyle( 
                  // Estilo do texto
                  fontSize: 30, 
                  // Tamanho da fonte
                  fontWeight: FontWeight.bold, 
                  // Peso da fonte (negrito)
                  color: Colors.white,
                  // Cor do texto
                ),
              ),
              SizedBox(height: 5), 
              // Espaçamento vertical
              Image.network( 
                // Widget de imagem com URL da imagem
                'img/jogabilidade.jpg',
                // URL da imagem
                height: 400, 
                // Altura da imagem
                width: 300, 
                // Largura da imagem
              ),
              SizedBox(height: 0), 
              // Espaçamento vertical
              Padding( 
                // Widget de preenchimento para espaçamento lateral
                padding: EdgeInsets.symmetric(horizontal: 50),
                // Preenchimento horizontal
                child: Text( 
                  // Widget de texto com preenchimento lateral
                  'O objetivo do jogo é acumular pontos ao destruir os asteróides que surgem evitando a colisão da nave com os mesmos. Ao colidir com um asteróide a nave é destruída e uma vida perdida. O jogo deve então esperar que uma tecla seja pressionada para que a nave reapareça na posição inicial. Os asteróides são destruídos pelos tiros da nave. Asteróides maiores ao serem destruídos geram Asteróides menores. A movimentação da nave é feita com base em inércia. O jogador modifica a orientação da nave e ao pressionar uma dada tecla uma aceleração é feita sobre a orientação atual.', 
                  // Conteúdo do texto
                  style: TextStyle( 
                    // Estilo do texto
                    fontSize: 14, 
                    // Tamanho da fonte
                    color: Colors.white,
                    // Cor do texto
                  ),
                  textAlign: TextAlign.left, 
                  // Alinhamento do texto (Alinhamento esquerda)
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }
}

```

## novidades.dart

```Dart
import 'package:flutter/material.dart'; 
// Importa o pacote Flutter Material para uso de widgets e recursos visuais

class NovidadesPage extends StatelessWidget { 
  // Define a classe NovidadesPage como um StatelessWidget
  @override
  Widget build(BuildContext context) { 
    // Método responsável por construir o widget
    return Stack(
      // Usa um Stack para sobrepor widgets
      children: [
        Image.asset(
          // Widget de imagem com recurso local
          'img/fundo.png',
          // Caminho da imagem de fundo
          fit: BoxFit.cover, 
          // Ajusta a imagem para cobrir todo o espaço disponível
          height: double.infinity,
          // Define a altura da imagem para ocupar toda a tela
          width: double.infinity,
          // Define a largura da imagem para ocupar toda a tela
        ),
        Center(
          // Centraliza o conteúdo do container
          child: Column( 
            // Coluna de widgets
            mainAxisAlignment: MainAxisAlignment.center, 
            // Alinha os widgets verticalmente ao centro
            children: [ 
              // Lista de widgets filhos da coluna
              Text( 
                // Widget de texto
                'Novidades', 
                // Conteúdo do texto
                style: TextStyle( 
                  // Estilo do texto
                  fontSize: 30, 
                  // Tamanho da fonte
                  fontWeight: FontWeight.bold, 
                  // Peso da fonte (negrito)
                  color: Colors.white, 
                  // Cor do texto
                ),
              ),
              SizedBox(height: 5), 
              // Espaçamento vertical
              Image.network( 
                // Widget de imagem com URL da imagem
                'img/novidades.jpg', 
                // URL da imagem
                height: 400, 
                // Altura da imagem
                width: 300, 
                // Largura da imagem
              ),
              SizedBox(height: 5), 
              // Espaçamento vertical
              Padding( 
                // Widget de preenchimento para espaçamento lateral
                padding: EdgeInsets.symmetric(horizontal: 50), 
                // Preenchimento horizontal
                child: Text( 
                  // Widget de texto com preenchimento lateral
                  'Asteroids, o clássico game de Atari lançado em 1979, ganhará uma nova versão chamada Asteroids: Outpost. Agora, o jogo será em mundo aberto, terá um multiplayer e será exclusivo para PC.', 
                  // Conteúdo do texto
                  style: TextStyle( 
                    // Estilo do texto
                    fontSize: 14, 
                    // Tamanho da fonte
                    color: Colors.white, 
                    // Cor do texto
                  ),
                  textAlign: TextAlign.left, 
                  // Alinhamento do texto (Alinhamento esquerda)
                ),
              ),
              SizedBox(height: 30), 
              // Espaçamento vertical
              Padding( 
                // Widget de preenchimento para espaçamento lateral
                padding: EdgeInsets.symmetric(horizontal: 50), 
                // Preenchimento horizontal
                child: Text( 
                  // Widget de texto com preenchimento lateral
                  'A empresa responsável pelo desenvolvimento é a Salty Games - ainda não há uma data de lançamento anunciada.', 
                  // Conteúdo do texto
                  style: TextStyle(
                    // Estilo do texto
                    fontSize: 14, 
                    // Tamanho da fonte
                    color: Colors.white, 
                    // Cor do texto
                  ),
                  textAlign: TextAlign.left,
                  // Alinhamento do texto (Alinhamento esquerda)
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }
}


```
# Para que eles servem?

"main.dart" 
Os códigos a seguir foram utilizados para a criação do aplicativo. foi usado para chamar as outras telas do "APP" 

"historia.dart" 
Foi usada para contar um pouco da história do jogo e contém uma imagem 

"jogabilidade.dart"
Foi utilizada para mostrar a jogabilidade do jogo e também contem uma imagem

"novidades.dart" 
Nesse código foi um adicional que fizemos e colocamos um jogo que se inspirou em "Asteroids" e lançou uma nova versão do jogo sendo o nome do jogo "Asteroids Outpost"



# Vídeo do APP funcionando

https://github.com/RuanPSilva/Aplicativo_Asteroides/assets/128431007/bf8cf18c-c2d1-485f-859f-cf9f8d4343a2

