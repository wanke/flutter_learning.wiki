void main() => runApp(MyApp());
class MyApp extends StatelessWidget{
  @override
  Widget build(BuildContext context){
    return MaterialApp(
      title: 'hengheng' ,
//        debugShowMaterialGrid:true,
//      color: ,
      home:Scaffold(
        appBar: AppBar(
          title: Text('hehe'),
        ),

        body: Center(
          child: Text('dddddwwww llore  dddddssde jkjk  jkdd e是的发的发的德文打底的的的的的的衫',
          textAlign:TextAlign.justify,
//          maxLines: 1,
          overflow: TextOverflow.ellipsis,
          style: TextStyle(
            fontSize: 30.0,
            color: Color.fromARGB(255, 245, 222, 122),
            decoration: TextDecoration.underline,
            decorationStyle: TextDecorationStyle.dotted

          ),),
        ),
      )
    );
  }