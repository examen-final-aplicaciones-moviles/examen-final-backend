# FLORAPP — Backend y Plataforma Educativa

**Concientización sobre Biodiversidad y Deforestación**  
Aplicación web educativa orientada a niños y jóvenes de la provincia de Córdoba.

## Descripción

FLORAPP busca fomentar la concientización ambiental a través del aprendizaje lúdico, con fichas visuales sobre la flora autóctona de Córdoba orientadas a niños y jóvenes.

Este repositorio contiene el servidor. La aplicación móvil lo consume mediante endpoints JSON autenticados con **JWT**.

## Integrantes

| Apellido | Nombre | Rol |
| :--- | :--- | :--- |
| Balbastro | Carlos Eduardo | Team Dev |
| Bentivoglio | Ignacio Martín | Team Dev |
| Bosque | Ruben Darío | Team Dev |
| Fernández | Kiara | Scrum Master |
| Heredia | Eric Víctor Hugo | Team Dev |
| Lorenzati | María Florencia | Team Dev |

## Tecnologías utilizadas

| Capa | Tecnología |
| :--- | :--- |
| Frontend | Angular |
| Backend | Django REST Framework |
| Base de datos | MySQL |

## Instalación y configuración (local)

### 1. Clonar el repositorio

```bash
git clone https://github.com/1Adevelopers/moduloweb.git
cd moduloweb 
```


## Backend (Django)

```bash
# Acceder al directorio del backend
cd backend

```

# Crear entorno virtual
python -m venv env

# Activar entorno virtual en Windows:
env\Scripts\activate

# Activar entorno virtual en Linux/macOS:
source env/bin/activate

| Rol | Email | Contraseña |
| --- | ----- | ---------- |
| Administrador | admin@gmail.com | 123456 |
| Docente | profe@gmail.com | 123456 |

> **Importante:** estas credenciales son **solo para la base local** de desarrollo. En el servidor publicado las contraseñas son otras y no se publican en el repositorio: se entregan al docente por un medio privado.

### 5. Ejecutar el servidor


## Carga de fixtures iniciales

Antes de utilizar la aplicación, cargar los datos iniciales desde la carpeta del backend:

```bash
python manage.py loaddata categorias.json
python manage.py loaddata usuarios.json
python manage.py loaddata especies.json


```
## Endpoints Disponibles

### Módulo Usuarios (`api/usuarios/`)

* `GET / POST /api/usuarios/usuarios/` — Registro y listado general de usuarios.
* `GET / PUT / PATCH / DELETE /api/usuarios/usuarios/<int:pk>/` — Detalle y ABM de un usuario específico.
* `GET /api/usuarios/roles/` — Listar roles del sistema.
* `POST /api/usuarios/login/` — Endpoint seguro de autenticación por método POST.

### Módulo Flora (`api/flora/`)

* `GET /api/flora/especies/` — Catálogo público de especies cargadas en el sistema.
* `GET / PUT / PATCH / DELETE /api/flora/especies/<int:pk>/` — Gestión y detalle de una especie por ID.
* `GET /api/flora/especies/mis-especies/` — Listado de plantas cargadas por el docente autenticado.
* `GET /api/flora/categorias/` — Listado de las categorías de las plantas.
* `GET /api/flora/categorias/<int:pk>/` — Detalle de categoría específica.

### Módulo Interacciones (`/api/interacciones/`)

* `POST /api/interacciones/` — Recepción de formulario de consulta pública del Home.

## Uso básico

* Acceder a la plataforma desde cualquier navegador.
* El usuario visitante puede enviar sus consultas desde el formulario directamente en Home, sin necesidad de iniciar sesión.
* Explorar fichas educativas de flora autóctona desde la galería, con filtros por categoría.
* Iniciar sesión, si ya tenés una cuenta.
* Registrarse, si aún no tenés cuenta.
* El usuario docente puede añadir y visualizar sus propias plantas, modificarlas y eliminarlas.
* El usuario administrador puede acceder a un panel de ABM para fichas y usuarios, además de recibir consultas del formulario de contacto.

Los administradores y docentes pueden gestionar el contenido del sistema mediante inicio de sesión.


## Biblioteca Multimedia

### Tala fruto

* **Nombre común:** Tala fruto
* **Nombre científico:** *Celtis tala* (o *Celtis tala* Gillies ex Planch.)
* **Descripción:** Es un árbol nativo de porte mediano, que suele medir entre 4 y 12 metros de altura. Tiene una copa densa, redondeada y de ramas muy zigzagueantes que llevan espinas fuertemente agudas en los nudos. Sus hojas son simples, alternas, de borde aserrado en la mitad superior y de color verde claro. Es una especie sumamente resistente a la sequía y de hoja caduca (o semicaduca en inviernos templados), muy característica del espinal bonaerense y de las sierras de Córdoba.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/tala-fruto-gCRET91PnHZyXJVA.webp

### Tala espina

* **Nombre común:** Tala espina
* **Nombre científico:** *Celtis ehrenbergiana* (sinónimo de *Celtis tala*)
* **Descripción:** Es un árbol o arbusto nativo de follaje caduco. Su característica más sobresaliente es su denso ramificado en zigzag provisto de espinas fuertemente agudas y rectas, dispuestas de a pares (geminadas) en los nudos de las ramas, las cuales alcanzan hasta 15 milímetros de largo. Su copa compacta y espinosa funciona como un refugio ecológico impenetrable, ideal para que múltiples aves autóctonas de Córdoba (como calandrias, horneros y zorzales) construyan sus nidos a salvo de los depredadores. Es una especie sumamente rústica, adaptada a suelos secos, pedregosos y calcáreos típicos de las sierras cordobesas.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/tala-espina-VcUxixgo1n1YhGK9.webp

### Tala o acebuche (variante 1)

* **Nombre común:** Tala o acebuche
* **Nombre científico:** *Celtis pallida* (o *Celtis spinosa* según algunas revisiones regionales)
* **Descripción:** Es un arbusto nativo, espinoso y denso, que generalmente mide entre 2 y 4 metros de altura. A diferencia del tala común que toma porte de árbol mediano, este posee una estructura marcadamente ramificada desde la base, con ramas intrincadas cubiertas de espinas. Sus hojas son más pequeñas, elípticas, coriáceas y de un color verde más pálido u opaco. Produce pequeños frutos globosos de color amarillo o naranja intenso que maduran a fines de verano, muy buscados por las aves frugívoras locales. Es extremadamente resistente al estrés hídrico y se lo encuentra frecuentemente colonizando los estratos bajos y matorrales más secos de las sierras.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/tala-o-acebuche-04-XiKuFRRe8bjCqL7w.webp

### Tala o acebuche (variante 2)

* **Nombre común:** Tala o acebuche
* **Nombre científico:** *Celtis pallida* (o *Celtis spinosa* según algunas revisiones regionales)
* **Descripción:** Es un arbusto nativo, espinoso y denso, que generalmente mide entre 2 y 4 metros de altura. A diferencia del tala común que toma porte de árbol mediano, este posee una estructura marcadamente ramificada desde la base, con ramas intrincadas cubiertas de espinas. Sus hojas son más pequeñas, elípticas, coriáceas y de un color verde más pálido u opaco. Produce pequeños frutos globosos de color amarillo o naranja intenso que maduran a fines de verano, muy buscados por las aves frugívoras locales. Es extremadamente resistente al estrés hídrico y se lo encuentra frecuentemente colonizando los estratos bajos y matorrales más secos de las sierras.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/tala-o-acebuche-01-O9fNeu2JFc7mSonl.webp

### Sombra de toro (variante 1)

* **Nombre común:** Sombra de toro
* **Nombre científico:** *Jodina rhombifolia*
* **Descripción:** Es un árbol pequeño o arbusto nativo de follaje persistente (perenne) que mide generalmente entre 3 y 5 metros de altura. Su rasgo más distintivo y único está en sus hojas: son coriáceas (duras como el cuero), de forma marcadamente romboidal, y cuentan con una espina punzante en el ápice y dos en los extremos laterales. A fines de otoño e invierno produce flores diminutas de color amarillo verdoso que, aunque poco llamativas visualmente, despiden un aroma dulce muy intenso similar a la vainilla. Sus frutos son globosos y adquieren un vistoso color rojo al madurar en primavera. Científicamente es una especie fascinante porque en sus primeros años de vida se comporta como una planta hemiparástia, conectando sus raíces a las de árboles vecinos (como el algarrobo o el tala) para absorber nutrientes.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/sombradetoro-01-rW6gwRdnBmugYWG7.webp

### Sombra de toro (variante 2)

* **Nombre común:** Sombra de toro
* **Nombre científico:** *Jodina rhombifolia*
* **Descripción:** Es un árbol pequeño o arbusto nativo de follaje persistente (perenne) que mide generalmente entre 3 y 5 metros de altura. Su rasgo más distintivo y único está en sus hojas: son coriáceas (duras como el cuero), de forma marcadamente romboidal, y cuentan con una espina punzante en el ápice y dos en los extremos laterales. A fines de otoño e invierno produce flores diminutas de color amarillo verdoso que, aunque poco llamativas visualmente, despiden un aroma dulce muy intenso similar a la vainilla. Sus frutos son globosos y adquieren un vistoso color rojo al madurar en primavera. Científicamente es una especie fascinante porque en sus primeros años de vida se comporta como una planta hemiparástia, conectando sus raíces a las de árboles vecinos (como el algarrobo o el tala) para absorber nutrientes.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/sombradetoro-00-3UyMy4FNhKpBYCkT.webp

### Sauce criollo (variante 1)

* **Nombre común:** Sauce criollo
* **Nombre científico:** *Salix humboldtiana*
* **Descripción:** Es un árbol nativo de porte mediano a grande, que alcanza entre 10 y 15 metros de altura. Posee un tronco inclinado o sinuoso con corteza agrietada, y una copa alargada y esbelta con ramas delgadas y colgantes. Sus hojas son simples, alternas, lineal-lanceoladas (largas y angostas) y tienen el borde finamente aserrado. Es una especie dioica (hay árboles masculinos y árboles femeninos) que produce flores en grupos llamados amentos. Es un árbol pionero y estrictamente ripario, lo que significa que crece exclusivamente a la orilla de ríos, arroyos y lagunas de Córdoba, donde sus raíces cumplen la función vital de fijar los márgenes del agua y evitar la erosión del suelo.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/saucecriollo-01-YP4F5Ja0roRmBFuk.webp

### Sauce criollo (variante 2)

* **Nombre común:** Sauce criollo
* **Nombre científico:** *Salix humboldtiana*
* **Descripción:** Es un árbol nativo de porte mediano a grande, que alcanza entre 10 y 15 metros de altura. Posee un tronco inclinado o sinuoso con corteza agrietada, y una copa alargada y esbelta con ramas delgadas y colgantes. Sus hojas son simples, alternas, lineal-lanceoladas (largas y angostas) y tienen el borde finamente aserrado. Es una especie dioica (hay árboles masculinos y árboles femeninos) que produce flores en grupos llamados amentos. Es un árbol pionero y estrictamente ripario, lo que significa que crece exclusivamente a la orilla de ríos, arroyos y lagunas de Córdoba, donde sus raíces cumplen la función vital de fijar los márgenes del agua y evitar la erosión del suelo.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/saucecriollo-00-E83Ey7Gm9KxYPjWF.webp

### Quebracho blanco (variante 1)

* **Nombre común:** Quebracho blanco
* **Nombre científico:** *Aspidosperma quebracho-blanco*
* **Descripción:** Es un árbol nativo de gran porte, que puede alcanzar entre 12 y 20 metros de altura, característico por su tronco robusto y una corteza gruesa, rugosa y profundamente agrietada en bloques. Su copa es amplia, de follaje perenne o semiperenne, con ramas terminales notablemente péndulas (colgantes). Sus hojas son simples, coriáceas (duras), elíptico-lanceoladas y terminan en una espina o ápice agudo y punzante. Produce flores pequeñas, de color amarillo claro, intensamente perfumadas. Su fruto es una cápsula leñosa, grande y aplanada (de forma similar a una castañuela) que al madurar se abre y libera numerosas semillas rodeadas por un ala membranosa que facilita su dispersión por el viento. Es una especie sumamente rústica, adaptada a sobrevivir en climas áridos y suelos pesados.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/quebrachoblanco-02-7mRaFUfELgeV7WuO.webp

### Quebracho blanco (variante 2)

* **Nombre común:** Quebracho blanco
* **Nombre científico:** *Aspidosperma quebracho-blanco*
* **Descripción:** Es un árbol nativo de gran porte, que puede alcanzar entre 12 y 20 metros de altura, característico por su tronco robusto y una corteza gruesa, rugosa y profundamente agrietada en bloques. Su copa es amplia, de follaje perenne o semiperenne, con ramas terminales notablemente péndulas (colgantes). Sus hojas son simples, coriáceas (duras), elíptico-lanceoladas y terminan en una espina o ápice agudo y punzante. Produce flores pequeñas, de color amarillo claro, intensamente perfumadas. Su fruto es una cápsula leñosa, grande y aplanada (de forma similar a una castañuela) que al madurar se abre y libera numerosas semillas rodeadas por un ala membranosa que facilita su dispersión por el viento. Es una especie sumamente rústica, adaptada a sobrevivir en climas áridos y suelos pesados.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/quebrachoblanco-00-6vq5TikToQx4AQrS.webp

### Chañar (variante 1)

* **Nombre común:** Chañar
* **Nombre científico:** *Geoffroea decorticans*
* **Descripción:** Es un árbol nativo de porte pequeño a mediano, que mide entre 3 y 8 metros de altura. Su rasgo más vistoso y fácil de reconocer es su corteza: el tronco y las ramas principales tienen una corteza verde amarillenta que se desprende anualmente en tiras o placas longitudinales, dejando ver una nueva capa interior de un verde brillante. Posee ramas espinosas y hojas compuestas, pequeñas y de color verde grisáceo. En primavera se cubre de flores amarillas o anaranjadas con estrías rojas, estéticamente muy llamativas y melíferas. Su fruto es una drupa redondeada, de color pardo-rojizo al madurar, de pulpa dulce y comestible, con la cual tradicionalmente se elabora el famoso "arrope de chañar". Es una especie muy rústica que suele formar agrupaciones densas llamadas "chañarales" gracias a su capacidad de multiplicarse a través de brotes en sus raíces.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/chanar-04-xym9cPCFY6rp3h31.webp

### Chañar (variante 2)

* **Nombre común:** Chañar
* **Nombre científico:** *Geoffroea decorticans*
* **Descripción:** Es un árbol nativo de porte pequeño a mediano, que mide entre 3 y 8 metros de altura. Su rasgo más vistoso y fácil de reconocer es su corteza: el tronco y las ramas principales tienen una corteza verde amarillenta que se desprende anualmente en tiras o placas longitudinales, dejando ver una nueva capa interior de un verde brillante. Posee ramas espinosas y hojas compuestas, pequeñas y de color verde grisáceo. En primavera se cubre de flores amarillas o anaranjadas con estrías rojas, estéticamente muy llamativas y melíferas. Su fruto es una drupa redondeada, de color pardo-rojizo al madurar, de pulpa dulce y comestible, con la cual tradicionalmente se elabora el famoso "arrope de chañar". Es una especie muy rústica que suele formar agrupaciones densas llamadas "chañarales" gracias a su capacidad de multiplicarse a través de brotes en sus raíces.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/chanar-00-KF6fK2iLEsTH6GUA.webp

### Algarrobo (variante 1)

* **Nombre común:** Algarrobo
* **Nombre científico:** *Prosopis alba* (Algarrobo blanco) y *Prosopis nigra* (Algarrobo negro)
* **Descripción:** Es un árbol nativo de porte mediano a grande, que alcanza entre 8 y 14 metros de altura, con un tronco grueso y una copa amplia, aparasolada y de follaje semipersistente que proporciona una sombra densa. Sus ramas poseen espinas y sus hojas son compuestas (pinnadas), de color verde claro o verde grisáceo. Sus flores son pequeñas, de color amarillo verdoso, dispuestas en espigas densas. El fruto es una legumbre (o chaucha) carnosa, aplanada y dulce, de color amarillento pajizo en el algarrobo blanco, y con estrías o manchas moradas oscuras en el algarrobo negro. Estos frutos son de altísimo valor ecológico y nutricional, sirviendo históricamente para elaborar harina, patay y aloja. Es la especie arbórea más emblemática de la provincia, adaptada perfectamente a la aridez y clave en la estructura del bosque nativo.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/algarrobo-1-Y5io4FZ2tJzBtWXK.webp

### Algarrobo (variante 2)

* **Nombre común:** Algarrobo
* **Nombre científico:** *Prosopis alba* (Algarrobo blanco) y *Prosopis nigra* (Algarrobo negro)
* **Descripción:** Es un árbol nativo de porte mediano a grande, que alcanza entre 8 y 14 metros de altura, con un tronco grueso y una copa amplia, aparasolada y de follaje semipersistente que proporciona una sombra densa. Sus ramas poseen espinas y sus hojas son compuestas (pinnadas), de color verde claro o verde grisáceo. Sus flores son pequeñas, de color amarillo verdoso, dispuestas en espigas densas. El fruto es una legumbre (o chaucha) carnosa, aplanada y dulce, de color amarillento pajizo en el algarrobo blanco, y con estrías o manchas moradas oscuras en el algarrobo negro. Estos frutos son de altísimo valor ecológico y nutricional, sirviendo históricamente para elaborar harina, patay y aloja. Es la especie arbórea más emblemática de la provincia, adaptada perfectamente a la aridez y clave en la estructura del bosque nativo.
* **Imagen:** https://assets.zyrosite.com/YX4lwBBGP3fO2qXE/algarrobo-0-DUtEKuD8d9tZdPc3.webp


## Requerimientos

### Funcionales

| ID | Descripción |
| :--- | :--- |
| **RF01** | El sistema debe mostrar una página de home con mensaje de bienvenida que invita al usuario a explorar la página y acceso a las secciones principales. |
| **RF02** | El sistema debe mostrar una sección “Quiénes Somos” con información sobre la misión del proyecto. |
| **RF03** | El sistema debe permitir al administrador o docente iniciar sesión utilizando una dirección de correo electrónico válida y una contraseña de mínimo 6 caracteres. |
| **RF04** | El sistema debe mostrar una galería de fichas con fotos de especies en formato tarjeta. |
| **RF05** | El sistema debe permitir al administrador o docente gestionar el contenido (especies, imágenes, usuarios, etc.) de acuerdo a los permisos de cada tipo de usuario. |
| **RF06** | El sistema debe permitir al usuario visitante enviar consultas generales mediante un formulario de contacto. |

### No Funcionales

| ID | Descripción |
| :--- | :--- |
| **RNF01** | El sistema debe adaptarse, respondiendo dependiendo del tamaño de pantalla desde el cual el usuario visita la página. |
| **RNF02** | El sistema debe cargar las secciones principales sin exceder los 3 segundos. |
| **RNF03** | El sistema no debe solicitar ni almacenar datos personales de los usuarios visitantes fuera del formulario de contacto. |
| **RNF04** | La interfaz deberá ser simple, intuitiva, utilizando botones grandes, colores amigables y navegación sencilla. |
