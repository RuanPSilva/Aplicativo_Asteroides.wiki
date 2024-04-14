Para a elaboração deste projeto, precisamos utilizar de alguns elementos básicos para dar vida ao App, como:
* Botões
* Textos
* Imagens

# Botões
Os códigos base para o desenvolvimento deste elemento são:

``` javascript
  // Criacao de um botao (EXEMPLO)
  IconButton(
    onPressed: () {},
    icon: const Icon(Icons.sunny),
  ),
```

# Textos
Os códigos base para o desenvolvimento deste elemento são:

``` javascript
  Text(
    "Texto_App",

    // Estilizacao para exemplo:
    style: TextStyle(
        fontFamily: 'Montserrat',
        fontSize: 24,
        fontWeight: FontWeight.bold
    ),
)

```

# Imagens
Os códigos base para o desenvolvimento deste elemento são:

``` javascript
  // Criacao de uma imagem (EXEMPLO)
  const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
```
# Carrossel de Imagens
Os códigos base para o desenvolvimento deste elemento são:

``` javascript
  // Criacao de um carrossel de imagens (EXEMPLO)
  List<String> images = [
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQTIZccfNPnqalhrWev-Xo7uBhkor57_rKbkw&usqp=CAU",
    "https://wallpaperaccess.com/full/2637581.jpg",
    "https://images.wallpapersden.com/image/download/purple-sunrise-4k-vaporwave_bGplZmiUmZqaraWkpJRmbmdlrWZlbWU.jpg",
    "https://uhdwallpapers.org/uploads/converted/20/01/14/the-mandalorian-5k-1920x1080_477555-mm-90.jpg"
  ];

  PageView.builder(
            itemCount: 2,
            pageSnapping: true,
            itemBuilder: (context,pagePosition){
              return Container(
                margin: EdgeInsets.all(10),
                child: Image.network());
            })

  PageView.builder(
  itemCount: 2,
  pageSnapping: true,
  itemBuilder: (context,pagePosition){
  return Container(
    margin: EdgeInsets.all(10),
    child: Image.network(images[pagePosition]));
})
)
```

# Imagens para exemplo 🖼️
![Captura de tela 2024-04-14 185845](https://github.com/davin4sciment0/Aplicativo_Asteroides/assets/127548240/5749bf69-4f46-42d2-86d1-d58dc651d5a9)
<br><br>
![Captura de tela 2024-04-14 185859](https://github.com/davin4sciment0/Aplicativo_Asteroides/assets/127548240/e36015cc-9b76-4f27-8526-e14a21e80b8e)




