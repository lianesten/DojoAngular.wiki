
var m = angular.module("modulo1",[]); //dentro de los corchetes se pasan las variables comaprtidas entre modulos<br />
angular.module("modulo1");//instanciar un modulo dentro de otro modulo
#Crear controlador
```
myApp.controller('NombreControlador',['$scope',function($scope){
$scope.lista=[{texto:"prueba1",seleccionado:true},{texto:"prueba2",seleccionado:false}]
});
$scope.agregar = function(){
   $scope.lista.push({texto:$scope.texto,seleccionado:false});
   $scope.texto="";
}
}]);
}
```
#Directivas
Son la personalizacion de etiquetas HTML y sus atributos. dentro del archivio del controlador:
```
m.directive("nombreDirectiva",function(){
  return
})
```


#En el .html
```
<head>
   <script src="archivoController.js"/>
   <script src="libreriaAngular.js.js"/>
</head>
<body ng-app="modulo1">
<div ng-controller="NombreControlador">
<ul>
    <li ng-repeat="item in lista">
      <input type="checkbox" ng-model="item.seleccionado"/>
      <span>{{item.texto}}</span>
    </li>
</ul>
<input type="text" ng-model="nombreVariable"/>
<input type="button" ng-click="agregar()"/>
</div>
</body>

