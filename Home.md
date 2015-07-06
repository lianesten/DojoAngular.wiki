
var m = angular.module("modulo1",[]); //dentro de los corchetes se pasan las variables comaprtidas entre modulos<br />
angular.module("modulo1");//instanciar un modulo dentro de otro modulo
#Crear controlador
```
myApp.controller('NombreControlador',['$scope',function($scope){
$scope.lista=[{texto:"prueba1",seleccionado:true},{texto:"prueba2",seleccionado:false}];
}
```
#En el .html
```
<body ng-app="modulo1">
<div ng-controller="NombreControlador">
<ul>
<li>
<span>{{item.texto}}</span>
</li>
</ul>
```
