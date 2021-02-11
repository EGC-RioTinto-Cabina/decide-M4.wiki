# Aclaraciones iniciales
* Como puede comprobarse, se ha creado un repositorio nuevo específico para este milestone debido a varios fallos con el anterior. Para ver los enlaces del anterior milestone, puede acceder a la sección [Enlaces de interés](https://github.com/EGC-RioTinto-Cabina/decide-M4/wiki/Portada#enlaces-de-inter%C3%A9s) de la portada. Es por ello que algunos datos (como el número de commits) no se verán reflejados completamente en este repositorio y en su lugar habrá que visualizar los datos de ambos si quieren constatarse.
* Como puede verse en la sección [Miembros del equipo](https://github.com/EGC-RioTinto-Cabina/decide-M4/wiki/Portada#miembros-del-equipo) de la portada, nuestro compañero José Joaquín ha recibido un 0 en cuanto al nivel de implicación debido a que declaró 6 días antes de la entrega que no se presentaría a este milestone ya que quería priorizar otras asignaturas antes que esta.
* Aunque ya se indica en su sección [Integración con otros equipos](https://github.com/EGC-RioTinto-Cabina/decide-M4/wiki/Documento-del-proyecto/_edit#integraci%C3%B3n-con-otros-equipos), cabe destacar que se intentó por todos los medios la colaboración con el resto de grupos y solamente cambiamos a la modalidad Single una vez el profesor nos confirmó que lo hiciéramos cuando le explicamos la situación.
* Debido a algunas dificultades con el sistema usado, la integrante del equipo Laura Portillo se ha visto obligada a realizar una cantidad de commits innecesaria en circunstancias normales, por lo que solo se le constarán en la sección [Indicadores del proyecto](https://github.com/EGC-RioTinto-Cabina/decide-M4/wiki/Documento-del-proyecto#indicadores-del-proyecto) los que consideramos que deberían haber sido efectivos.
* Se ha seguido la integración con Travis durante todo el milestone, pero en la última parte al realizar el despliegue en heroku ciertos test han fallado. Desconocemos el motivo porque hasta ese momento funcionaba y, de nuevo, hemos cumplido con la integración, pero como no sabíamos paliar ese error hemos tenido que dejarlo finalmente y de ahí que la rama master tenga la revisión de travis fallida. Adjunto un par de imágenes como prueba de que hemos cumplido con la integración durante todo el milestone salvo en ese caso.


![Imagen de prueba ejecutada](https://fotos.subefotos.com/1dd49ce2197330f362caaa9808989063o.png)
![Ramas analizadas](https://fotos.subefotos.com/ecbdc2c039a84fe14ba2e6bd4aef2316o.png)
## Resumen ejecutivo


### Milestone 3: 

Alejandro y David: Se han encargado de modificar el css en general de la página, además de implementar un sistema guiado para votar. También han implementado un registro y login propios y la posibilidad de hacer peticiones de usuarios para ser censados.

Elena y Laura: Lectura de json, parseo de fecha y hora de votaciones, implementación de votación de tipo si/no y multirespuestas en la página de cabina. También han creado la página de confirmación de la votación y añadido la traducción de la página.

Álvaro: Creación de cliente de escritorio en PyCharm utilizando GTK+ 3, colaboración con el desarrollo de la multirespuesta, creación de una ventana "About" del grupo y Documentación.

José Joaquín: Template de un about us y Documentación.

### Milestone 4:

David: Se ha encargado de actualizar el nuevo repositorio de GitHub con el contenido desarrollado en el Milestone 3, de la integración de Travis en el proyecto y el despliegue de éste en Docker.

Alejandro: Se ha encargado de actualizar el nuevo repositorio de GitHub con el contenido desarrollado en el Milestone 3, y del desarrollo de la cabina de votación de multirespuesta. 

Álvaro: Se ha encargado de mejorar la funcionalidad de la cabina de votación desarrollada en un cliente de escritorio.

Laura y Elena: Se han encargado de actualizar los modelos de votación para su buen uso desde cabina, desarrollar la cabina de votación para votaciones de tipo si/no, y despliegue en Heroku.

Todos: Llegamos al acuerdo de hacer un buen desarrollo de la documentación del proyecto entre todos.
***

### Indicadores del proyecto
Los commits e issues han sido obtenidos mediante la propia información que ofrece github en sus secciones de Insights e Issues respectivamente, mientras que para el número de horas y líneas de código se ha hecho una aproximación de lo que creemos que puede haberse dado.

Miembro del equipo | Horas| Commits | LoC | Test | Issues | Nivel de Implicación | Incremento |
-------------------|------|---------|-----|------|--------|----------------------|--------------
Alférez Richarte, Álvaro Jesús| 72 | 21 | 510 | 6 | 16 | Intermedio | **M3:**Desarrollo del entorno de escritorio el cuál incluye log in, comprobaciones de acceso y la muestra de las preguntas **M4:**Actualización del cliente de escritorio para el uso con API, implementación de muestra de preguntas con la API, envio de votaciones y realización de tests para el cliente de escritorio.
Cáceres Romero, David |75 |22 |380 |6 |18  |  Asistencia | **M3:** Implementados los HTML de las vistas de registro, welcome, Log-In, petición de censo para usuarios y cancelación de peticiones para administradores, además de la creación de los documentos CSS correspondientes a dichas vistas. **M4:** Integración con Travis y Codacy y despliegue en Docker.
España González, Elena |80 |19 |260 |5  |8  | Organización | Parseo de json de preguntas, implementación de votación de tipo si/no y multirespuestas en la página de cabina. Página de confirmación de la votación y planteada la traducción de la página.
González Martín, Alejandro |65 |15 |290 |6 |16  | Asistencia | **M3:** Implementados los HTML de las vistas de registro, welcome, Log-In, petición de censo para usuarios y cancelación de peticiones para administradores, además de la creación de los documentos CSS correspondientes a dichas vistas. **M4:** Implementación de cabina para votación multirrespuesta.
Portillo Soler, Laura nivel |85|20 |250 |5 |12  | Organización |**M3:** Parseo de json de preguntas, implementación de votación de tipo si/no y multirespuestas en la página de cabina. Página de confirmación de la votación y planteada la traducción de la página. **M4:** Implementación de cabina para votación si/no, cambios en modelos de votación y despliegue en Heroku.
Rojas Romero, José Joaquín nivel | 12 | 4 | 60 | 0 |2 | Asistencia | Página "About" con información a cerca del proyecto y documentación.
**TOTAL** | 389 | 101 | 1.750 | 28 | 72

***

### Integración con otros equipos

### Milestone 3:

Equipos con los que se ha integrado: 
* [RioTinto-PostProcesado](https://github.com/RioTinto-PostProcesado/decide)
* [EGC-RioTinto-Visualizacion](https://github.com/EGC-RioTinto-Visualizacion/decide) 
* [RioTinto-Votaciones](https://github.com/RioTinto-Votaciones/decide)

Por problemas con el equipo de RioTinto-Votaciones no hemos podido realizar la integración continua dada la falta de comunicación y el impedimento de la no realización de su trabajo a tiempo.

### Milestone 4:

Dados los diversos problemas que nos causó la integración con otros equipos en el milestone anterior, hemos decidido presentarnos a este milestone como un equipo independiente, teniendo a su vez un miembro menos, ya que éste decidió abandonar el desarrollo del proyecto por motivos personales.

***

### Descripción del sistema 
El proyecto Decide-Single-Tinto-Cabina consiste en la interfaz del sistema de votaciones electrónico Decide. Este sistema nos facilita la recogida de información y la disponibilidad de realizar votaciones en cualquier dispositivo, ya sea accediendo desde un navegador web o desde la aplicación Decide Desktop en el escritorio. El sistema facilita dos tipos principales de votaciones:

* Votación multirrespuesta: Estas votaciones pueden contener entre una a varias respuesta en una misma pregunta. Se pretende facilitar la recogida de información y su posterior procesado con este tipo de votaciones a la vez que se crean votaciones mas completas y dinámicas.
* Votación Si/No: Votaciones de respuesta dual la cuál nos permite hacer preguntas más concretas con una respuesta acotada.

Para facilitar el acceso a estas votaciones se ha desarrollado un cliente de escritorio y se han implementado una serie de funcionalidades en el sistema actual. Por un lado, el cliente de escritorio esta pensado para el uso en cabinas de votación con la posibilidad de la implementación en un equipo de uso privado. Este cliente nos permitirá acceder a una votación introduciendo nuestros datos en un formulario de verificación. Se comprobará el acceso a la votación y si ya se ha realizado o no el voto con el usuario introducido. Una vez entremos en la votación, se nos mostrarán las diferentes preguntas y opciones las cuales podremos enviar una vez cumplimentadas. En cuanto las funcionalidades introducidas en el sistema actual se encuentran las siguientes:

* Se ha actualizado el diseño del CSS para hacer la aplicación más atractiva e intuitiva.
* Se ha mejorado el proceso de votación, añadiendo varias vistas para que resulte en un proceso guiado para el usuario.
* Se facilita acceso a un login y registros propios para mayor comodidad del usuario.
* La posibilidad de realizar una petición para participar en una votación, la cuál se mostrará al usuario administrador en un listado para su aprobación y posterior tratamiento.
* Acceder a un panel con todas las votaciones disponibles para el usuario conectado actualmente, el cuál permitirá redirigir al usuario conectado a la votación seleccionada y continuar con el proceso de votación.
* Se facilita una página de about en la cuál mostrar toda la información relevante del proyecto así como de sus miembros.
* El propio cliente de escritorio.

### Actualización del CSS
Gracias al servicio ofrecido por la biblioteca de Bootstrap se ha podido mejorar la calidad del CSS de la página para que resulte más atractiva para el usuario. En concreto, este incremento ha afectado al archivo style.css y a los templates:
```.wrapper {
    display: flex;
    align-items: center;
    flex-direction: column; 
    justify-content: center;
    width: 100%;
    min-height: 100%;
    padding: 20px;
  }

  #contenido {
    -webkit-border-radius: 10px 10px 10px 10px;
    border-radius: 10px 10px 10px 10px;
    background: #fff;
    padding: 20px;
    width: 90%;
    max-width: 450px;
    position: relative;
    padding: 30px;
    -webkit-box-shadow: 0 30px 60px 0 rgba(0,0,0,0.3);
    box-shadow: 0 30px 60px 0 rgba(0,0,0,0.3);
    text-align: center;
  }

  .fadeInDown {
    -webkit-animation-name: fadeInDown;
    animation-name: fadeInDown;
    -webkit-animation-duration: 1s;
    animation-duration: 1s;
    -webkit-animation-fill-mode: both;
    animation-fill-mode: both;
  }
  
  @-webkit-keyframes fadeInDown {
    0% {
      opacity: 0;
      -webkit-transform: translate3d(0, -100%, 0);
      transform: translate3d(0, -100%, 0);
    }
    100% {
      opacity: 1;
      -webkit-transform: none;
      transform: none;
    }
  }
```
Y para poder usarse en los templates se recurre a estas líneas:
```
        <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
	<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap-theme.min.css">
	<link rel="stylesheet" href="{% static 'css/style.css' %}">
	<link href="//fonts.googleapis.com/css?family=Lobster&subset=latin,latin-ext" rel="stylesheet" type="text/css">
```


Como vemos recurrimos al servicio online de bootstrap en lugar de a una copia local con el peligro de que si la página de bootstrap cae este servicio dejará de estar disponible. Inicialmente se pensó en dejar los archivos de bootstrap en el propio código pero codacy lo marcaba como un fallo fatal y por ello no se ha realizado finalmente.

### Sistema guiado
El sistema guiado de votación consiste esencialmente en una facilitación para el usuario a la hora de ejercer su voto. Estas facilidades se traducen en: 

Tablas en las que poder ver las votaciones disponibles:

```
def ultimasVotaciones():
	listaVotaciones = []
	totalVotaciones = Voting.objects.all().filter(end_date__isnull=True).order_by('-start_date')
	for v in totalVotaciones:
		listaVotaciones.append(v)
	return listaVotaciones
```

Tablas en las que poder ver las votaciones en las que un usuario ha sido censado:

```
def listaCensadaIds(user_id):
	listaCensadaIds = []
	totalListaCensada = Census.objects.all().filter(voter_id=user_id)
	if totalListaCensada.count() != 0:
		for c in totalListaCensada:
			listaCensadaIds.append(c.voting_id)

	return listaCensadaIds

def votacionesPorUsuario(votacionesId, user_id):
	listaVotaciones = []
	totalVotaciones = Voting.objects.all().filter(id__in=votacionesId, end_date__isnull=True)
	for v in totalVotaciones:
		votos = Vote.objects.filter(voting_id=v.id, voter_id=user_id)
		if votos.count() == 0:
			listaVotaciones.append(v)
	
	return listaVotaciones
```

Formulario de Login:

```
def loginPage(request):
	    if request.user.is_authenticated:
		    return redirect('welcome')
	    else:
		    if request.method == 'POST':
			    username = request.POST.get('username')
			    password = request.POST.get('password')

			    user = authenticate(request, username=username, password=password)

			    if user is not None:
				    login(request, user)
				    return redirect('welcome')
			    else:
				    messages.info(request, 'Usuario o contraseña incorrectos')

		    context = {}
		    return render(request, 'booth/login.html', context)
```

Formulario de Registro:

```
def registerPage(request):
	if request.user.is_authenticated:
		return redirect('welcome')
	else:
		form = CrearUsuario()
		if request.method == 'POST':
			form = CrearUsuario(request.POST)
			if form.is_valid():
				form.save()
				user = form.cleaned_data.get('username')

				return redirect('login')

		context = {'form':form}
		return render(request, 'booth/register.html', context)

```

### Peticiones para ser censado
Estas peticiones consisten en un formulario que cualquier persona registrada en la página puede realizar para que un administrador pueda comprobarlas y decidir si admitir o no tales demandas. Los métodos de los que se vale son los clásicos Create, Show y Delete.

```
@login_required(login_url='login')
def deletePeticion(request, pk):
	if not request.user.is_superuser:
		return HttpResponseForbidden()
	else:
		peticion = PeticionCenso.objects.get(id=pk)
		if request.method == "POST":
			peticion.delete()
			return redirect('peticionCensoAdmin')

	context = {'item':peticion}
	return render(request, 'booth/deletePeticion.html', context)

def peticionCensoUsuario(request):
	tienePeticion = restriccionPeticion(request.user.id)
	if not request.user.is_authenticated:
		    return redirect('login')
	else:
		form = PeticionForm()
		if request.method == 'POST':
			form = PeticionForm(request.POST)
			if tienePeticion == True:
				messages.error(request, "Tienes una peticion pendiente")
			else:
				if form.is_valid():
					obj = form.save(commit=False)
					obj.user_id = request.user.id
					obj.save()

				return redirect('welcome')

	context = {'form':form}
	return render(request, 'booth/peticionCensoUsuario.html', context)

@login_required(login_url='login')
def peticionCensoAdmin(request):
	context = {}
	if not request.user.is_superuser:
		return HttpResponseForbidden()
	else:
		listaUltimasPeticiones = []
		listaUltimasPeticiones = ultimasPeticiones()
		context = {'allPeticiones':listaUltimasPeticiones, 'listaVacia':False}
		if len(listaUltimasPeticiones) == 0:
			context['listaVacia'] = True
		return render(request, "booth/peticionCensoAdmin.html", context)
```
# Vista de cabina

La clase BoothView de views.py se ha actualizado para poder recibir los datos de votaciones adecuadamente
```
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        vid = kwargs.get('voting_id', 0)
        user_id = getUsuario(self)
        listaCenso = listaCensadaIds(user_id)
        if vid in listaCenso:
            context['voted'] = checkUsuarioVoto(vid, user_id)
            v = Vote.objects.create(voting_id=int(vid), voter_id=int(user_id))
            try:
                r = mods.get('voting', params={'id': vid})

                # Casting numbers to string to manage in javascript with BigInt
                # and avoid problems with js and big number conversion
                for k, v in r[0]['pub_key'].items():
                    r[0]['pub_key'][k] = str(v)

                    # context['voting'] = json.dumps(r[0])
                    context['voting'] = r[0]
            
            except:
                raise Http404

            context['KEYBITS'] = settings.KEYBITS
            if(context['voting']['start_date']):
                context['voting']['start_date'] = self.format_fecha(context['voting']['start_date'])
            if(context['voting']['end_date']):
                context['voting']['end_date'] = self.format_fecha(context['voting']['end_date'])

        return context
```

Por otra parte para poder comprobar si un usuario ha votado en una votacíon concreta hemos añadido el siguiente código

```
def checkUsuarioVoto(votacionesId, user_id):
    a = False
    numVoto = Vote.objects.filter(voting_id=votacionesId, voter_id=user_id).count()
    if numVoto != 0:
        a = True
    return a    

```
# Voting view

Para poder especificar el tipo de votación como si/no o múltiple se ha añadido la variable type al subsistema de votaciones
```
class VotingView(generics.ListCreateAPIView):
    queryset = Voting.objects.all()
    serializer_class = VotingSerializer
    filter_backends = (django_filters.rest_framework.DjangoFilterBackend,)
    filter_fields = ('id', )

    def get(self, request, *args, **kwargs):
        version = request.version
        if version not in settings.ALLOWED_VERSIONS:
            version = settings.DEFAULT_VERSION
        if version == 'v2':
            self.serializer_class = SimpleVotingSerializer

        return super().get(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        self.permission_classes = (UserIsStaff,)
        self.check_permissions(request)
        for data in ['name', 'desc', 'type', 'question', 'question_opt']:
            if not data in request.data:
                return Response({}, status=status.HTTP_400_BAD_REQUEST)

        question = Question(desc=request.data.get('question'))
        question.save()
        for idx, q_opt in enumerate(request.data.get('question_opt')):
            opt = QuestionOption(question=question, option=q_opt, number=idx)
            opt.save()
        voting = Voting(name=request.data.get('name'), desc=request.data.get('desc'), type=request.data.get('type'),
                question=question)
        voting.save()

        auth, _ = Auth.objects.get_or_create(url=settings.BASEURL,
                                          defaults={'me': True, 'name': 'test auth'})
        auth.save()
        voting.auths.add(auth)
        return Response({}, status=status.HTTP_201_CREATED)
```
# Clientes de Escritorio
El cliente de escritorio se ha desarrollado en GTK+ 3 con la ayuda de Glade para facilitar la interfaz gráfica. Podemos ver como al inicialo se ejecuta main.ui desarrollado en Glade para el formulario de log in.
```
    def __init__(self):
        django.contrib.auth.hashers.settings.configure()

        self.builder = Gtk.Builder()
        self.builder.add_from_file('main.ui')
        self.builder.connect_signals(self)

        window = self.builder.get_object('window')
        window.show_all()
        window.fullscreen()
```
Main.ui utiliza un sistema de etiquetas xml para poder ser llamado correctamente desde Gtk.Builder. A continuación se muestra la estructura básica que contiene junto a la primera entrada que correspende al username.
```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Generated with glade 3.18.3 -->
<interface>
  <requires lib="gtk+" version="3.0"/>
  <object class="GtkWindow" id="window">
    <property name="visible">True</property>
    <property name="can_focus">False</property>
    <property name="title" translatable="yes">window</property>
    <property name="default_width">500</property>
    <property name="default_height">400</property>
    <signal name="destroy" handler="on_window_destroy" swapped="no"/>
    <child>
      <object class="GtkBox" id="box1">
        <property name="visible">True</property>
        <property name="can_focus">False</property>
        <property name="orientation">vertical</property>
        <child>
          <object class="GtkLabel" id="usernameLabel">
            <property name="label">Username</property>
            <property name="max-width-chars">-1</property>
            <property name="visible">True</property>
          </object>
          <packing>
            <property name="expand">False</property>
            <property name="fill">True</property>
            <property name="position">0</property>
          </packing>
        </child>
        <child>
          <object class="GtkEntry" id="username">
            <property name="visible">True</property>
            <property name="can_focus">True</property>
          </object>
          <packing>
            <property name="expand">False</property>
            <property name="fill">True</property>
            <property name="position">1</property>
          </packing>
        </child>
```
El cliente utiliza llamadas a la API como metodo de comunicación con esta, desde la solicitud de un token en el metodo login hasta el envio y cierre de la respuesta a la voting.
```
    def login(self, username, password):
        url = 'http://127.0.0.1:8000/gateway/authentication/login/'
        payload = {'username': username, 'password': password}

        r = requests.post(url, data=payload)

        if r.status_code == 200:
            return r.json()["token"]
        else:
            return None
```
En cuanto al funcionamiento, el cliente de escritorio esta pensado para ser utilizado desde una cabina de votación, por lo que por defecto ocupa toda la pantalla. La primera pantalla nos muestra el formulario de log in en el cual introducir nuestros datos y el identificador de la votación.

![ImagenLoginEscritorio](https://i.ibb.co/xSMxfTG/Captura-de-pantalla-de-2021-02-11-22-39-07.png)

Una vez accedida a la votación, se nos abrirá una pantalla para poder responder a las preguntas encuestadas. Al realizar click en el botón de enviar, este se modificará con un mensaje en cual al pulsar de nuevo nos cerrará la pantalla y podremos acceder a otra votación.

![ImagenVotingEscritorio](https://i.ibb.co/tbb5N7L/Captura-de-pantalla-de-2021-02-11-22-40-42.png)

***
### Visión global del proceso de desarrollo 
El proceso a seguir para el correcto desarrollo del proyecto se divide en diferentes aspectos que serán enunciados a continuación.
* Reuniones: Las reuniones son un aspecto principal a la hora de realizar un proyecto el cuál requiere de la interacción de varios equipos y personas. Podemos distinguir entre reuniones formales e informales. Como reuniones formales entendemos aquellas previstas con antelación que tienen una fecha de inicio y una fecha de fin concertadas. Estas reuniones son principalmente realizadas para la puesta en común de diferentes puntos del proyecto, como se van ha realizar y el seguimiento de este. Además, se realiza el reparto de tareas justo y con el que la mayoría estén de acuerdo. El segundo tipo, las reuniones informales, son aquellas que pueden surgir en cualquier momento y son realizadas por diferentes medios de comunicación, principalmente utilizando la herramienta WhatsApp. Las reuniones formales hacen uso de Discord, así como alguna de las reuniones informales. Todo proceso de implementación de una funcionalidad comienza con una reunión formal en la que se plantea la idea de esa funcionalidad, se acepta y se encarga a cierto miembro del equipo.


* Issues: Las Issues son cualquier tarea, incremento o arreglo a implementar en el proyecto. Está issue es asignada a un miembro del equipo el cuál debe encargarse de realizarla. Una issue puede tener diferentes estados, entre los cuales encontramos los tres principales (TODO, In progress, Review y Done). Para administrar el seguimiento de estas issues se ha utilizado la herramienta Zenhub, de la cuál disponen todos los miembros del equipo.


* Branchs: Para cada incremento funcional se utiliza una rama independiente. Estas ramas son creadas en GitHub por la persona encargada de la tarea.


* Desarrollo: Se desarrollará la funcionalidad o el arreglo en la rama creada para este. El proceso de este desarrollo debe de tener una correlación con las issues listadas en Zenhub para poder seguirlo. Una vez el desarrollo es completado se realizará un Push a la rama encomendada y una posterior Pull Request a la rama develop donde se congregan todas las funcionalidades del sistema (y que se hará merge a la rama master una vez se asegure su integridad en la aplicación). Esta Pull Request será propuesta por el miembro del equipo que desarrolla la funcionalidad y podrá ser denegada por el jefe del equipo.


* Travis-CI: Travis-CI nos permitirá realizar todas aquellas pruebas de nuestro sistema facilitando la integración continua y ahorrándonos tiempo. Este proceso se ejecutará cada vez que se realice un Push o un merge a cualquiera de las ramas, pudiendo ver el estado de las pruebas una vez finalizadas.


* Codacy: Con Codacy podemos recoger información util al implementarlo con el servicio de Travis-CI. Está información contiene, entre otras, la cobertura de pruebas. Esto nos facilita el desarrollo de un producto completo y que funcione de la manera esperada.


* Heroku: Heroku nos permite desplegar nuestra aplicación en la nube a través de Travis-CI, solo si todos los tests realizados son validados por Travis.

***

### Entorno de desarrollo 
El equipo de desarrollo ha utilizado diferentes entornos de desarrollo. Estos entornos han sido elegidos individualmente ya sea por preferencias o facilidad de implementación con el proyecto. Se detallan a continuación:
* Utilización de una maquina virtual en VirtualBox 6 con Ubuntu 20.04 LTS Server, utilizando Visual Studio Code para el desarrollo.
* Instalación en el equipo de Ubuntu 20.04 LTS Desktop con Python 3.8.5  y Visual Studio Code.
* Instalación de Ubuntu 20.04 LTS Desktop con Python 3.8.5 y Eclipse IDE.
* Instalación de Ubuntu 20.04 LTS Desktop con Python 3.8.5 y PyCharm EDU 2020.3.
* Utilización de Linux Mint 19 con Python 3.8.5 y Eclipse IDE.

Todas estas instalaciones se han realizado descargando sus paquetes de la página correspondiente y en ningún caso se ha hecho uso de la ventana de comandos, al contrario que en otros componentes.

El proyecto también requiere de una serie de dependencias que se encuentras descritas en el archivo requirements.txt. Estas dependencias son, concretamente, las siguientes:

* Django 2.0
* Pycryptoddome 3.6.6
* Django REST Framework 3.7.7
* Django Cors Headers 2.1.0
* Requests 2.18.4
* Django Filter 1.1.0
* Pyscopg2 Binary en la versión 2.8.4
* Django REST Swagger en la versión 2.2.0
* Coverage en la versión 4.5.2
* Django Nose 1.4.6
* Jsonnet en la versión 0.12.1
* django_heroku
* gunicorn

La instalación de nuestro sistema puede ser ligeramente personalizable como se puede ver en los distintos entornos de desarrollo descritos anteriormente. Todos siguen los siguientes pasos que vamos a mostrar a continuación:

* Primero debemos de clonar el proyecto principal de nuestro repositorio introduciendo `git clone https://github.com/EGC-RioTinto-Cabina/decide-M4.git`
* A continuación debemos de crear un entorno de desarrollo utilizando la consola y el comando `python3 -m env nombreDelEntorno`.
* Una vez hecho esto pasaremos a activar el entorno con `source nombreDelEntorno/bin/activate` y accedemos al directorio decide dentro de este con `cd decide`.
* Pasaremos a instalar las dependencias utilizando el comando `pip install -r requirements.txt`.
* Una vez instaladas nuestras dependencias debemos de acceder a nuestra base de datos con el comando `sudo su - postgres`.
* Debemos de crear el usuario asignado a la base de datos, por lo que debemos introducir `psql -c "create user decide with password 'decide'"`, y la base de datos con `psql -c "create database decide owner decide"`.
* Una vez hecho esto debemos de salir de postgres con `exit` y acceder a decide dentro del directorio actual con `cd decide`
* Al estar dentro realizaremos una copia de local_settings.example.py con `cp local_settings.example.py local_settings.py` y modificaremos aquellas direcciones ips con la nuestra, es decir, localhost:8000 para el desarrollo en local.
* Una vez hecho estos cambios pasaremos a migrar la base de datos con `./manage.py makemigrations` seguido de `./manage.py migrate`
* Necesitaremos un super usuario para acceder al sistema, por lo que para crearlo utilizaremos `./manage.py createsuperuser` y rellenaremos por consola todos los datos que se nos piden.
* Para finalizar, solo nos queda la ejecución de nuestra aplicación. Esta se ejecuta con el comando `./manage.py runserver`, la cual podrá accederse desde http://localhost:8000 (siempre que se hayan cambiado los archivos pertinentes de Localsettings.py).

Si queremos desarrollar el cliente de escritorio primero debemos de tener cualquier versión de PyCharm 2020.3. Una vez abierta debemos de dirigirnos al directorio de nuestro proyecto. Este se encuentra en decide/decide/booth/desktopClient. Al abrirlo nos pedirá instalar ciertas dependencias como pueden ser Django o Psyopg2. Aceptaremos la instalación de estas y podremos empezar a ejecutarlo.
***

### Gestión de incidencias 


En el siguiente enlace puede observar con detalle nuestro DashBoard de ZenHub con todas las incidencias del grupo:

* https://github.com/EGC-RioTinto-Cabina/decide-M4#workspaces/issues-decide-m4-60193ea520dac4001c5aeb71/board?repos=335272526

Las incidencias internas se han tratado mediante reuniones con miembros de la pareja o del grupo en general en un canal privado de Discord hasta conseguir solucinarlas y finalmente poder tener funcionando la parte del código en cuestión. Así, cada vez que un desarrollador obtenía la solución a un problema, se probaba en local, luego se comunicaba que iba a ser _mergeada_ a la rama _develop_ y finalmente se creaba el _commit_ con la solución.

![ImagenEjemploIssues](https://blog.zenhub.com/content/images/2020/09/twitter_automatedworkflows_workflow_v1-1.gif)

* Ejemplo de solución la _issue_ "#2": https://github.com/EGC-RioTinto-Cabina/decide-M4/issues/2

Por otro lado, a la hora de indicar los diferentes _Fixes_ de esas incidencias era mediante _commits_ cuyo mensaje indicase la solución aportada.

* Ejemplo de _commit_ que arregla incidencia de que faltaba el css de la página: 

https://github.com/EGC-RioTinto-Cabina/decide-M4/pull/20/commits/8f4c9a9ef8ffb53cff3d149698ac8a8b71e1d502


Hemos hecho uso del sistema de etiquetado que nos ofrece ZenHub para marcar aquellar _issues_ que necesitan ser implementadas con "_Implementation_" y aquellas que no tienen aún su totalidad del funcionamiento o que no se comportan de manera esperada se marcan con "Bug".

* Ejemplo de bug en el proyecto: https://github.com/EGC-RioTinto-Cabina/decide-M4/issues/19


La siguiente figura no es de nuestro proyecto pero nos permite visualizar de una manera muy similar como quedaría nuestro DashBoard una vez que entran en juego todas las incidencias anteriormente mencionadas con un etiquetado con nombres muy parecidos y sugerentes y ocupando las mismas columnas:

![ImagenDeEjemplo](https://user-images.githubusercontent.com/163561/45906786-497fc380-bdaa-11e8-956d-abcea2f10442.png)

Cabe decir que no se ha usado una imagen de nuestro propio zenhub ya que todas las tareas se encuentran a día de hoy cerradas y no permiten representar de manera real como se ha trabajado.

Para realizar todos los _commits_ se ha usado la plantilla que viene por defecto, en la cual simplemente mediante un comando por consola del tipo: **git commit -m "Funcion y breve descripción"** añadimos el contenido a la rama correspondiente y el _commit_ que lo especifica.

* Ejemplo de _commit_ genérico: https://github.com/EGC-RioTinto-Cabina/decide-M4/commit/be5fa1c4900b7ae57ac3dae59978cc73066e97a5


***

### Gestión del código fuente

M3: El principal foco de la gestión del código fuente es el respositorio central https://github.com/EGC-RioTinto/decide. En el se centrará todo el código realizado por los miembros de EGC-RioTinto, por lo que es la mayor fuente de conflictos. Para evitar estos conflictos cada grupo dispondrá de una rama en la cuál se subirá el desarrollo individual de los subequipos para su posterior merge a la rama principal. Esta rama principal debe estar lo más actualizada posible para que no se produzcan incongruencias imposibilitando el correcto desarrollo del proyecto.

Nuestro repositorio, https://github.com/EGC-RioTinto-Cabina/decide-1, contendrá todo el código referente al desarrollo de Cabina. En el se creará una rama auxiliar llamada cabina-develop de la cuál dependerán el resto de ramas creadas para cada uno de los incrementos funcionales del sistema. Estas ramas tendrán por nombre la issue a la que se asocian los cambios realizados. 

Los commits dentro de nuestro repositorio se realizarán cada vez que se considere que aumenta un incremento funcional y estemos seguros de que no tendrá conflictos con cualquier otra parte del sistema. Si se diera algún tipo de conflicto o la detección de un error, este será notificado y se realizará el subsecuente commit para arreglarlo. Los commits deben de seguir la siguiente estructura para que sean debidamente identificados:

`<id> <type>: <Issue> [; <issue>]`

* id: Identificador de la Issue asociada al cambio
* type: tipo de issue, como Feature, Test, Documentation, Fix. 
* Issue: Número de la issue asociada al cambio
* Body: descripción  de los cambios que realizará el commit.

M4: Para este milestone y finalizada nuestra colaboración con otros grupos para el proyecto hemos mantenido un procedimiento similar al anterior a excepción de las partes que involucraban a otros grupos. Es decir, mantenemos una rama principal master que será actualizada bajo tres condiciones:
* El pull request ha pasado todos los análisis de Travis y Codacy correspondientes.
* La funcionalidad está completamente finalizada.
* El resto de miembros del equipo dan su visto bueno.

Además de esta rama, la que más se usa será la de cabina-develop en la que se trabajará todas las funcionalidades en conjunto para controlar el progreso de las mismas y evitar así dañar la rama master. Cada funcionalidad o incremento tendrá su propia branch asociada y cada commit que se realice se hará bajo el modelo anteriormente descrito de id, type, Issue y Body.
***

### Gestión de la construcción e integración continua 

## **GitHub como herramienta de control de versiones**

Nuestro equipo de desarrollo ha llevado a cabo todo el proceso de integración contínua a través del sistema de control de versiones (_Git_) más usado por la comunidad, llamado [GitHub](https://en.wikipedia.org/wiki/GitHub). Al encontrarse nuestro grupo Cabina relacionado con el grupo Votación en varias funciones como la implementación de un sistema de votaciones del tipo "Sí/No" y sus vistas, tests y funcionalidades extras, es de vital importancia seguir un flujo de trabajo organizado y seguro sin conflictos por cambios inoportunos en ficheros únicos cuyas tareas a desarrollar involucren a varios desarrolladores.

***



## **Usage model: GitFlow como flujo de trabajo**

Con GitHub nos basamos en un procedimiento bastante extendido en el desarrollo de aplicaciones web llamado GitFlow el cual se explicará brevemente haciendo uso de nuestro proyecto en el repositorio del grupo Cabina: 

![GitFlow schedule](https://buddy.works/blog/images/gitflow.png)


Tomamos como como proyecto final y más importante el que se encuentra en la rama “Master” y solo se realizarán los cambios oportunos en dicha rama siguiendo las tres condiciones descritas en la sección Gestión del código fuente.
 
La rama “cabina-develop” es la rama donde todos los desarrolladores irán añadiendo sus funcionalidades según se vayan finalizando, garantizando así su correcto funcionamiento antes de mandar el conjunto actualizado de la rama “develop” y de este hacer un “merge” a la rama “Master”
 
De este modo cada desarrollador tendría a su vez una rama propia con el nombre más identificativo y simplificado posible que haga referencia a la tarea que esté desempeñando (resto de ramas de la imagen). Cada vez que alguien realiza un cambio se notifica al resto del grupo para que estos hagan “pull” del nuevo contenido a sus respectivas ramas si lo necesitan y así tener siempre el contenido de todos en local antes de unirlo cuando todo funcione correctamente.


***


## **Herramientas empleadas**

En primer lugar comentar que Git está basado en linux por lo que sería un poco obvio tratar este tema así que diremos simplemente que todos disponemos de un entorno linux instalado en nuestros terminales ya sea de manera virtualizada o como sistema operativo principal. A continuación listamos las herramientas usadas:

***



### **Para gestionar la integración contínua:**
 
* Travis-CI: La integración con Travis se ha realizado mediante la modificación del archivo Travis.yml del proyecto para que, dada la implementación de pruebas de interfaz, no haya problemas. Estas modificaciones consisten en la instalación de chrome en la máquina de Travis:

```
addons:
  postgresql: "9.4"
  chrome: stable

install:
  - sudo apt-get install chromium-browser
  - wget -N https://chromedriver.storage.googleapis.com/87.0.4280.88/chromedriver_linux64.zip
  - unzip chromedriver_linux64.zip 
  - rm chromedriver_linux64.zip
  - sudo mv -f chromedriver /usr/bin
  - sudo chmod +x /usr/bin/chromedriver
```
El seguimiento de las pruebas únicamente incluidas en el módulo de booth para ahorrar tiempo:
```
script:
  - cd decide
  - coverage run --branch --source=. ./manage.py test booth/ --keepdb --with-xunit
```
Y el aviso por correo a un encargado si el análisis resulta fallido:
```
notifications:
  email:
    recipients:
      - davcacrom@alum.us.es
    on_succes: never
    on_failure: always
```

* Codacy: El uso de Codacy se hace a nivel básico para la cobertura de los "smells" y buenas prácticas y no se han hecho modificaciones en su funcionamiento. 
***

## **Indicadores de calidad:**

### Fixes:

Tenemos una etiqueta concreta en zenhub para tratar los fallos originados en el código. De esta manera cada vez que algún desarrollador encuentra algún fallo o comportamiento inadecuado que no consigue solucionar, crea una nueva _issue_ en el tablero ZenHub y la etiqueta como **Bug** para que el resto del grupo pueda ayudar y estar actualizados en todo momento.

### Codacy:

Consideramos que el proyecto es aceptable si cuenta con un coverage superior al 70% y un nivel de código de C o más.
***

### Gestión de liberaciones, despliegue y entregas 
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

## Proceso definido para el despliegue en Docker:


_En primer lugar tenemos que instalar [Docker](https://docs.docker.com/engine/install/ubuntu/), eligiendo la versión compatible con nuestro sistema, en_ _nuestro caso, Ubuntu._
_Para ello vamos a la terminal y desinstalamos cualquier versión antigua de Docker con el siguiente comando:_


`sudo apt-get remove docker docker-engine docker.io containerd runc`


_Luego instalamos las dependencias que nos sugiere y finalmente el paquete con la llave de Docker:_


`sudo apt-get update \sudo apt-get install \apt-transport-https \ca-certificates \curl \gnup-agent \software-properties-common`


`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
 
 
 
_Ahora actualizamos e instalamos Docker:_


`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`

 
_Añadimos al grupo Docker nuestro usuario:_


`sudo usermod -aG docker $USER`


_Comprobamos si se ha instalado correctamente:_

`docker --version`
 

_Instalamos Docker compose:_

`sudo apt install docker-compose`

_Probamos docker:_

`docker run hello-world`

Una vez comprobado que todo esta instalado, habrá que hacer unos cambios determinados en ciertas partes del proyecto previos al despliegue, en concreto:
* En el archivo docker-compose:
```
image: postgres:10.15-alpine
environment:
   - POSTGRES_PASSWORD=postgres
```
* En el archivo DockerFile:
```
from python:3.7-alpine
git clone turepositorio
```
* En el archivo requirements.txt:
```
psycopg2-binary==2.8.4
```
* En el archivo socker-settings.py:
```
'PASSWORD':'postgres',
```
Una vez hecho esto y encontrándonos en la careta de docker del proyecto basta con hacer docker-compose up -d para desplegar. Comentar que es posible que haya conflicto con imágenes anteriores, con lo que puede borrar todas las imágenes que posee con el comando:

```
docker rmi $(docker images -a -q)
```

***
## Proceso definido para el despliegue en Heroku:
El despliegue en heroku se realizó tal y como se explicó en clase. Comenzamos creando una cuenta en la página de [Heroku](https://www.heroku.com/) para tenerla lista e instalamos con:

```
curl https://cli-assets.heroku.com/install.sh | sh
```
Podemos hacer login desde la página con:
```
heroku login
```
Y a continuación creamos una app en heroku:
```
heroku create "app name"
```
La vinculamos con nuestro repositorio actual:
```
heroku git:remote -a "app name"
```
Es posible que se de el conflicto con algunos archivos del proyecto, por lo que habría que hacer algunos cambios en los mismos. Estos son:
* En el archivo settings.py:
```
BASEURL = 'URL de la aplicacion'

APIS = {}

import django_heroku
django_heroku.settings(locals())
```
* En el requirements.txt:
```
django_heroku
gunicorn
```
* Aunque no es estrictamente necesario ya que heroku usará una versión de python por defecto, también puedes señalar la que quieres que use específicamente creando un archivo runtime.txt en la carpeta raíz del proyecto con el contenido:
```
python-numerodelaversion
``` 

Y, debido a las especificaciones de heroku, debemos crear un archivo Procfile en la carpeta raíz del proyecto en el que escribiremos:
```
release: sh -c 'cd decide && python manage.py migrate'
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'
```
Como vemos son instrucciones para la base de datos y el propio despliegue. 

Por último podemos desplegar directamente en heroku desde la terminal con:
```
git push heroku master
```
***
## Proceso definido para las entregas:

Se realizará una revisión en conjunto del proyecto previo al formulario de entrega que se encuentra en la wiki de egc en la que se comprobará el correcto funcionamiento del código de la rama master. Se hará el montaje final del vídeo y una revisión (de nuevo en conjunto) del mismo para asegurarse de que se pueden comprobar los cambios realizados con respecto al M3 correctamente. Por último, se rellenará el formulario para la entrega. Como podemos comprobar, todo este proceso se realiza una vez el resto de tareas han sido finalizadas, por lo que solamente se pondrá en práctica en la fase final del proyecto.
***

## Política de nombrado e identificación de los entregables:

Los nombres de los recursos necesarios siguen un modelo estándar en cuanto sistema de nombrado, pues todos los nombres son tal cual hacen referencia en el formato de la entrega. En nuestro repositorio podrán encontrar la aplicación y la documentación del M4 y los enlaces importantes en su propia sección [Enlaces de interés](https://github.com/EGC-RioTinto-Cabina/decide-M4/wiki/Portada#enlaces-de-inter%C3%A9s).


En caso de enviar un fichero con la anterior información, este se llamará: **M4_Cabina_20_21.pdf**


En la entrega deberá aparecer un video en formato "MP4" llamado: **Video_Tinto_Cabina_M4.mp4**


En cuando a los subapartados del documento del proyecto, todos se llaman igual que en el documento plantilla del proyecto y sus títulos están presentados con tamaños distintos de fuente (más grandes) para diferenciar bien la estructura del documento.

***

### Conclusiones y trabajo futuro
Sabemos que la situación sobrevenida ha dificultado en muchos aspectos el desarrollo de la asignatura y nos hemos visto obligados a tomar medidas óptimas. El proyecto nos ha supuesto un verdadero reto al agruparnos aleatoriamente y tener que hacer un proyecto con tantas personas involucradas que al final hemos sabido sobrellevar aunque con esfuerzo por parte de todos los miembros del equipo. Creemos que hemos obtenido quizás un proyecto con un nivel funcional directamente proporcional al número de horas empleadas aunque satisfechos con el producto final. Todos estamos de acuerdo en que tal vez un poco de documentación extra a cerca del uso y funcionamiento básico de Django y unas bases simplificadas del uso del lenguaje Python para emplearlas en el desarrollo hubiesen ahorrado muchas labores de documentación externa en la web cuyo esfuerzo podría haberse enfocado en desarrollo de más funcionalidades en la aplicación.
Con respecto a la integración con otros grupos, consideramos que hemos hecho cuanto ha estado en nuestra mano para poder avanzar en este proyecto y en ningún caso sentimos un atisbo de culpa porque finalmente haya resultado un fracaso. No podemos controlar de antemano con quien colaboramos, así que en todo caso podemos sacar en conclusión que deberíamos prepararnos mejor para el peor escenario posible en el futuro, que es la falta de interés de tus colaboradores en un trabajo en equipo.