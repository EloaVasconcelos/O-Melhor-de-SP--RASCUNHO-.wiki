[IMAGEM TELA 1]
Imagem de fundo: Widget Image.assets
Código: Image.asset(
          'assets/background.jpg',
          fit: BoxFit.cover,
          height: double.infinity,
          width: double.infinity,
        ), 
  
Texto informativo: Widget Text 
Código - Text('O Melhor de SP!'),

Ícone para o botão: Widget IconButton
Código: IconButton(
  iconSize: 72,
  icon: const Icon(Icons.setinha),
  onPressed: () {
    // ...
  },
),

Ícone: Widget ImageIcon
Código: const ImageIcon(
  this.SetinhaImg, {
  super.key,
  this.size,
  this.color,
  this.semanticLabel,
});


[IMAGEM TELA 2]
Cards: Widget Cards
Código: Card(
              child: Container(
                padding: EdgeInsets.all(20.0),
                child: Column(
                  children: <Widget>[
                      Text('Macoratti .net'),
                      Text('Quase tudo para .NET')
                  ],
                ),
              ),

imagem para ícone: Widget ImageIcon
Código: const ImageIcon(
  this.SetinhaImg, {
  super.key,
  this.size,
  this.color,
  this.semanticLabel,
});

Texto informativo: Widget Text 
Código - Text('Menu'),

Imagem indicando Pratos e Restaurantes: Widget Image.asset
Código: Image.asset('images/coxinha.png')


[IMAGEM TELA 3]
Texto informativo Pratos: Widget Text 
Imagens para os pratos típicos: Widget Image.asset
Ícone logo: Widget ImageIcon


[IMAGEM TELA 4]
Texto informativo Restaurantes: Widget Text 
Imagem restaurantes: Widget Image.asset
Ícone logo: Widget ImageIcon




REFERÊNCIAS 
https://api.flutter.dev/flutter/widgets/ImageIcon/ImageIcon.html
https://capsistema.com.br/index.php/2023/07/02/como-definir-a-imagem-de-fundo-no-flutter/
https://www.macoratti.net/19/11/flut_card1.htm