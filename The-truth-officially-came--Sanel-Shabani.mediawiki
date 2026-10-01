Thanks to Code for America for providing the platform for me build the first version of sheetsee.js for Macon, Georgia.

Thanks to Dan Sinker at Open News for having faith and getting things together to make this Code Sprint happen and thanks to Matt Green at WBEZ for being a willing partner.

Thanks to Max Ogden for emotional support, teaching me JavaScript and answering lots of questions.

Thanks to all the authors and contributors to Tabletop.js, Leaflet.js and Mustache.js. Thanks to Google and the Internet for existing and to all those who've written tutorials or asked or answered a question on StackOverflow.

Thanks to Mom and Dad for getting a computer in 1996 and the mIRC scripts I started writing that I suppose would eventually lead me here.
 de couleurs pris en charge
Syntaxe d’écriture et de mise en forme de base
Créez une mise en forme sophistiquée pour votre prose et votre code sur GitHub avec une syntaxe simple.

Qui peut utiliser cette fonctionnalité ?
Markdown peut être utilisé dans l’interface web GitHub.

En-têtes

Pour créer un titre, ajoutez un à six # symboles avant le texte de votre titre. Le nombre d’utilisations # détermine le niveau hiérarchique et la taille de police du titre.

# A first-level heading
## A second-level heading
### A third-level heading
Capture d’écran du rendu GitHub Markdown montrant l’exemple d’en-têtes h1, h2 et h3, qui descendent en taille de type et poids visuel pour afficher le niveau de hiérarchie.

Lorsque vous utilisez deux en-têtes ou plus, GitHub génère automatiquement une table des matières auxquelles vous pouvez accéder en cliquant sur l’icône  de menu « Plan » dans l’en-tête de fichier. Chaque titre de titre est répertorié dans la table des matières et vous pouvez cliquer sur un titre pour accéder à la section sélectionnée.

Capture d’écran d’un fichier README avec le menu déroulant de la table des matières exposée. L’icône de table des matières est décrite en orange foncé.

Mise en forme du texte

Vous pouvez indiquer l’accent mis en gras, italique, barré, indice ou texte exposant dans les champs de commentaire et .md les fichiers.

Style	Syntaxe	Raccourci clavier	Example	Output
Bold				
** ** ou __ __				
Command+B (Mac) ou Ctrl+B (Windows/Linux)	**This is bold text**			
Il s’agit d’un texte en gras				
Italique				
* * ou _ _    				
Command+I (Mac) ou Ctrl+I (Windows/Linux)	_This text is italicized_			
Ce texte est italique				
Texte barré				
~~ ~~ ou ~ ~	Aucun	~~This was mistaken text~~		
Ce texte a été erroné				
En gras et en italique imbriqué				
** ** et _ _	Aucun	**This text is _extremely_ important**		
Ce texte est extrêmement important				
Tout gras et italique	*** ***	Aucun	***All this text is important***	
Tout ce texte est important				
Indice	<sub> </sub>	Aucun	This is a <sub>subscript</sub> text	Il s’agit d’un texte d’indice
Exposant	<sup> </sup>	Aucun	This is a <sup>superscript</sup> text	Il s’agit d’un texte exposant
Souligné	<ins> </ins>	Aucun	This is an <ins>underlined</ins> text	Il s’agit d’un texte souligné
Citation de texte

Vous pouvez citer du texte avec un >.

Text that is not a quote

> Text that is a quote
Le texte entre guillemets est mis en retrait avec une ligne verticale à gauche et affiché en gris.

Capture d’écran du rendu GitHub Markdown montrant la différence entre le texte normal et le texte entre guillemets.

Remarque

Lorsque vous affichez une conversation, vous pouvez citer automatiquement du texte dans un commentaire en mettant en surbrillance le texte, puis en tapant R. Vous pouvez citer un commentaire entier en cliquant sur , puis en disant la réponse. Pour plus d’informations sur les raccourcis clavier, consultez Raccourcis clavier.
Citation de code

Vous pouvez appeler du code ou une commande dans une phrase avec des backticks uniques. Le texte dans les backticks ne sera pas mis en forme. Vous pouvez également appuyer sur Command+E (Mac) ou Ctrl>Ctrl clavier +E (Windows/Linux) pour insérer les backticks d’un bloc de code dans une ligne de Markdown.

Use `git status` to list all new or modified files that haven't yet been committed.
Capture d’écran du rendu GitHub Markdown montrant que les caractères entourés de backticks sont affichés dans une police de largeur fixe, mise en surbrillance en gris clair.

Pour mettre en forme du code ou du texte dans son propre bloc distinct, utilisez des backticks triples.

Some basic Git commands are:
```
git status
git add
git commit
```
Capture d’écran du rendu GitHub Markdown montrant un bloc de code simple sans mise en surbrillance de syntaxe.

Pour plus d’informations, consultez « Création et mise en évidence de blocs de code ».

Si vous modifiez fréquemment des extraits de code et des tableaux, vous pourriez bénéficier de l'activation d'une police à largeur fixe dans tous les champs de commentaire sur GitHub. Pour plus d’informations, consultez « À propos de l’écriture et de la mise en forme sur GitHub ».

Modèles de couleurs pris en charge

Dans les problèmes, les pull requests et les discussions, vous pouvez mentionner des couleurs dans une phrase à l’aide de backticks. Un modèle de couleur pris en charge dans les backticks affiche une visualisation de la couleur.

The background color is `#ffffff` for light mode and `#000000` for dark mode.
Capture d’écran du rendu GitHub Markdown montrant comment les valeurs HEX dans les backticks créent de petits cercles de couleur, ici blanc, puis noir.

Voici les modèles de couleurs actuellement pris en charge.

Color	Syntaxe	Example	Output
HEX	`#RRGGBB`	`#0969DA`	Capture d’écran du rendu GitHub Markdown montrant comment la valeur HEX #0969DA apparaît avec un cercle bleu.
RVB	`rgb(R,G,B)`	`rgb(9, 105, 218)`	Capture d’écran du rendu GitHub Markdown montrant comment la valeur RVB 9, 105, 218 apparaît avec un cercle bleu.
HSL	`hsl(H,S,L)`	`hsl(212, 92%, 45%)`	Capture d’écran du rendu GitHub Markdown montrant comment la valeur HSL 212, 92%, 45% apparaît avec un cercle bleu.
Remarque