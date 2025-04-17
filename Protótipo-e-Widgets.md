![image](https://github.com/user-attachments/assets/83e27819-332b-49bc-8e83-ea764f2eb14f)
![image](https://github.com/user-attachments/assets/7c23444b-de70-40d2-9888-2769b94d77cf)

<h2>Widgets utilizados e seus principais parâmetros</h2>

<h3>1. Image </h3>
<p>Este Widget será utilizado para adicionar imagens na aplicação. 

<h4>Principais parâmetros:</h4> 

AssetImage: Consegue mostrar imagens do banco de assets; <br>
Width: Define a largura da imagem a ser mostrada; <br>
Height: Define a altura da imagem a ser mostrada; <br>
Alignment: Ajusta o alinhamento da imagem; <br>

Fit: encarrega-se de “encaixar” a imagem dentro do espaço disponibilizado, as opções mais usadas são: <br>
Cover(Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada; <br>
Fill(Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida;  <br>
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada. <br>

BorderRadius: este define a imagem com uma borda arredondada; <br>
Border: Basicamente define bordas na imagem. <br>
</p>

---

<h3>2. Scaffold</h3>

<p>O scaffold será a base para colocarmos nossos widgets. Ele será basicamente o esqueleto do aplicativo. 

<h4>Principais parâmetros:</h4>

appBar: barra de navegação do aplicativo; <br>
body: o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos; <br>
drawer: uma sideBar que irá conter nossos redirecionamentos. <br>
</p>

---

<h3>3. AppBar</h3>
<p>Este widget por sua vez é basicamente a barra de navegação do aplicativo.

<h4>Principais parâmetros:</h4>

Title: Text  Para definir o título que ficara na nossa appBar; <br>
centerTitle: Para definir o título no centro da appBar; <br>
backgroundColor: Define a cor de fundo da appBar; <br>
Drawer: Serve para colocar a barra lateral com os redirecionamentos para outras páginas na appBar; <br>
textTheme: Define as propriedades e aparências do título ou texto da appbar. <br>
</p>

---

<h3>4. Column</h3>
<p>Será utilizado para comportar os elementos de forma vertical.

<h4> Principais parâmetros:</h4>

children: outros widgets que são inseridos na column; <br>
mainAxisAlignment: a forma de como os elementos serão alinhados verticalmente; <br>
mainAxisSize: serve para delimitar o tamanho da column. <br>
</p> 


---

<h3>5. Center</h3>

<p>O widget center estará em toda a aplicação pois ele centraliza todo o conteúdo da pagina, ou seja de seus widgets filhos.

<h4>Principais parâmetros:</h4>

heightFactor e widthFactor: é utilizado normalmente para definir o tamanho que o center vai ocupar.


</p>

---
<h3>6. Text</h3>

<p>O widget Text estará presente em toda nossa aplicação, até porquê ele será utilizado para nos ajudar a transmitir textos informativos.

<h4>Principais parâmetros:</h4>

Posicionamento do texto:
textAling; <br>
textDirection; <br>
maxLines : quantidade de linhas que haverá; <br>
style : Define questões de aparência(Tamanho da fonte e cor). <br>
</p>

---


<h3>7. List view </h3>

<p>Este será utilizado para implementar uma lista vertical scrollavel de itens. Por meio do método .Builder que será construido automaticamente de acordo com a lista</p>

<h4>Principais Parâmetros:</h4>
<p>itemAccount: basicamente a quantidade de itens que terá a lista. normalmente se coloca o lenght da sua list. <br>
scrollDirection: é simplificadamente a direção do scroll vertical ou horizontal <br>
padding: cria um espaço dentro do elemento. <br>
</p>


---

<h3>8. Card</h3>

<p>Este por sua vez será utilizado para implementação de um card com bordas arredondadas. 

<h4>Principais Parâmetros:</h4>
color: Define a cor de fundo do Card. <br>
elevation: Define a elevação para o efeito de sombra do card. <br>
shape: Define o formato do card. <br>
margin: Define uma margem fora do card. <br>
</p>

---

<h3>9. Footer </h3>

<p>O Footer será utilizado para criar um rodapé inferior ao nosso aplicativo.

<h4>Principais Parâmetros:</h4>
Decoration: Define a customização da decoração do footer como bordas, imagens e cores. <br>
alignment: Define o alinhamento do conteúdo dentro do footer. <br>
backgroundColor: Para definir a cor de fundo (Caso o decoration não esteja sendo aplicado). <br>
padding: Define um espaço de margem dentro do footer. <br> <br>

Por se tratar de um elemento que precisa ser importado o link da biblioteca do Flutter footer  é: https://pub.dev/documentation/footer/latest/
</p>

---

<h3>10. ElevatedButton</h3>

<p>Este é utilizado para criar botões com características pré-definidas</p>

<h4>Principais parâmetros:</h4>
<p>onPressed() Este parâmetro é para quando o botão for pressionado, ele executar alguma ação, nesse caso, o botão está sendo utilizado para direcionar para outra página, logo essa funcionalidade devera ser implantada nesse parâmetro. <br>
Text: Define o Texto do botão. <br>
Style: Serve para definir alguns parâmetros de estilo como cor de fundo ou elevação do botão. <br>
backgroundColor: Cor de fundo. <br>
Elevation: Faz um efeito visual de elevação do botão. <br>
Shape: Serve para definir o arredondamento da figura. <br>
BorderRadius: determina o raio da borda. <br> </p>

---

<h3>11. Container</h3>

<p>Será utilizado para comportar widgets filhos e personalizar específicas areas.</p>

<h4>Principais parâmetros:</h4>
<p>children: widgets que serão inseridos no container. <br>
Width: Define a largura da imagem a ser mostrada. <br>
Height: Define a altura da imagem a ser mostrada. <br>
Color: Ajusta a cor do container. <br>
Margin: Ajusta a margem do container. <br>
BorderRadius: este define o container com uma borda arredondada. <br>
Border: Basicamente define as bordas do container. <br>
transform: Serve para manipular a posição do container, dimensionando ou rotacionando. <br>
padding: cria um “espaço” em volta do elemento dentro das bordas delimitadas. <br>
Alignment: ajusta o alinhamento do conteúdo do container. <br> </p>

--- 
<h3>12. Row</h3>

<p>Este será utilizado para organizar as fotos em uma linha horizontal</p>

<h4>Principais Parâmetros:</h4>
<p>children: widgets que serão inseridos nesta linha horizontal.<br>
mainAxisAlignment: a forma de como os elementos serão alinhados horizontalmente.<br>
mainAxisSize: serve para delimitar o tamanho do row. <br></p>