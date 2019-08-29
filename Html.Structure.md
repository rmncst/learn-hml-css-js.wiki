# Estrutura de um documento HTML

Documentos HTML são compostos por duas grandes seções: **_Header_** e o **_Body_**. O Header, representa o cabeçalho do documento HTML. Nele devem estar contidos os metadados do documento HTML, como titulo, autor, idioma da página, ícone de navegador, arquivos de CSS, arquivos de font externas, arquivos de javascript, etc. E o Body, como o nome já sugere, terá todo o conteúdo que você quer disponibilizar em sua página HTML. Veja um exemplo: 
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <meta charset="utf-8" />
    <title>Esqueleto Básico HTML</title>
    <link rel="stylesheet" href="css/main.css" />

    <script src="js/scripts.js"></script>
  </head>
  <body>
      <!-- Colocar o conteúdo aqui -->
  </body>
</html>
```
* `<!DOCTYPE html>`: Especifica o tipo do documento que o navegador irá renderizar. Apesar do HTML ser sem dúvida o maior padrão adotado atualmente pelos navegadores, podem existir outros padrões de marcação.
* `<html lang="pt-br">`: Tag raiz de todo documento HTML. a propriedade `lang`, define o idioma original do conteúdo disponibilizado. 
* `<meta charset="utf-8" />`: Tag que define o charset atual da página
* `<title>Esqueleto Básico HTML</title>`: Essa tag define o título da página. Esse título será exibido na barra do navegador quando a página for renderizada
* `<link rel="stylesheet" href="css/main.css" />`: Tag que importa o conteúdo css do arquivo `main.css`
* `<script src="js/scripts.js"></script>`: Tag que importa o arquivo `script.js` em forma de scripts.
* `<body>` Determina o início da seção Body do documento html.

Apesar do navegador muitas vezes ignorar a ausência de muitas tags, é sempre essencial estruturar todos os arquivos HTML de acordo com o padrão para que seu código HTML não dependa de um navegador para ser completamente estruturado, para evitar comportamentos anormais e para que os motores de busca da internet possam indexar a página adequadamente e assim disponibilizá-las em pesquisas posteriores com mais eficácia.

A seguir, veja alguns exemplos de páginas estruturadas:
````html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <meta charset="utf-8" />
    <title>My Personal Home Page</title>
    <link rel="stylesheet" href="css/main.css" />
    <script src="js/scripts.js"></script>
  </head>
  <body>
      <h1> My Personal Home Page </h1>
      <h2> My Name is Ramon Costa </h2>
      <h3> I have 23 years old and my address email is contato@rmncst.com.br </h3>
      <hr /> 
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum </p>
      <br />
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum </p>
  </body>
</html>
````
Para testar os exemplos anteriores, você deve copiar todo o conteúdo, salvar em um arquivo com exetensão `.hmlt`, e abri-o com algum navegador ( Chrome, Firefox, Safari ).
````html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <meta charset="utf-8" />
    <title>My Personal Home Page</title>
    <link rel="stylesheet" href="css/main.css" />
    <script src="js/scripts.js"></script>
  </head>
  <body>
      <h1> My ToDo List </h1>
	  <hr />
	  <table border="1" width="800" cellpadding="0" cellspacing="0">
		<thead>
			<tr>
			    <th> Task </th>
				<th> Time </th>
				<th> Done ? </th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td> Make my Homework </td>
				<td> 2h </td>
				<td> <input type="checkbox" /> </td>
			</tr>
			<tr>
				<td> Wash the car </td>
				<td> 3h </td>
				<td> <input type="checkbox" /> </td>
			</tr>
			<tr>
				<td> Take my mom in market </td>
				<td> 6h </td>
				<td> <input type="checkbox" /> </td>
			</tr>
		</tbody>
	  </table>
  </body>
</html>
````
