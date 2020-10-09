### Inclusión directa

En index.html añadir:

```html
<head>
    ...
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    ...
</head>
<body>
    ...
    <div class='app'>
        <!-- A partir de aquí insertamos el template -->
        <h1>
            {{msg}}  
        </h1>
    </div>
    ...
    <!--La última línea del body contiene la lógica de la app-->
   <script src="./app.js"></script>
</body>
```

En el archivo JavaScript instanciamos vue y le pasamos un objeto de propiedades que incluye datos y lógica de negocio

```javascript
const app = new Vue({
    el: '.app',
    data: {
        msg: 'Hellow World!',
    },
    methods: {},
    //funciones del ciclo de vida
    created(){
        console.log('Creado');
    },
    mounted(){
        //cuando se monta
    },
    ...
})
```

### Cli

Para aplicaciones complejas usar el cliente oficial, si no está instalado: ```npm install -g @vue/cli```

o ```yarn global add @vue/cli```

Una vez instalado para crear un proyecto: ```vue create mi-proyecto``` también puede utilizarse un cliente UI que se representará en el navegador por defecto mediante ```vue ui```. En ambos casos nos dará una serie de opciones de configuración como son la instalación del router, eslint, vuex, etc.
