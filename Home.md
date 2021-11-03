Welcome to the guia-de-desarrollo wiki!
BASE DE DATOS EN POSTGRES
1.Comenzamos yendo a la página https://www.postgresql.org/ y le damos click en Downdloads [No ser ansioso porque tiene su vuelta para saber qué descargar].
2.Elegimos la opción windows.
3.Esto nos lleva a otra página donde debemos dar click en "Downdload the installer".
4.Nos llevará a una tabla debemos escoger el Sistema Operativo y la versión.
5.Es recomendable elegir las penúltimas versiones de lo que se baje, a no ser que la última versión esté muy bien comprobada. Es decir, en el presente(nov-2021) la última versión que se muestra es la 14, y la anterior es la 13.4. (Yo escogí esta última- 13.4).
6.El archivo de descarga es un postgresql más pgAdmin 4 como gestor de BBDD.
7.Cuando se está instalando habrá dos preguntas que te hará el instalador. Primero te pedirá que crees una contraseña que te solicitará todas las veces que quieras manipular la base de datos. Esto da más seguridad, aunque se puede obviar el paso de la contraseña.
Lo segundo es que te preguntará por cuál puerto deseas que salga. Es preferible es que trae por defecto(5432).
Listo!
USO DE POSTGRES EN pgAdmin 4
El pgAdmin 4 que viene con el instalador de postgresql no estará como ícono en el desktop por tanto se lo puede buscar con el buscador de windows.
Abrimos psAdmin 4 y nos preguntará por la contraseña que nos pidió en el paso 7 anterior. Si no se generó contraseña, entonces no la pedirá.
En el panel de administración, en la parte superior izquierda hay un ícono de BBDD que dice Serves. Si se despliega eso veremos una base de datos que genera postgres por defecto. Pero nosotros generaremos la nuestra propia.
--->Creación de BBDD postgress en pgAdmin 4
1.Desplegamos el Server(1) que mencionamos anteriormente y nos posicionamos en donde dice "postgres".
2.Le damos click derecho y vamos hasta donde dice Query Tool.
3. Nos abrirá un panel a la derecha donde podemos escribir instrucciones en el lenguaje SQL.
4.Escribimos--> create database y el nombre que le queremos dar a nuestra BBDD. Por ejemplo si estoy trabajando en una aplicación de tienda online podríamos llamarlo ArtículosClientes(camel case).
5.Le damos al botón "play", que es un triángulo acostado, que se encuentra en la barra de herramienta, en la parte superior derecha, al lado de un botón de "stop"(cuadrado).
6.Una vez hecho el paso anterior nos saldrá abajo un mensaje que dice: Query returned successfully in (mostrará el tiempo que se tomó en crear la BBDD).
----> Busqueda de la Base de Datos creada
7.Posicionarse con click derecho sobre Databases que está en el panel de la izquierda y elegir la opción Refresh...
8.Una vez hecho esto, nos debería aparecer nuestra Base de Datos en algún lugar, con el nombre que los creamos, pero todo en minúsculas(por ser Base de Datos). Aparecerá con una cruz roja, pero una vez que hagamos click en ella se borrará y nos desplegará un cuerpo.
--------DEJAMOS ESTO POR UN RATO. ENSEGUIDA LO RETOMAMOS---------------------
CONFIGURACIÓN DEL PROYECTO DJANGO PARA UNIRLO A POSTGRES
1.Para esta altura nosotros como mínimo debemos tener las tablas creadas en nuestro models.py y configuradas en admins.py.
2. Nos posicionamos por consola en la carpeta de nuestro proyecto y escribimos: pip install psycopg2 (en caso que sea de entorno local nuestro proyecto. Si lo hacemos en un entorno virtual [pipenv] seguir los pasos en https://www.psycopg.org/docs/install.html).
3.Una vez instalado el pysopg2 abrimos el archivo settings.py (del proyecto) y configuramos lo siguiente:
3.a- En DATABASES ={
       'default': {
             'ENGINE': 'django.db.backends.postgresql_psycopg2', ---->(Se debe reemplazar lo que por defecto dice django:'django.db.backends.sqlite3')
             'NAME': 'articulosclientes', ---->(Aquí va el nombre de la BBDD que creamos en pgAdmin 4, todo en minúsculas. Se debe reemplazar lo que por defecto dice django: os.path.join(BASE_DIR, 'db.sqlite3').(A partir de acá también agregaremos al diccionario BATABASES lo siguiente)
            'USER': 'postgres' (Es el user por defecto en caso que no hayamos creado uno cuando configurábamos la instalación de postgresql)
            'PASSWORD': '********' (El password con el que entramos a pgAdmin en caso de haberlo creado)
            'HOST': '127.0.0.1' (Es el localhost)
            'DATABASE_PORT': '5432' (Puerto que nos da postgres por defecto)
    }
}
3.b- Guardamos todo lo configurado en settings.py y en consola hacemos la migración con: python manage.py makemigrations y luego python manage.py migrate.
---------------------------VOLVEMOS A pgAdmin 4--------------------------
1. Nos posicionamos en la tabla que creamos(articulosclientes, en la izquierda del panel). Click derecho y Refresh...
2. Vamos hasta Schemas, desplegamos la flecha. Vamos hasta Tables, desplegamos la flecha. Nos encontraremos con una serie de tablas generadas y entre ellas las que creamos en el models.py del proyecto.
3. Vamos a una de las tablas creadas en models.py, le damos click derecho y elegimos View/Edit Data y luego All Rows.
4. Por primera vez las tablas aparecerán vacías, pues no tienen datos aún cargados. Pero si aparecerán los campos que solicitamos que tenga cada una. 
5. Lo siguiente será cargar datos por consola.



 