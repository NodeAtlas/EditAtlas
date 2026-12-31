# EditAtlas #

Version : 1.0.0

NodeAtlas : 3.0.2

**For an international version of this README.md, [see below](#international-version).**



## Avant-propos ##

EditAtlas est un exemple d'édition de contenu sans Back-office avec [NodeAtlas](https://node-atlas.js.org/). Facile à intégrer, facile à éditer ! Il permet :

 1. L'édition de n'importe quel texte, groupe de balises HTML ou attribut de balise dans la source cliente.

 2. L'édition avec rendu caractère par caractère du résultat final en temps réel partout où la phrase est logée dans la page.

 3. La répercussion de toutes les modifications sur toutes les pages déjà ouvertes dans les navigateurs des utilisateurs sans rechargement de celles-ci.

 4. La modification du texte depuis la source serveur (désactive les fonctionnalités 2 et 3).

 5. De jouer des fonctions après modification pour re-rendre en temps réel le résultat (active la fonctionnalité 4 et réactive 2 et 3).

 6. D'empiler et de déplacer vos zones d'édition dans une fenêtre pour toujours voir votre rendu.

 7. De passer en mode plein fichier pour éditer des valeurs non visibles dans la page courante.

Vous pouvez télécharger ce dépôt en vue de le tester ou de l'intégrer à l'un de vos projets [NodeAtlas](https://node-atlas.js.org/) ou Node.js. Ce mécanisme est actuellement utilisé sur [BookAtlas](https://github.com/MachinisteWeb/BookAtlas/).

Un exemple live de ce dépôt est testable à [https://www.lesieur.name/edit-atlas/](https://www.lesieur.name/edit-atlas/). *La seule différence avec le code de ce dépôt est que l'enregistrement dans les fichiers de variation de l'exemple live a été inhibé pour qu'en rechargeant votre page, vous récupériez le contenu de test.*



## Utilisation ##

### Valeur par valeur ###

Prenez le focus d'une page en cliquant bien dans la zone d'affichage et appuyez sur « ctrl + s » pour mettre en surbrillance toutes les zones de texte convenues comme éditables. Cliquez sur un élément pour le récupérer dans la fenêtre d'édition.

### Par groupe de valeurs ###

Prenez le focus comme précédemment et maintenez les touches « ctrl + s » enfoncées. Les zones en surbrillance éditables seront ajoutables au clic dans la fenêtre d'édition tant que vous n'aurez pas relâché « ctrl + s ».

### Toutes les valeurs ###

Réalisez l'étape une sur une quelconque valeur puis, dans la fenêtre d'édition de contenu, cliquez sur « Contenu complet ». Vous aurez alors le contenu complet du fichier `common` commun au site et `specific` à cette page disponible à l'édition.



## Comment ça marche ? ##

[NodeAtlas](https://node-atlas.js.org/) possède deux types de fichiers de variation vous permettant, pour un template donné, d'injecter du contenu différent :

- un fichier « common » à tous les templates et
- des fichiers « specific » par template.

Cela est très pratique pour produire une même page de maquette HTML plusieurs fois ou pour créer des sites multilingues.



### Sans édition, en standard ###

Dans un contexte standard, avec une configuration comme celle-ci :

```js
{
	"controllersRelativePath": "controllers/",
	"controller": "common.js",
	"variation": "common.json",
	"routes": {
		"/": {
			"view": "index.htm",
			"variation": "index.json"
		}
	}
}
```

et en plaçant dans le fichier de variation `common.json` commun ces variables :

*common.json*

```js
{
	"text": "<p>Un texte dans common.</p>",
	"liens": [{
		"url": "./",
		"description": "Le titre du lien dans common.",
		"content": "Le contenu du lien dans common."
	}]
}
```

ainsi que dans un fichier spécifique `index.json` ces variables :

*index.json*

```js
{
	"texts": ["<p>Un texte dans specific.</p>"],
	"lien": {
		"url": "./",
		"description": "Le titre du lien dans specific.",
		"content": "Le contenu du lien dans specific."
	}
}
```

nous sommes capables de les afficher dans le template `index.htm` comme ceci :

```html
<?- common.text ?>
<a href="<?= common.liens[0].url ?>" title="<?= common.liens[0].description ?>">
	<?- common.liens[0].content ?>
</a>

<?- specific.texts[0] ?>
<a href="<?= specific.lien.url ?>" title="<?= specific.lien.description ?>">
	<?- specific.lien.content ?>
</a>
```

et le code source disponible dans votre navigateur pour l'adresse `http://localhost/` sera :

```html
<p>Un texte dans common.</p>
<a href="./" title="Le titre du lien dans common.">
	Le contenu du lien dans common.
</a>

<p>Un texte dans specific.</p>
<a href="./" title="Le titre du lien dans specific.">
	Le contenu du lien dans specific.
</a>
```



### Du contenu éditable à la volée ###

En transformant le code précédent en celui-ci :

```html
<?- eh(common, ['text','common.json']) ?>
<a href="<?- ea(common, ['liens[0].url','common.json','href']) ?>" title="<?- ea(common, ['liens[0].description','common.json','title']) ?>">
	<?- et(common, ['liens[0].content','common.json']) ?>
</a>

<?- eh(specific, ['texts[0]','index.json']) ?>
<a href="<?- ea(specific, ['lien.url','index.json','href']) ?>" title="<?- ea(specific, ['lien.title','index.json','title']) ?>">
	<?- et(specific, ['lien.content','index.json']) ?>
</a>
```

Vous obtiendrez alors la sortie suivante dans la source HTML :

```html
<div *attributs...*><p>Un texte dans common.</p></div>
<a *attributs...* href="./" title="Le titre du lien dans common.">
	<span *attributs...*>Le contenu du lien dans common.</span>
</a>

<div *attributs...*><p>Un texte dans specific.</p></div>
<a href="./" title="Le titre du lien dans specific.">
	<span *attributs...*>Le contenu du lien dans specific.</span>
</a>
```

On peut alors s'apercevoir que :

- La fonction `eh` (raccourci de `editHtml` qui fonctionne aussi) génère une `div` supplémentaire encadrant votre rendu. C'est une édition de type `block` pour éditer de larges franges de HTML.
- La fonction `et` (raccourci de `editText` qui fonctionne aussi) génère un `span` supplémentaire encadrant votre rendu. C'est une édition de type `inline` pour éditer des phrases, des titres, des menus, etc., tout élément ne contenant pas de balise de type `block`.
- La fonction `ea` (raccourci de `editAttr` qui fonctionne aussi) génère des attributs supplémentaires dans la balise, mais ne crée pas de balise encadrante. Cela est réservé pour l'édition de lien, de titre, d'image ou même de classe, etc.

On remarque également que :

- Pour `editHtml`, `editText` et `editAttr`, on ne passe plus la variable mais l'objet contenant la variable. On passe en premier argument de fonction la valeur à afficher/modifier et en second le fichier JSON dans lequel la modification va être enregistrée.

**Dès lors, nos valeurs sont cliquables après avoir appuyé sur les touches `ctrl + s` et éditables dans la fenêtre d'édition. Maintenir `ctrl + s` permet d'en éditer plusieurs à la fois.**



### Gestion des droits d'édition / ne plus spécifier de fichier d'enregistrement ###

En imaginant que dans votre contrôleur commun vous précisiez ceci :

```js
exports.changeVariations = function (next, locals, request) {
    var session = request.session;

    // Création de variables à false.
    locals.fs = false;
    locals.fc = false;

    // Si l'utilisateur a le droit, on lui permet d'éditer les fichiers.
    if (session.hasPermissionForEdit) {
        // Le fichier spécifique utilisé pour générer cette vue.
        locals.fs = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.routeParameters.variation;
        // Le fichier commun utilisé pour générer cette vue.
        locals.fc = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.webconfig.variation;
    }

    next();
};
```

vous pourriez permettre de contrôler dans quelles conditions un utilisateur peut ou ne peut pas éditer le texte. Une implémentation similaire tourne dans [BookAtlas](https://github.com/MachinisteWeb/BookAtlas/).

Ainsi le code précédent pourrait s'écrire comme ci-après avec l'injection des variables `fs` et `fc` :

```html
<?- eh(common, ['text',fc]) ?>
<a href="<?- ea(common, ['liens[0].url',fc,'href']) ?>" title="<?- ea(common, ['liens[0].description',fc,'title']) ?>">
	<?- et(common, ['liens[0].content',fc]) ?>
</a>

<?- eh(specific, ['texts[0]',fs]) ?>
<a href="<?- ea(specific, ['lien.url',fs,'href']) ?>" title="<?- ea(specific, ['lien.title',fs,'title']) ?>">
	<?- et(specific, ['lien.content',fs]) ?>
</a>
```

Dans ce cas :

- si l'utilisateur en a le droit, `fs` et `fc` fournissent les noms des fichiers, et l'édition est possible ;
- si l'utilisateur n'en a pas le droit, `fs` et `fc` valent `false` et l'édition n'est pas permise.

*Note : il est également nécessaire, dans la partie Back-end, d'interdire l'enregistrement dans le fichier JSON au cas où un utilisateur bidouillerait le code client.*



### Cas spécifique ###

Les balises telles que `<option>` ne peuvent pas contenir de balise enfant. Aussi, il est impossible d'injecter une valeur comme ceci via `editText` (`et`) :

```html
<select
	name="country">
	<option value=""><?- et(specific, ['fields.country.label', fs]) ?></option>
	<? for (var i = 0; i < specific.fields.country.list.length; i++) { ?>
		<option value="<? ... ?>"><?- et(specific, ['fields.country.list[' + i + '].text', fs]) ?></option>
	<? } ?>
</select>
```

La solution est de remplacer le contenu et le chevron fermant de ce type de balise par la fonction `editAttr` (`ea`) avec comme troisième paramètre la valeur `$text`. Afin de garder l'auto-coloration de votre éditeur intacte, je vous conseille de fermer la balise comme dans l'exemple ci-après.

```html
<select
	name="country">
	<option value=""<?- ea(specific, ['fields.country.label', fs, '$text']) + "</option" ?>>
	<? for (var i = 0; i < specific.fields.country.list.length; i++) { ?>
		<option value="<?- ... ?>"<?- ea(specific, ['fields.country.list[' + i + '].text', fs, '$text']) + "</option" ?>>
	<? } ?>
</select>
```



### Modification à partir de la source du serveur ###

Imaginons la valeur suivante dans le fichier de variations communes :

*common.json*

```js
{
	"titleArticle": "Cet article n'a pas de titre"
}
```

Cette valeur est interceptée côté contrôleur comme ceci :

*common.js*

```js
exports.changeVariations = function (next, locals) {
	var article;

	// Renvoi des informations sur un article à partir d'une valeur dans l'url.
	article = website.getArticle(/* Valeur dans l'url */);

	// Si l'article a un titre, alors on modifie la valeur de variations « titleArticle ».
	if (article.title) {
		locals.titleArticle = article.title;
	}

	next();
};
```

Si bien que le rendu de ceci :

*index.htm*

```html
<?- et(common, ['articleTitle',fs]) ?>
```

n'est pas ce qu'il y avait dans le fichier de variation :

```html
Cet article n'a pas de titre
```

mais le titre de l'article :

```html
Comment faire entendre raison à un sourd ?
```

Si je demande à éditer cette valeur, j'aurai dans mon champ d'édition la valeur de la source HTML « Comment faire entendre raison à un sourd ? » au lieu d'avoir la valeur « Cet article n'a pas de titre ». Par conséquent, si j'enregistre, je viendrai écraser la valeur originale dans le fichier de variation par le titre de l'article... pas terrible.

Ce qu'il faut, ce n'est pas la source du fichier HTML mais la source du JSON. Pour la réclamer directement depuis le serveur, il faut ajouter un nouveau paramètre.

*index.htm*

```html
<?- et(common, ['articleTitle',fc,true]) ?>
```

Ainsi, la valeur éditée sera bien « Cet article n'a pas de titre ». Le revers de la médaille, c'est que vous ne verrez pas vos modifications en direct ; elles ne seront pas non plus répercutées sur les pages déjà ouvertes.

Vous pouvez faire de même avec les variables spécifiques, bien entendu.

Vous pouvez également faire de même pour les modifications `editText`, `editHtml` et `editAttr` :

*index.htm*

```html
<?- et(common, ['articleTitle',fc,true]) ?>
<?- eh(common, ['articleTitle',fc,true]) ?>
<a href="<?- ea(common, ['articleTitle',fs,'href',true]) ?>"></a>
```



### Exécution de fonctions en temps réel ###

Imaginons à présent que vous ayez la valeur suivante dans le fichier de variations communes :

*common.json*

```js
{
	"code": "<pre class=\"prettyprint linenums\"><code class=\"lang-html\">var test = 'Hello World';</code></pre>"
}
```

et que vous fassiez tomber cette valeur sur votre page de rendu :

*index.htm*

```html
<?- eh(common, ['code',fc]) ?>
```

Ce qui affiche dans la source de votre page côté client :

```html
<pre class=\"prettyprint linenums\"><code class=\"lang-html\">var test = 'Hello World';</code></pre>
```

Cependant, une fois les fichiers JavaScript client exécutés, ce qu'il y a dans la source ne ressemble plus à cela mais à cela :

```html
<pre class="prettyprint linenums prettyprinted">
	<ol class="linenums">
		<li class="L0">
			<code class="lang-js">
				<span class="kwd">var</span>
				<span class="pln"> test </span>
				<span class="pun">=</span>
				<span class="pln"> </span>
				<span class="str">'Hello World'</span>
			</code>
		</li>
	</ol>
</pre>
```

car vous utilisez `prettify.js` pour rendre votre code joli.

Si je demande à éditer cette valeur, j'aurai dans mon champ d'édition la valeur de la source HTML modifiée par `prettify.js` au lieu d'avoir la valeur du serveur. Par conséquent, si j'enregistre, je viendrai écraser la valeur originale dans le fichier de variation par le nouveau code... toujours pas terrible.

On a vu plus haut que

*index.htm*

```html
<?- et(common, ['code',fc,true]) ?>
```

irait chercher la valeur d'origine du serveur... mais ne modifierait pas le rendu en live.

Eh bien, au lieu de passer `true`, passez plutôt du code JavaScript qui sera exécuté après chaque modification pour rendre le résultat en temps réel !

```html
<?- et(common, ['code',fc,'prettyPrint()']) ?>
```

Ainsi, à chaque modification, `prettify.js` sera rappelé et coloriera la nouvelle valeur insérée dans le DOM. Une fois validée, ce même processus se répercutera sur l'ensemble des fenêtres ouvertes dans tous les autres navigateurs.

Vous pouvez toujours faire de même avec les variables spécifiques.

Vous pouvez également faire de même pour les modifications `editText`, `editHtml` et `editAttr` :

*index.htm*

```html
<?- et(common, ['code',fc,'some javascript function']) ?>
<?- eh(common, ['code',fc,'some javascript function']) ?>
<a href="<?- ea(common, ['code',fs,'href','some javascript function']) ?>"></a>
```



### Manipulation du DOM et possibilité d'édition ###

#### Après un retour AJAX/Websocket ####

Les balises censées être éditables ne le sont pas si elles sont arrivées après l'appel de `website.editAtlas()`. Pour les rendre éditables, il suffit d'exécuter en retour AJAX/Websocket la fonction `website.targetDataEditAtlas()`.

#### Après duplication d'une balise éditable (ou plusieurs) ####

En dupliquant un élément HTML éditable ou contenant des éléments éditables qui étaient présents dans le DOM lors de l'appel de `website.editAtlas()` ou de `website.targetDataEditAtlas()`, vous perdrez la possibilité d'éditer le clone. Pour le rendre éditable comme l'original, il faut tout d'abord le nettoyer avec `website.cleanDataEditAtlas($objetANettoyer)` pour nettoyer l'objet lui-même et/ou tous ses éléments fils avant de l'injecter dans le DOM. Une fois fait, il ne vous reste qu'à exécuter la fonction `website.targetDataEditAtlas()`.




## Intégrer EditAtlas à votre site NodeAtlas ##

Malgré le nombre de fichiers dans cet exemple, le cœur même utile d'EditAtlas pour vos propres sites Node.js avec [NodeAtlas](https://node-atlas.js.org/) tient dans quelques fichiers.



### Configuration minimale ###

Il vous faudra, pour faire fonctionner EditAtlas, activer le fichier de variations communes via `variation`. Il vous faudra également activer la partie Back-end avec `controllersRelativePath` et le module Node.js `socket.io`. Ce dépôt en donne un parfait exemple.



### Interface HTML ###

Il va falloir poser, sur tous les templates contenant les fonctions d'édition `editHtml`, `editText` et `editAttr`, l'inclusion suivante (normalement juste avant la fermeture de la balise `body`, avant vos balises `script`) :

```html
<? include partials/edit-atlas.htm ?>
```



### Phrases dans l'interface ###

L'interface elle-même est éditable et son contenu est à placer dans le fichier de variations communes :

```js
{
	...,
	"editableArea": {
		"close": "Fermer",
        "wysiwyg": "(Éditeur)",
        "plainText": "(Source)",
        "dockLeft": "⇤",
        "dockRight": "⇥",
        "anchor": "<ins>⚓</ins><del>X</del>",
        "cancelUpdate": "Annuler",
        "sourceInfo": "Cette valeur provenant du serveur, un rechargement de page peut être nécessaire.",
        "title": "Zone d'édition de contenu",
        "next": "Continuer avant d'envoyer",
        "submit": "Modifier"
    },
    ...
}
```



### Habillage CSS ###

Il va falloir, pour habiller votre fenêtre d'édition et mettre en surbrillance les éléments éditables en maintenant « Ctrl + Alt + E », injecter la feuille CSS suivante :

```html
<link rel="stylesheet" type="text/css" href="stylesheets/edit-atlas.css" />
```



### Interaction JavaScript ###

Pour permettre l'ouverture de votre popup, il va falloir injecter le script suivant :

```html
<script type="text/javascript" src="javascripts/edit-atlas.js"></script>
```

et lancer la fonction suivante dans votre JavaScript contrôleur de page :

```js
website.editAtlas();
```

*Note : est actuellement dépendant de jQuery.*



### Enregistrement côté serveur ###

Enfin, en vue d'enregistrer vos valeurs dans votre fichier de variation, il va falloir faire appel à deux fonctions dans votre contrôleur commun.

- Pour enregistrer les valeurs et les répercuter à toutes les fenêtres ouvertes à l'intérieur de `io.sockets.on('connection', function (socket) { ... })` :

   ```js
    require('./modules/edit-atlas').sockets(socket, NA, true);
```

- Ajoutez dans la fonction du contrôleur commun `changeVariations` les chemins vers vos variations et les fonctions d'édition :

   ```js
exports.changeVariations = function (next, locals) {
    var NA = this;

    locals.fs = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.routeParameters.variation;
    locals.fc = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.webconfig.variation;

    locals = require('./modules/edit-atlas').setFilters(locals, NA);

    next();
};
```



#### Dernières choses à faire ####

- Vous devez lancer le JavaScript client quand le DOM est prêt avec

   ```js
website.editAtlas();
```




## Mode Démo ##

Il est possible d'inhiber l'enregistrement dans les fichiers de variations mais de tout de même répercuter les changements dans toutes les pages ouvertes. C'est le mode démonstration. Par exemple avec le code suivant :

```js
website.components.editAtlas.sockets(socket, NA, true, NA.webconfig._modeDemo);
```

et le webconfig suivant :

```js
{
	...
	"_modeDemo": true
	...
}
```

*Note* : S'il n'y a pas de quatrième paramètre, les valeurs seront bien enregistrées.




## Désactiver la partie Front ##

Il est possible de ne pas générer les balises utilisées pour permettre au système l'édition en temps réel. Le mécanisme ne fonctionnera plus, mais cela est très utile pour manager les textes dans sa version de création avec un serveur local, et de s'en passer pour la version générée avec `--generate` et destinée à l'envoi extérieur.

```js
variations = website.components.editAtlas.setFilters(variations, NA, NA.webconfig._activateFront);
```

et le webconfig pour la version serveur suivant :

```js
{
	...
	"_activateFront": true
	...
}
```

et le webconfig pour la version de génération (utilisant `--generate`) suivant :

```js
{
	...
	"_activateFront": false
	...
}
```

*Note* : S'il n'y a pas de troisième paramètre, les balises supplémentaires seront générées.




## Utilisation avec ComponentAtlas ##

Il est également possible d'éditer des valeurs dans les composants utilisés par [ComponentAtlas](https://github.com/MachinisteWeb/ComponentAtlas) grâce à la variable exposée `path`. Il faut, pour exposer cette variable aux composants inclus dans les composants, la passer en troisième paramètre `includeComponents('componentsPlaceholder', component, path)`.

Pour éditer un composant provenant du fichier `specific`, c'est comme suit :

```html
<?- et(specific, [path + 'title', fs]) ?>
<?- eh(specific, [path + 'content', fs]) ?>
<?- ea(specific, [path + 'href', fs, 'href']) ?>
```

Pour éditer un composant provenant du fichier `common`, c'est comme suit :

```html
<?- et(common, [path + 'title', fc]) ?>
<?- eh(common, [path + 'content', fc]) ?>
<?- ea(common, [path + 'href', fc, 'href']) ?>
```

Enfin, si votre composant peut provenir, en fonction des cas, du fichier `specific` ou du fichier `common`, faites comme suit :

```html
<?- et(eval(component.variations), [path + 'title', eval(component.file)]) ?>
<?- eh(eval(component.variations), [path + 'content', eval(component.file)]) ?>
<?- ea(eval(component.variations), [path + 'href', eval(component.file), 'href']) ?>
```

En alimentant vos variables `variations` et `file` au même endroit que, par exemple, le `mainTag` (en savoir plus sur le [dépôt de ComponentAtlas](https://github.com/MachinisteWeb/ComponentAtlas)).



## Lancer le site en local ##

Pour lancer le site en local, installez les dépendances du projet. NodeAtlas 3.0.2 est déclaré dans `package.json` :

```bash
npm install
```

Puis lancez le serveur de développement :

```bash
node server.na
```

Cette commande démarre NodeAtlas avec `webconfig.json`.

Le site est accessible à l'adresse suivante :

- *http://localhost:7774/edit-atlas/*

NodeAtlas 3.0.2 nécessite Node.js `^20.19.0`, `^22.13.0` ou `>= 24`.



## Mêmes fichiers, configuration différente ##

Vous pouvez lancer ce projet avec un autre fichier de configuration.

Depuis la racine du dépôt :

```bash
npm start
```

Cette commande exécute `www.lesieur.name.edit.na`, qui démarre NodeAtlas avec `webconfig.production.json`.

Vous pouvez aussi viser un autre webconfig, par exemple `webconfig.production.json` :

```bash
npx node-atlas --webconfig webconfig.production.json
```



## Exemple en ligne ##

Vous pouvez voir fonctionner ce dépôt à l'adresse : [https://www.lesieur.name/edit-atlas/](https://www.lesieur.name/edit-atlas/).


-----


## International Version ##

Version: 1.0.0

NodeAtlas: 3.0.2

### Overview ###

EditAtlas is an example of content editing without a Back-office, with [NodeAtlas](https://node-atlas.js.org/english/). Easy to integrate, easy to edit! It allows:

 1. Editing any text, HTML tag group, or tag attribute in the client source.

 2. Editing with a character-by-character render of the final result in real time wherever the phrase is placed on the page.

 3. Propagating all changes to every page already open in users' browsers without reloading them.

 4. Changing the text from the server source (disables features 2 and 3).

 5. Running functions after a modification to re-render the result in real time (enables feature 4 and re-enables 2 and 3).

 6. Stacking and moving your edit areas in a window so you can always see your render.

 7. Switching to full-file mode to edit values that are not visible on the current page.

You can download this repository to test it or to integrate it into one of your [NodeAtlas](https://node-atlas.js.org/english/) or Node.js projects. This mechanism is currently used on [BookAtlas](https://github.com/MachinisteWeb/BookAtlas/).

A live example of this repository can be tested at [https://www.lesieur.name/edit-atlas/](https://www.lesieur.name/edit-atlas/). *The only difference from the code in this repository is that saving to the variation files of the live example has been disabled so that, when you reload your page, you get the test content back.*



### Usage ###

#### Value by value ####

Focus a page by clicking inside the display area and press « ctrl + s » to highlight every text area agreed to be editable. Click an element to bring it into the edit window.

#### By group of values ####

Focus as before and hold the « ctrl + s » keys down. Highlighted editable areas can be added to the edit window on click as long as you have not released « ctrl + s ».

#### All values ####

Complete step one on any value, then, in the content edit window, click « Contenu complet ». You will then have the full content of the `common` file shared by the site and of the `specific` file for this page available for editing.



### How does it work? ###

[NodeAtlas](https://node-atlas.js.org/english/) has two types of variation files that allow you, for a given template, to inject different content:

- a "common" file for all templates and
- "specific" files per template.

This is very convenient for producing the same HTML mockup page several times or for creating multilingual sites.



#### Without editing, as standard ####

In a standard context, with a configuration like this:

```js
{
	"controllersRelativePath": "controllers/",
	"controller": "common.js",
	"variation": "common.json",
	"routes": {
		"/": {
			"view": "index.htm",
			"variation": "index.json"
		}
	}
}
```

and by placing these variables in the common `common.json` variation file:

*common.json*

```js
{
	"text": "<p>A text in common.</p>",
	"liens": [{
		"url": "./",
		"description": "The link title in common.",
		"content": "The link content in common."
	}]
}
```

as well as these variables in a specific `index.json` file:

*index.json*

```js
{
	"texts": ["<p>A text in specific.</p>"],
	"lien": {
		"url": "./",
		"description": "The link title in specific.",
		"content": "The link content in specific."
	}
}
```

we are able to display them in the `index.htm` template like this:

```html
<?- common.text ?>
<a href="<?= common.liens[0].url ?>" title="<?= common.liens[0].description ?>">
	<?- common.liens[0].content ?>
</a>

<?- specific.texts[0] ?>
<a href="<?= specific.lien.url ?>" title="<?= specific.lien.description ?>">
	<?- specific.lien.content ?>
</a>
```

and the source code available in your browser for the address `http://localhost/` will be:

```html
<p>A text in common.</p>
<a href="./" title="The link title in common.">
	The link content in common.
</a>

<p>A text in specific.</p>
<a href="./" title="The link title in specific.">
	The link content in specific.
</a>
```



#### Editable content on the fly ####

By transforming the previous code into this:

```html
<?- eh(common, ['text','common.json']) ?>
<a href="<?- ea(common, ['liens[0].url','common.json','href']) ?>" title="<?- ea(common, ['liens[0].description','common.json','title']) ?>">
	<?- et(common, ['liens[0].content','common.json']) ?>
</a>

<?- eh(specific, ['texts[0]','index.json']) ?>
<a href="<?- ea(specific, ['lien.url','index.json','href']) ?>" title="<?- ea(specific, ['lien.title','index.json','title']) ?>">
	<?- et(specific, ['lien.content','index.json']) ?>
</a>
```

You will then get the following output in the HTML source:

```html
<div *attributes...*><p>A text in common.</p></div>
<a *attributes...* href="./" title="The link title in common.">
	<span *attributes...*>The link content in common.</span>
</a>

<div *attributes...*><p>A text in specific.</p></div>
<a href="./" title="The link title in specific.">
	<span *attributes...*>The link content in specific.</span>
</a>
```

We can then see that:

- The `eh` function (shortcut for `editHtml`, which also works) generates an extra `div` wrapping your render. This is a `block` type edit for editing large stretches of HTML.
- The `et` function (shortcut for `editText`, which also works) generates an extra `span` wrapping your render. This is an `inline` type edit for editing sentences, titles, menus, etc., any element that does not contain a `block` type tag.
- The `ea` function (shortcut for `editAttr`, which also works) generates extra attributes in the tag, but does not create a wrapping tag. This is reserved for editing a link, a title, an image, or even a class, etc.

We also notice that:

- For `editHtml`, `editText`, and `editAttr`, we no longer pass the variable but the object containing the variable. We pass as the first function argument the value to display/modify and as the second the JSON file in which the modification will be saved.

**From then on, our values are clickable after pressing the `ctrl + s` keys and editable in the edit window. Holding `ctrl + s` lets you edit several of them at once.**



#### Managing edit rights / no longer specifying a save file ####

Imagining that in your common controller you specify this:

```js
exports.changeVariations = function (next, locals, request) {
    var session = request.session;

    // Create variables set to false.
    locals.fs = false;
    locals.fc = false;

    // If the user has the right, we allow them to edit the files.
    if (session.hasPermissionForEdit) {
        // The specific file used to generate this view.
        locals.fs = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.routeParameters.variation;
        // The common file used to generate this view.
        locals.fc = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.webconfig.variation;
    }

    next();
};
```

you could control under which conditions a user can or cannot edit the text. A similar implementation runs in [BookAtlas](https://github.com/MachinisteWeb/BookAtlas/).

Thus the previous code could be written as follows with the injection of the `fs` and `fc` variables:

```html
<?- eh(common, ['text',fc]) ?>
<a href="<?- ea(common, ['liens[0].url',fc,'href']) ?>" title="<?- ea(common, ['liens[0].description',fc,'title']) ?>">
	<?- et(common, ['liens[0].content',fc]) ?>
</a>

<?- eh(specific, ['texts[0]',fs]) ?>
<a href="<?- ea(specific, ['lien.url',fs,'href']) ?>" title="<?- ea(specific, ['lien.title',fs,'title']) ?>">
	<?- et(specific, ['lien.content',fs]) ?>
</a>
```

In this case:

- if the user has the right, `fs` and `fc` provide the file names, and editing is possible;
- if the user does not have the right, `fs` and `fc` are `false` and editing is not allowed.

*Note: it is also necessary, in the Back-end part, to forbid saving to the JSON file in case a user tampers with the client code.*



#### Special case ####

Tags such as `<option>` cannot contain a child tag. Therefore, it is impossible to inject a value like this via `editText` (`et`):

```html
<select
	name="country">
	<option value=""><?- et(specific, ['fields.country.label', fs]) ?></option>
	<? for (var i = 0; i < specific.fields.country.list.length; i++) { ?>
		<option value="<? ... ?>"><?- et(specific, ['fields.country.list[' + i + '].text', fs]) ?></option>
	<? } ?>
</select>
```

The solution is to replace the content and the closing chevron of this type of tag with the `editAttr` (`ea`) function, with the value `$text` as the third parameter. In order to keep your editor's syntax highlighting intact, I advise you to close the tag as in the example below.

```html
<select
	name="country">
	<option value=""<?- ea(specific, ['fields.country.label', fs, '$text']) + "</option" ?>>
	<? for (var i = 0; i < specific.fields.country.list.length; i++) { ?>
		<option value="<?- ... ?>"<?- ea(specific, ['fields.country.list[' + i + '].text', fs, '$text']) + "</option" ?>>
	<? } ?>
</select>
```



#### Modification from the server source ####

Let us imagine the following value in the common variations file:

*common.json*

```js
{
	"titleArticle": "This article has no title"
}
```

This value is intercepted on the controller side like this:

*common.js*

```js
exports.changeVariations = function (next, locals) {
	var article;

	// Return information about an article from a value in the url.
	article = website.getArticle(/* Value in the url */);

	// If the article has a title, then we change the variations value "titleArticle".
	if (article.title) {
		locals.titleArticle = article.title;
	}

	next();
};
```

So that the render of this:

*index.htm*

```html
<?- et(common, ['articleTitle',fs]) ?>
```

is not what was in the variation file:

```html
This article has no title
```

but the article title:

```html
How to make a deaf person listen to reason?
```

If I ask to edit this value, I will have in my edit field the HTML source value "How to make a deaf person listen to reason?" instead of the value "This article has no title". Consequently, if I save, I will overwrite the original value in the variation file with the article title... not great.

What is needed is not the HTML file source but the JSON source. To request it directly from the server, a new parameter must be added.

*index.htm*

```html
<?- et(common, ['articleTitle',fc,true]) ?>
```

Thus, the edited value will indeed be "This article has no title". The flip side is that you will not see your modifications live; they will not be propagated to already open pages either.

You can do the same with specific variables, of course.

You can also do the same for `editText`, `editHtml`, and `editAttr` modifications:

*index.htm*

```html
<?- et(common, ['articleTitle',fc,true]) ?>
<?- eh(common, ['articleTitle',fc,true]) ?>
<a href="<?- ea(common, ['articleTitle',fs,'href',true]) ?>"></a>
```



#### Running functions in real time ####

Let us now imagine that you have the following value in the common variations file:

*common.json*

```js
{
	"code": "<pre class=\"prettyprint linenums\"><code class=\"lang-html\">var test = 'Hello World';</code></pre>"
}
```

and that you drop this value onto your render page:

*index.htm*

```html
<?- eh(common, ['code',fc]) ?>
```

Which displays in the source of your page on the client side:

```html
<pre class=\"prettyprint linenums\"><code class=\"lang-html\">var test = 'Hello World';</code></pre>
```

However, once the client JavaScript files have run, what is in the source no longer looks like that but like this:

```html
<pre class="prettyprint linenums prettyprinted">
	<ol class="linenums">
		<li class="L0">
			<code class="lang-js">
				<span class="kwd">var</span>
				<span class="pln"> test </span>
				<span class="pun">=</span>
				<span class="pln"> </span>
				<span class="str">'Hello World'</span>
			</code>
		</li>
	</ol>
</pre>
```

because you use `prettify.js` to make your code look nice.

If I ask to edit this value, I will have in my edit field the HTML source value modified by `prettify.js` instead of the server value. Consequently, if I save, I will overwrite the original value in the variation file with the new code... still not great.

We saw above that

*index.htm*

```html
<?- et(common, ['code',fc,true]) ?>
```

would fetch the original server value... but would not modify the live render.

Well, instead of passing `true`, pass JavaScript code that will run after each modification to render the result in real time!

```html
<?- et(common, ['code',fc,'prettyPrint()']) ?>
```

Thus, on each modification, `prettify.js` will be called again and will color the new value inserted into the DOM. Once validated, this same process will propagate to every open window in all other browsers.

You can still do the same with specific variables.

You can also do the same for `editText`, `editHtml`, and `editAttr` modifications:

*index.htm*

```html
<?- et(common, ['code',fc,'some javascript function']) ?>
<?- eh(common, ['code',fc,'some javascript function']) ?>
<a href="<?- ea(common, ['code',fs,'href','some javascript function']) ?>"></a>
```



#### DOM manipulation and editing capability ####

##### After an AJAX/Websocket response #####

Tags that are supposed to be editable are not if they arrived after the call to `website.editAtlas()`. To make them editable, simply run the `website.targetDataEditAtlas()` function in the AJAX/Websocket response.

##### After duplicating an editable tag (or several) #####

By duplicating an editable HTML element, or one containing editable elements that were present in the DOM when `website.editAtlas()` or `website.targetDataEditAtlas()` was called, you will lose the ability to edit the clone. To make it editable like the original, you must first clean it with `website.cleanDataEditAtlas($objectToClean)` to clean the object itself and/or all its child elements before injecting it into the DOM. Once that is done, you only need to run the `website.targetDataEditAtlas()` function.




### Integrate EditAtlas into your NodeAtlas website ###

Despite the number of files in this example, the useful core of EditAtlas for your own Node.js sites with [NodeAtlas](https://node-atlas.js.org/english/) fits in a few files.



#### Minimum configuration ####

To make EditAtlas work, you will need to enable the common variations file via `variation`. You will also need to enable the Back-end part with `controllersRelativePath` and the Node.js `socket.io` module. This repository gives a perfect example.



#### HTML interface ####

You will need to place, on every template containing the `editHtml`, `editText`, and `editAttr` editing functions, the following inclusion (normally just before the closing `body` tag, before your `script` tags):

```html
<? include partials/edit-atlas.htm ?>
```



#### Interface phrases ####

The interface itself is editable and its content is to be placed in the common variations file:

```js
{
	...,
	"editableArea": {
		"close": "Close",
        "wysiwyg": "(Editor)",
        "plainText": "(Source)",
        "dockLeft": "⇤",
        "dockRight": "⇥",
        "anchor": "<ins>⚓</ins><del>X</del>",
        "cancelUpdate": "Cancel",
        "sourceInfo": "This value comes from the server, a page reload may be necessary.",
        "title": "Content editing area",
        "next": "Continue before sending",
        "submit": "Modify"
    },
    ...
}
```



#### CSS styling ####

You will need, to style your edit window and highlight editable elements by holding « Ctrl + Alt + E », to inject the following CSS stylesheet:

```html
<link rel="stylesheet" type="text/css" href="stylesheets/edit-atlas.css" />
```



#### JavaScript interaction ####

To allow your popup to open, you will need to inject the following script:

```html
<script type="text/javascript" src="javascripts/edit-atlas.js"></script>
```

and run the following function in your page controller JavaScript:

```js
website.editAtlas();
```

*Note: currently depends on jQuery.*



#### Saving on the server side ####

Finally, in order to save your values in your variation file, you will need to call two functions in your common controller.

- To save the values and propagate them to every open window inside `io.sockets.on('connection', function (socket) { ... })`:

   ```js
    require('./modules/edit-atlas').sockets(socket, NA, true);
```

- Add, in the common controller function `changeVariations`, the paths to your variations and the editing functions:

   ```js
exports.changeVariations = function (next, locals) {
    var NA = this;

    locals.fs = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.routeParameters.variation;
    locals.fc = ((locals.languageCode) ? locals.languageCode + "/": "") + locals.webconfig.variation;

    locals = require('./modules/edit-atlas').setFilters(locals, NA);

    next();
};
```



##### Last things to do #####

- You must start the client JavaScript when the DOM is ready with

   ```js
website.editAtlas();
```




### Demo Mode ###

It is possible to disable saving to the variation files while still propagating changes to every open page. This is demonstration mode. For example with the following code:

```js
website.components.editAtlas.sockets(socket, NA, true, NA.webconfig._modeDemo);
```

and the following webconfig:

```js
{
	...
	"_modeDemo": true
	...
}
```

*Note*: If there is no fourth parameter, the values will indeed be saved.




### Disable the Front part ###

It is possible not to generate the tags used to allow the system to edit in real time. The mechanism will no longer work, but this is very useful for managing texts in the creation version with a local server, and for doing without it for the version generated with `--generate` and intended for external delivery.

```js
variations = website.components.editAtlas.setFilters(variations, NA, NA.webconfig._activateFront);
```

and the following webconfig for the server version:

```js
{
	...
	"_activateFront": true
	...
}
```

and the following webconfig for the generation version (using `--generate`):

```js
{
	...
	"_activateFront": false
	...
}
```

*Note*: If there is no third parameter, the extra tags will be generated.




### Using with ComponentAtlas ###

It is also possible to edit values in the components used by [ComponentAtlas](https://github.com/MachinisteWeb/ComponentAtlas) thanks to the exposed `path` variable. To expose this variable to components included in components, you must pass it as the third parameter `includeComponents('componentsPlaceholder', component, path)`.

To edit a component coming from the `specific` file, proceed as follows:

```html
<?- et(specific, [path + 'title', fs]) ?>
<?- eh(specific, [path + 'content', fs]) ?>
<?- ea(specific, [path + 'href', fs, 'href']) ?>
```

To edit a component coming from the `common` file, proceed as follows:

```html
<?- et(common, [path + 'title', fc]) ?>
<?- eh(common, [path + 'content', fc]) ?>
<?- ea(common, [path + 'href', fc, 'href']) ?>
```

Finally, if your component may come, depending on the case, from the `specific` file or from the `common` file, proceed as follows:

```html
<?- et(eval(component.variations), [path + 'title', eval(component.file)]) ?>
<?- eh(eval(component.variations), [path + 'content', eval(component.file)]) ?>
<?- ea(eval(component.variations), [path + 'href', eval(component.file), 'href']) ?>
```

By feeding your `variations` and `file` variables in the same place as, for example, `mainTag` (learn more on the [ComponentAtlas repository](https://github.com/MachinisteWeb/ComponentAtlas)).



### Run the website locally ###

To run the website locally, install the project dependencies. NodeAtlas 3.0.2 is declared in `package.json`:

```bash
npm install
```

Then start the development server:

```bash
node server.na
```

This command starts NodeAtlas with `webconfig.json`.

The website is available at the following address:

- *http://localhost:7774/edit-atlas/*

NodeAtlas 3.0.2 requires Node.js `^20.19.0`, `^22.13.0`, or `>= 24`.



### Same files, different configuration ###

You can start this project with another configuration file.

From the repository root:

```bash
npm start
```

This command runs `www.lesieur.name.edit.na`, which starts NodeAtlas with `webconfig.production.json`.

You can also target another webconfig, for example `webconfig.production.json`:

```bash
npx node-atlas --webconfig webconfig.production.json
```



### Online example ###

You can see this repository running at: [https://www.lesieur.name/edit-atlas/](https://www.lesieur.name/edit-atlas/).
