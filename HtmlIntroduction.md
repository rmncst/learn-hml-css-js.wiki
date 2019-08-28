# Introdução ao HTML

HTML (Hypertext Markup Language) , é um padrão de **linguagem de marcação** que especifica como estruturar páginas semanticamente para que web browsers (user agents) possam renderizá-las e exibílas. Criada na década de 90 com o intúito de compartilhar informações atraves da web, esse padrão se popularizou e teve sua primeira release em 1993. Após isso, até a data que escrevo este material, ja houveram mais 4 releases do HTML, estando atualmente no HTML 5.

O HTML é usado para especificar e definir páginas web através de **elementos**. Um elemento nada mais é que uma informação no formato de tag, por exemplo: `<h1> Título </h1>` , `<input type="text" />`.  Cada TAG, pode conter **atributos**, **conteúdo** ou **elementos filhos**. Os atributos descrevem as características que sua taga pode ter. Segue um exemplo:
```html
<input type="text" placeholder="usuário" maxlength="128" />
<input type="password" placeholder="senha" maxlength="128" />
```
Veja no exemplo anterior, temos 2 elementos HTML input, que representam o mesmo elemento. Porém, os atributos fazem com que suas características sejam diferentes. Veja a seguir, que o primeiro é um campo de texto que comum, e o segundo é um campo de texto utilizado para informar dados sensitivos que não devem ser exibidos na tela, como senha. Veja que a diferença está no atributo `type`, que identifica que o primeiro é do tipo `text`, ou seja, dados normais alfanuméricos, e o segundo é do tipo `password`, que faz com que o conteúdo informado no input text, seja ocultado e substituído por caracteres coringa.

<IMAGEM AQUI>

Elementos também podem ter conteúdo textual. Segue o exemplo a seguir

```html
<h1> Capítulo 1 </h1>
<h2> Introdução ao HTML </h2>
```
Nesse exemplo, vemos os elementos `<h1>`, `<h2>`, que representam títulos em páginas. Podemos ver que o padrão para esse tipo de tag é diferente do exemplo anterior, pois agora o elemento é composto por duas tags, uma de abertura <TagName> e uma de fechamento </TagName>, e tudo o que há entre elas será considerado como conteúdo ou elementos filhos da TAG. Veja um exemplo de tags com elementos filhos:
```html
<table>
    <thead> 
        <tr>
            <td> Estado </td>
            <td> País </td>
        </tr>
    </thead> 
</table>
```
No exemplo acima, vemos que dentro da tag `<table></table>`, temos as tag `<thead></thead>`. Podemos também ter os dois tipos ao mesmo tempo também, veja:
```html
<p> 
    Normal Text
    <small> small text </small> <br> 
    Text after breakline    
</p>
```

## Estrutura de um documento HTML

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