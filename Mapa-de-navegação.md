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
Cover (Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada; <br>
Fill (Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida;  <br>
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada. <br>

BorderRadius:  este define a imagem com uma borda arredondada; <br>
Border: Basicamente define bordas na imagem. <br>
</p>

---

<h3>2. Scaffold</h3>

<p>O scaffold será a base para colocarmos nossos widgets. Ele será basicamente o esqueleto do aplicativo. 

<h4>Principais parâmetros:</h4>

appBar : barra de navegação do aplicativo; <br>
body : o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos; <br>
drawer : uma sideBar que irá conter nossos redirecionamentos. <br>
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
  .textAling; <br>
  .textDirection; <br>
maxLines : quantidade de linhas que haverá; <br>
style : Define questões de aparência(Tamanho da fonte e cor). <br>
</p>

---


<h3>7. List view </h3>

<p> Este será utilizado para implementar uma lista vertical rolavel de itens. Por meio do metodo .Builder que será construido automaticamente de acordo com a lista</p>

<h4>Principais Parâmetros:</h4>
<p> itemAccount: basicamente a quantidade de itens que tera a lista. normalmente se coloca o lenght da sua list. <br>
scrollDirection: é simplificadamente a direção do scroll vertical ou horizontal <br>
padding: cria um espaço dentro do elemento. <br>
</p>



---
