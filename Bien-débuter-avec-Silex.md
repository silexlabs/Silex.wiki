> Ce tutorial a été débuté par [@jeff3211](https://github.com/jeff3211) [](https://github.com/silexlabs/Silex/issues/274)

Cet article a besoin de captures d'écrans et de ré écriture. Connectez-vous et cliquer sur "Editer" pour contribuer. [Demander de l'aide](https://github.com/silexlabs/Silex/issues)

## A propos de Silex

Silex est un outil de création de page web statique, que tout le monde peut utiliser afin de créer des pages 

La page est composée de blocs :

* Blocs de texte
* Bloc de photos
* Bloc d'images
* Bloc contenant directement du code HTML
* Bloc conteneur

Vous pourrez retrouvez tout ces blocs dans l'onglet Insertion 

**Voir [cette section à propos de l'interface utilisateur](Silex UI).**

## Texte

Pour commencer, appuyer sur l'onglet Insertion et choisissez avec quoi vous voulez commencer... Le texte peut par exemple être crée directement dans l'outil de construction en insérant un élément de texte. Vous écrivez votre texte dans la fenêtre qui apparaît. Une petite boîte de dialogue va apparaître sur la page, intitulé "new text box". 

Il s'agit d'un texte que vous pourrez déplacer. Cliquez sur le centre de l'élément, déplacer le à l'endroit souhaité puis agrandissez le à la taille désiré. Afin de l'agrandir, déplacez votre curseur en bas à droite de l'élément, puis cliquer et maintenez votre clic, et augmenter le à la taille désiré. Ensuite, double cliquer au milieu de l'élément et la fenêtre d'édition de texte va apparaître avec un texte déjà pré défini. Effacer ce texte, puis en haut de la fenêtre, sélectionnez la taille désiré, la police et d'autres attributs pour votre texte avant de commencer.

Vous pouvez rajouter autant d'éléments désiré, à la taille désiré, et vous pouvez les déplacer comme bon vous semble juste en les glissant/déposant. Si vous mettez une taille trop petit, le texte pourrait être caché. Afin d y remédier, ré-agrandissez simplement la boîte.

## Graphique

Ajouter du texte est plutôt simple, mais vous voulez ajoutez une photo ou un graphique non ? OK, mais vous ne pouvez pas! Pas encore en tout cas! Premièrement l'éditeur web a besoin d'avoir accès à vos fichiers, quelque part où vos textes et vos graphiques peuvent être sauvegardés. Deux solutions s'offrent à vous: Dropbox, ou FTP. Si vous savez ce qu'est FTP, alors vous n'avez probablement pas envie d'y mettre le nez puisque vous avez probablement un nom de domaine, un hébergeur configuré et des fichiers transférés en vrac sur l'espace serveur que vous avez achetez pour votre site internet. Si vous ne savez pas ce qu'est FTP, relisez la phrase au dessus puisque je viens de vous l'expliquer dans les grandes lignes. Si vous n'avez d'espace web, vous n'avez probablement jamais utilisé un FTP (File Transfer Protocol = Protocole de transfert de fichiers) FTP vous permet de déplacer des dossiers sur un serveur. C'est comme si vous copiez votre dossier image sur un autre disque dur ou sur une autre clé USB. D'habitude vous devez déplacez un fichier à la fois quand vous les uploader sur le serveur, mais avec FTP vous pouvez juste déplacer un dossier entier plein de fichiers en une opérations. Mais si vous n'avez nulle part ou les stockés, alors quoi? Dropbox vous donne un endroit pour stockés ces fichiers et l'éditeur web va pouvoir y avoir accès. Allez sur Dropbox pour en savoir plus, et créez votre compte gratuitement. Vous pouvez y stocker 2Gb gratuitement. Vous pouvez appliquez une protection par mot de passe sur vos fichiers qui seront cryptés sur le serveur, mais vous pouvez y avoir accès depuis n'importe quel appareil connecté à Internet capable de vous connectez à votre compte. Grande révélation: je ne possédais pas de compte DropBox jusqu'à (aujourd'hui donc...) que je commence à utiliser Silex.

Une fois que vous avez créez votre compte DropBox, un fichier d'installation vous sera mis à disposition, téléchargez le, installez le, et un nouveau "drive" sera crée sur votre ordinateur, sauf qu'il résidera physiquement sur le  "cloud" et non sur votre disque dur. Ceci, est d'ailleurs un super endroit pour stocker pleins de choses sans lesquelles vous ne pouvez pas vivre dans le cas ou vous perdez votre ordinateur. Copiez simplement les fichiers que vous désirez sur votre nouveau "drive" nommé Dropbox. Une fois que toutes vos photos ou graphiques que vous vouliez pour votre site sont sur DropBox vous pouvez les utilisez sur l'éditeur web. (N'oubliez pas la limite de 2Gb!)

Insertion -> Image, puis sélectionnez Dropbox (PAS FTP), si vous êtes déjà connecté sur votre compte DropBox, une fenêtre va s'ouvrir avec les fichiers que vous avez copiez sur DropBox. Cliquez sur celle que vous voulez et elle apparaitra sur la page, déplacez la à l'endroit souhaité. Si vous avez besoin de la redimensionner, vous pouvez étirez les bordures comme un élément text, ou utilisez l'éditeur Silex( que je n'ai pas encore utilisé, donc je ne peux pas l'expliquer...). Si vous cliquez sur la selection et qu'il semble que rien ne se passe, c'est que vous n'avez pas sélectionné une image. Si votre photo photo, image ou graphique est trop large, il faudra la redimensionner. Encore une fois, vous pouvez essayez avec l'outil d'édition Silex, 
ou redimensionner votre image en utilisant votre programme d'édition d'image favoris. 

## Et plus...

Je ne vais pas vous expliquez ce qu'est un élément HTML... Si vous savez ce que c'est, Vous ne lirez pas ! But just for those of you who wanted to know, if you wanted to link to another website, a photo that already is hosted somewhere online, or embed a You-Tube video into your page, the HTML block is what you need to use for that. You'll need to know HTML programming language, or know how to copy embed code into the block to make it work... That's too much information for this simple tutorial to contain, but sources exist where you can learn more, search in google for HTML coding tutorials. Or simply use [embed.ly](http://embed.ly/) to create an embed code.

Now you know how to create a basic web page with text, graphics and photos using Silex. Don't forget to save your creation in your dropbox folder before you close the browser tab, or window you're working in, or all your effort will disappear into cyberspace! Save the file with the name you want (avoid accents and strange characters). Once it's saved in dropbox, you can preview it! No one else can see it yet.... You'll need a domain name, server space from a web host and a hosting account for that (see this [issue about publishing your site online](https://github.com/silexlabs/Silex/issues/238)), then you can learn more about FTP where you'll transfer your saved page and all the graphics you used from dropbox to the web host's server... If you built multiple pages, you'll upload them all, that's how you'll "go live online" with your creation.