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