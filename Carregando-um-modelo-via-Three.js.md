# Carregando um modelo via Three.js

Para carregar um modelo é relativamente simples, mas é visível que muitas pessoas acabam por terem um pouco de dificuldade (nós tivemos). O código mostra como carregar um arquivo .obj:

```javascript
// Load a model and add it to the scene
var objloader = new THREE.OBJLoader();
objloader.load(
	// Caminho do objeto a ser carregado
	'obj/knuckles/Knuckles.obj',

	// Função executada após o objeto ser carregado
	function(object){
	        object.traverse(function (child) {
                        if (child instanceof THREE.Mesh) {
                                child.material = material;
                        }
                });
		scene.add(object);	
	},

	// Funcção executada enquando o objeto é carregado
	function (xhr) {
		console.log((xhr.loaded/xhr.total*100) + '% loaded');
	},

	// Função executada quando ocorre um erro ao carregar oobjeto
	function (error) {
		console.log('An error happened');
	}
);
```
Nesse projeto está sendo disponibilizada o arquivo OBJLoader.js na pasta JS, mas caso contrário seria necessário baixá-lo no site do [Three.JS](https://threejs.org/).


