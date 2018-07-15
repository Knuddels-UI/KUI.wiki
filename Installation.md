# Installation

Um `KUI` zu verwenden, [downloade](https://github.com/Knuddels-UI/KUI/releases) die aktuellste Version von `KUI` und lade diese in deinem `/shared/` Ordner in Knuddels hoch.

# Quick Start

Nach dem du `KUI` heruntergeladen und auf deinem FTP-Server im `/shared/` Ordner hochgeladen hast, brauchst du in deiner App lediglich nur noch `KUI` mit `require` einbinden:

> require('/shared/com.knuddels.ui/index.js');

Jetzt kannst du loslegen!

Jede Componente, die du verwenden willst, musst du zuvor importieren:

> const Popup = import('Popup');

Ein simples Beispiel eines Popups findest du hier:

```
!javascript
'use strict';

// Binde KUI ein...
require('/shared/com.knuddels.ui/index.js');

// Importiere die Componente "Popup"
const Popup = import('Popup');

const App = (new function AppContainer() {
	this.onUserJoined = function(user) {
		// Erstelle ein Popup und sende es zu dem Nutzer, der den Channel betritt...
		var win = new Popup();
		win.open(user);
	};
}());
```