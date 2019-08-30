# Introdução ao HTML

HTML (Hypertext Markup Language) , é um padrão de **linguagem de marcação** que especifica como estruturar páginas semanticamente para que web browsers (user agents) possam renderizá-las e exibílas. Criada na década de 90 com o intúito de compartilhar informações atraves da web, esse padrão se popularizou e teve sua primeira release em 1993. Após isso, até a data que escrevo este material, ja houveram mais 4 releases do HTML, estando atualmente no HTML 5.

O HTML é usado para especificar e definir páginas web através de **elementos**. Um elemento nada mais é que uma informação no formato de tag, por exemplo: `<h1> Título </h1>` , `<input type="text" />`.  Cada TAG, pode conter **atributos**, **conteúdo** ou **elementos filhos**. Os atributos descrevem as características que sua taga pode ter. Segue um exemplo:
```html
<input type="text" placeholder="usuário" maxlength="128" />
<input type="password" placeholder="senha" maxlength="128" />
```

Veja no exemplo anterior, temos 2 elementos HTML input, que representam o mesmo elemento. Porém, os atributos fazem com que suas características sejam diferentes. Veja a seguir, que o primeiro é um campo de texto que comum, e o segundo é um campo de texto utilizado para informar dados sensitivos que não devem ser exibidos na tela, como senha. Veja que a diferença está no atributo `type`, que identifica que o primeiro é do tipo `text`, ou seja, dados normais alfanuméricos, e o segundo é do tipo `password`, que faz com que o conteúdo informado no input text, seja ocultado e substituído por caracteres coringa.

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
            <th> Estado </th>
            <th> País </th>
        </tr>
    </thead> 
   <tbody>
        <tr>
            <td> São Paulo</td>
            <td> Brasil</td>
        </tr>
        <tr>
            <td> Acre </td>
            <td> Brasil </td>
        </tr>
        <tr>
            <td> Santa Catarina </td>
            <td> Brasil </td>
        </tr>
   </tbody>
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
Esse é o princípio básico de toda a construção de páginas web com o HTML. Seguindo nos próximos capítulos, veremos a estrutura básica de um documento HTML, elementos que compõe cada região do documento, principais elementos na construção do corpo, etc.

## Exercícios de Fixação
Como exercício de fixação do conteúdo, o aluno deverá acessar o site (https://www.w3schools.com/html/default.asp) e navegar nos exemplos interativos de construções básicas do HTML. O Aluno poderá encontrar muitas dúvidas e não compreender muito do que está sendo visto, o que não é um problema, pois no decorrer do curso todas essas dúvidas poderam ser sanadas.