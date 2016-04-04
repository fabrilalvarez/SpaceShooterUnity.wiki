**Bienvenido a SpaceShooterUnity wiki!**

>Nuevos conceptos:<
* GameObject : Es el objeto mas importante que hay en Unity ya que es la base para crear aplicaciones con la herramienta. El GameObject se crea en la interfaz de desarrollo, y se le asocian diferentes atributos para que cometan acciónes e interactúen entre ellos. Estos atributos pueden ser:
1. Audio, se le asocia un audio a un GameObject por ejemplo, 'un sonido de disparo'. A la camara, por ejemplo, podemos asociarle la música de fondo. Le damos un atributo de 'loop' y ponemos la música de fondo en bucle, con lo cual una vez finalice vuelve al inicio.
2. RigidBody, normalmente, a no ser que queramos un GameObject vacío, todos los componentes que creamos y vayan a moverse por la escena tendrán este atributo asociado. El rigidBody 'cuerpo rígido', nos permite obtener las coordenadas x,y,z del objeto en la escena, con lo cual podemos modificar su aceleración y su movimiento por la escena por ejemplo añadiendo velocidad hacía la coordenada x cuando pulsemos la tecla W.
3. Collider, todos los componentes que vayan a interactuar con otros GameObjects van a contener un collider 'colisionador'. En el propio script, recojemos la acción, cuando dos GameObjects con sus colliders interaccionan podemos instanciar acciones, por ejemplo una explosión.
4. Script, cada componente creado va a contener un script. En el script se tratan los métodos, Start(), Awake(), Update(), entre los principales. Si queremos recojer una propiedad del GameObject lo que se hará es crear una variable del siguiente modo:

`public Rigidbody rb; //accedemos a los metodos del rigidbody.`



