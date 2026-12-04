<<<<<<< HEAD
<<<<<<< HEAD
=======
=======

>>>>>>> origin/develop
# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines

#### Tipografía

En JouleTracker se utilizan dos tipografías que permiten establecer una jerarquía visual clara y mantener una experiencia de lectura cómoda.

**Inter** se utiliza en títulos y encabezados debido a su apariencia moderna, limpia y profesional. Su diseño permite destacar las secciones principales y facilitar la identificación de la información más importante.

Para los textos generales se utiliza **Roboto**, una tipografía ampliamente utilizada en interfaces digitales por su buena legibilidad en diferentes tamaños de pantalla. Se aplica principalmente en párrafos, descripciones, etiquetas y contenido informativo.

La combinación de ambas tipografías permite diferenciar los encabezados del contenido general, generando una estructura visual ordenada y consistente a lo largo de la plataforma.

**Figura 1:**  
Uso de la tipografía "Inter" en encabezados.

![Inter](../images/typography/inter.png)


**Fuente:** [Google Fonts - Inter](https://www.1001fonts.com/inter-font.html)

**Figura 2:**  
Uso de la tipografía "Roboto" en textos generales.

![Roboto](../images/typography/roboto.png)

**Fuente:** [Google Fonts - Roboto.](https://www.1001fonts.com/roboto-font.html)

### 4.1.2. Web Style Guidelines

#### Paleta de colores

La elección de colores en **JouleTracker** busca transmitir una identidad tecnológica, moderna y relacionada con la eficiencia energética, el ahorro y el uso responsable de los recursos.

La paleta completa está conformada por colores principales, secundarios y neutros, los cuales se aplican de acuerdo con la función y jerarquía de cada elemento dentro de la interfaz.

**Figura 1:** Paleta completa de colores

![Paleta completa](../images/colors/colors.png)

**Paleta completa en Coolors:**  
[https://coolors.co/214029-dcedd5-bed4c2-4f378a-eaddff-ffffff-1a1a1a-404040](https://coolors.co/214029-dcedd5-bed4c2-4f378a-eaddff-ffffff-1a1a1a-404040)

---

#### Colores principales

La paleta principal está compuesta por diferentes tonalidades de verde, utilizadas para representar sostenibilidad, eficiencia y gestión responsable del consumo eléctrico.

- **Verde oscuro `#214029`**: color principal de la interfaz. Se utiliza en botones, llamadas a la acción, enlaces, elementos seleccionados y componentes que requieren mayor énfasis visual.
- **Verde claro `#DCEDD5`**: color complementario utilizado principalmente en fondos, secciones destacadas, bloques de información y superficies.
- **Verde medio `#BED4C2`**: utilizado en fondos secundarios, separadores, elementos de apoyo y diferentes superficies de la interfaz.

**Figura 2:** Colores principales

![Colores principales](../images/colors/colors2.png)

**Paleta en Coolors:**  
[https://coolors.co/214029-dcedd5-bed4c2](https://coolors.co/214029-dcedd5-bed4c2)

---

#### Colores secundarios

Los colores secundarios complementan la paleta principal y permiten establecer diferentes niveles de jerarquía visual dentro de la interfaz.

La paleta secundaria utiliza tonalidades moradas para diferenciar determinados elementos sin reemplazar el protagonismo de los colores verdes.

- **Morado `#4F378A`**: utilizado como color de acento en componentes secundarios, indicadores, elementos destacados y recursos visuales que requieren diferenciación.
- **Lavanda `#EADDFF`**: utilizado principalmente en fondos suaves, tarjetas y superficies asociadas a elementos de acento.

**Figura 3:** Colores secundarios

![Colores secundarios](../images/colors/colors3.png)

**Paleta en Coolors:**  
[https://coolors.co/4f378a-eaddff](https://coolors.co/4f378a-eaddff)

---

#### Colores neutros

Los colores neutros permiten estructurar la interfaz y garantizar una adecuada legibilidad de los contenidos.

- **Blanco `#FFFFFF`**: utilizado principalmente como fondo principal y superficie de diferentes componentes.
- **Negro suave `#1A1A1A`**: utilizado en títulos, encabezados y textos de mayor jerarquía.
- **Gris oscuro `#404040`**: utilizado en textos secundarios, descripciones, etiquetas y contenido informativo.

Estos colores proporcionan contraste y permiten complementar las paletas principal y secundaria.

**Figura 4:** Colores neutros

![Colores neutros](../images/colors/colors4.png)

**Paleta en Coolors:**  
[https://coolors.co/ffffff-1a1a1a-404040](https://coolors.co/ffffff-1a1a1a-404040)

---

#### Estilo visual

El estilo visual de **JouleTracker** busca mantener una interfaz limpia, moderna, tecnológica y enfocada en la información.

La combinación del **verde oscuro `#214029`** con los verdes **#DCEDD5** y **#BED4C2** constituye la base visual de la plataforma. El verde oscuro se utiliza para elementos de mayor importancia, mientras que los tonos claros permiten diferenciar secciones y superficies sin generar una apariencia saturada.

Los colores de acento **#4F378A** y **#EADDFF** se incorporan en componentes secundarios, indicadores y elementos que requieren una diferenciación visual respecto de los elementos principales.

Los colores neutros **#FFFFFF**, **#1A1A1A** y **#404040** proporcionan la estructura necesaria para fondos, títulos, textos y contenidos informativos.

Los componentes utilizan formas simples y bordes suavemente redondeados para mantener una apariencia moderna. Las tarjetas y bloques de información permiten agrupar contenidos relacionados y mejorar la organización visual.

#### Interactividad

Los elementos interactivos de **JouleTracker** proporcionan retroalimentación visual para indicar al usuario cuándo un elemento puede ser seleccionado, cuándo se encuentra activo o cuándo una acción ha sido realizada.

Los botones principales utilizan el **verde oscuro `#214029`** y pueden presentar variaciones sutiles de tono durante estados como `hover`, `focus` o `active`.

Los elementos seleccionados mantienen una diferenciación visual mediante el uso de los colores principales o secundarios, permitiendo identificar fácilmente la opción activa dentro de la interfaz.

Las tarjetas y componentes interactivos pueden utilizar cambios sutiles de elevación o sombra al pasar el cursor, proporcionando feedback inmediato sin generar distracciones.

Las transiciones son suaves y breves, buscando que las interacciones sean naturales y no interfieran con la comprensión de la información.

---

### 4.1.2.1. Responsividad

El diseño de **JouleTracker** está orientado a diferentes tamaños de pantalla, permitiendo adaptar la interfaz desde dispositivos móviles hasta computadoras de escritorio.

Los elementos se reorganizan de acuerdo con el espacio disponible, pasando de estructuras horizontales a verticales cuando es necesario. También se ajustan los tamaños, márgenes y espacios para mantener una correcta legibilidad.

La aplicación de principios responsive permite que las principales funcionalidades puedan utilizarse independientemente del dispositivo desde el cual se acceda a la plataforma.

#### Componentes

Los componentes mantienen un estilo visual consistente mediante el uso de la misma tipografía, colores y reglas de espaciado.

Los botones utilizan principalmente el **verde oscuro `#214029`** para las acciones principales, mientras que las acciones secundarias pueden utilizar estilos neutros o los colores de acento definidos en la paleta.

Las tarjetas permiten organizar información relacionada y presentar datos de manera diferenciada. Los fondos **#DCEDD5** y **#BED4C2** pueden utilizarse para generar diferentes niveles de agrupación visual.

Los indicadores y elementos secundarios pueden utilizar **#4F378A** y **#EADDFF** para establecer una diferenciación visual respecto de los elementos principales.

Los colores neutros **#FFFFFF**, **#1A1A1A** y **#404040** se utilizan para estructurar fondos, títulos, textos y contenido informativo.

#### Accesibilidad

Se prioriza un contraste adecuado entre textos y fondos para facilitar la lectura y mejorar la accesibilidad de la interfaz.

El **negro suave `#1A1A1A`** y el **gris oscuro `#404040`** se utilizan principalmente para textos sobre fondos claros, mientras que el **verde oscuro `#214029`** proporciona contraste para botones y otros elementos interactivos.

Los colores claros **#DCEDD5**, **#BED4C2** y **#EADDFF** se utilizan principalmente como fondos o superficies, evitando depender únicamente del color para comunicar información.

Además, los elementos interactivos deben ser accesibles mediante teclado y presentar estados de `focus` visibles.

Se utilizan etiquetas descriptivas y una estructura semántica adecuada para facilitar la interpretación de la interfaz mediante tecnologías de asistencia.

#### Animaciones suaves

Las interacciones utilizan transiciones sutiles para proporcionar retroalimentación sin sobrecargar visualmente la interfaz.

Entre los efectos considerados se encuentran:

- Cambio sutil de color en botones.
- Modificación visual de los elementos seleccionados.
- Elevación ligera de tarjetas durante el estado `hover`.
- Transiciones suaves entre estados.
- Aparición progresiva de determinados bloques de información.
- Microinteracciones en elementos interactivos.

Estas animaciones tienen como objetivo mejorar la experiencia de usuario y proporcionar una respuesta visual clara ante las acciones realizadas, manteniendo siempre una interfaz limpia y profesional.

---

## 4.1.3. Mobile Style Guidelines
Las pautas de estilo para dispositivos móviles de JouleTracker tienen como objetivo principal garantizar que los usuarios (jefes de hogar y administradores de pequeños negocios) puedan consultar su consumo eléctrico en tiempo real, visualizar el dashboard y reaccionar a las alertas preventivas de manera rápida y cómoda desde sus smartphones, priorizando la interacción táctil y la lectura a simple vista.

- Estructura general y Navegación

La experiencia móvil de JouleTracker está diseñada para interacciones breves y operativas.

Pantallas en una sola columna: Todos los gráficos de consumo y tablas de dispositivos se reorganizan verticalmente para evitar el desplazamiento horizontal (scroll horizontal).

Header y Bottom Navigation: La barra superior (Header) se mantiene compacta, mostrando únicamente el logotipo y las alertas críticas (ícono de campana). La navegación principal (Dashboard, Dispositivos, Perfil) se traslada a una barra de navegación inferior (Bottom Navigation Bar) fija, permitiendo que el usuario cambie de módulo fácilmente usando el pulgar.

Tarjetas de resumen (Cards): Los indicadores de consumo en tiempo real, proyecciones monetarias y alertas se presentan en tarjetas independientes con bordes redondeados y fondo blanco (#FFFFFF) o verde muy claro (#DCEDD5) sobre el fondo general, facilitando la separación visual.

- Componentes básicos y Touch UI

Los elementos interactivos están optimizados para la interacción táctil, evitando toques accidentales (fat-finger errors).

Zonas de interacción (Touch Targets): Todos los botones, enlaces y controles interactivos tienen un tamaño mínimo de 44x44 píxeles (o 48x48 dp), garantizando que sean fáciles de presionar.

Botones primarios: Ocupan el 100% del ancho del contenedor en pantallas móviles (con márgenes laterales), utilizando el verde oscuro (#214029) con texto blanco (#FFFFFF).

Botones secundarios: Mantienen el formato ancho completo pero utilizan fondo transparente con borde verde oscuro o fondo gris claro, destacando acciones menos críticas como "Cancelar" o "Ver historial".

Inputs de formulario: Los campos de texto (ej. inicio de sesión, configuración de umbrales) ocupan el ancho total de la pantalla, con un padding interno amplio y etiquetas (labels) situadas encima del campo, no a los lados.

- Tipografía en Mobile

Se mantiene el uso de las fuentes Inter y Roboto, pero se ajustan los tamaños y el interlineado para garantizar la legibilidad en pantallas pequeñas donde el dispositivo está más cerca del rostro del usuario.

Títulos principales (H1 / Inter): 20 px a 22 px (Bold). Utilizado para los títulos de cada sección (ej. "Tu Dashboard").

Subtítulos de tarjetas (H2 / Inter): 16 px a 18 px (SemiBold). Utilizado para nombrar métricas (ej. "Consumo Actual").

Texto general y descripciones (Roboto): 14 px a 16 px (Regular). Utilizado para las recomendaciones de ahorro o descripciones de alertas.

Texto secundario o de apoyo (Roboto): 12 px (Regular). Utilizado para fechas, horas de la última lectura IoT o etiquetas pequeñas.

- Visualización de Datos y Alertas (Data Viz)

- Dado que JouleTracker es una plataforma analítica basada en telemetría:

Gráficos simplificados: Los gráficos de líneas o barras (para el historial comparativo) ocultan las leyendas extensas o ejes complejos por defecto. El usuario puede tocar un punto específico del gráfico para ver el valor exacto (Tooltips adaptados a mobile).

Indicadores de estado (Tags): Se utilizan pastillas (pill-tags) de colores para identificar rápidamente el estado del consumo. Por ejemplo, texto verde oscuro sobre fondo verde claro (#BED4C2) para consumo normal, o el morado de acento (#4F378A) para destacar fugas o umbrales excedidos de forma que llamen la atención inmediatamente.


## 4.2. Information Architecture

La arquitectura de información de JouleTracker organiza los contenidos y funcionalidades de la plataforma de manera que los usuarios puedan acceder fácilmente a la información relacionada con el consumo energético.

La estructura diferencia entre el contenido informativo de la Landing Page y las funcionalidades propias de la aplicación web.

La Landing Page presenta el propósito y las principales características de JouleTracker, mientras que la aplicación concentra las funciones relacionadas con la consulta y gestión de información energética.

Esta separación permite que cada espacio responda a diferentes necesidades: informar a nuevos usuarios en la Landing Page y facilitar la gestión de información a los usuarios de la aplicación.

### 4.2.1. Organization Systems

#### Jerárquico

La estructura de JouleTracker sigue un sistema jerárquico en el que la **Landing Page** funciona como punto principal de acceso a la plataforma. Desde esta página, el usuario puede conocer el propósito de JouleTracker, revisar sus principales funcionalidades y acceder a la aplicación web.

La información se presenta de manera progresiva, comenzando con una introducción general de la plataforma y continuando con las características y funcionalidades que ofrece. Finalmente, el usuario puede dirigirse hacia la aplicación para interactuar directamente con sus herramientas.

Dentro de la aplicación web, el **Dashboard** funciona como punto central desde el cual el usuario puede acceder a las diferentes funcionalidades relacionadas con el monitoreo y gestión del consumo energético.

Esta organización permite que la información fluya de lo general a lo particular, facilitando la comprensión y exploración de la plataforma.

#### Modular y Seccional

La información de JouleTracker se encuentra organizada en diferentes secciones y módulos, cada uno enfocado en una función o tipo de contenido específico.

En la Landing Page, las secciones presentan de manera ordenada la información principal de la plataforma, sus características y los beneficios que ofrece. En la aplicación web, los módulos permiten organizar las funcionalidades relacionadas con el consumo energético y la gestión de la información.

Esta organización modular permite mantener una interfaz limpia y enfocada, evitando presentar toda la información en un único espacio. Además, facilita la incorporación de nuevas funcionalidades y permite que cada módulo pueda evolucionar sin afectar la estructura general de la plataforma.

### 4.2.2. Labeling Systems

#### Menú principal

Las etiquetas utilizadas en la navegación de JouleTracker son directas y permiten identificar fácilmente las principales secciones de la plataforma.

En la Landing Page se utilizan etiquetas orientadas a presentar el proyecto y sus funcionalidades, mientras que dentro de la aplicación se emplean nombres relacionados con la gestión y monitoreo del consumo energético.

El uso de etiquetas claras permite que el usuario pueda comprender qué contenido o funcionalidad encontrará al seleccionar cada opción, reduciendo la confusión durante la navegación.

#### Botones de acción

Los botones utilizan etiquetas breves y orientadas a la acción, permitiendo que el usuario comprenda rápidamente qué ocurrirá al interactuar con ellos.

Se utilizan expresiones como **"Get Started"**, **"Learn More"**, **"Add Device"**, **"View Details"** y **"Save"**, dependiendo de la acción correspondiente.

El uso de verbos facilita la toma de decisiones y proporciona una relación clara entre el texto del botón y la acción que ejecutará el sistema.

#### Formularios

Los campos de los formularios utilizan etiquetas sencillas y descriptivas para indicar la información que debe ingresar el usuario.

Se consideran etiquetas como **"Name"**, **"Email"**, **"Password"**, **"Device Name"** y **"Device Type"**.

Esta nomenclatura permite que los usuarios comprendan fácilmente qué información deben proporcionar y reduce la posibilidad de errores durante el ingreso de datos.


### 4.2.3. SEO Tags and Meta Tags

JouleTracker debe incorporar metaetiquetas básicas que permitan identificar correctamente el contenido de la Landing Page, mejorar su presentación en los motores de búsqueda y garantizar una correcta visualización en diferentes dispositivos.

**Título:** La etiqueta `title` define el nombre de la página que aparece en la pestaña del navegador. También permite identificar de manera clara el contenido principal del sitio.

    <title>JouleTracker | Monitoreo del consumo energético</title>

**Descripción:** La meta descripción proporciona un resumen breve del propósito de JouleTracker. Esta información puede utilizarse para presentar una descripción del sitio en los resultados de búsqueda.

    <meta
      name="description"
      content="JouleTracker permite monitorear y analizar el consumo energético para mejorar el uso eficiente de la energía."
    >

**Palabras clave:** El contenido de la plataforma utiliza términos relacionados con su propósito, como **consumo energético**, **monitoreo energético**, **eficiencia energética**, **energy monitoring** y **energy tracking**. Estas palabras ayudan a mantener una relación temática clara entre el contenido del sitio y su objetivo.

**Viewport:** La etiqueta viewport permite adaptar correctamente el contenido de la página al tamaño de pantalla del dispositivo, siendo fundamental para el diseño responsive.

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

**Robots:** Para las páginas públicas se puede utilizar la directiva `index, follow`, permitiendo que los motores de búsqueda indexen el contenido y sigan los enlaces disponibles.

    <meta name="robots" content="index, follow">

### 4.2.4. Searching Systems

La Landing Page de JouleTracker no requiere un sistema de búsqueda global, debido a que la información se encuentra distribuida en secciones específicas y puede ser consultada mediante la navegación principal.

En la aplicación web, un sistema de búsqueda puede ser útil para localizar rápidamente información cuando aumente la cantidad de dispositivos, registros o datos relacionados con el consumo energético.

Esta funcionalidad podría implementarse mediante un campo de búsqueda acompañado de filtros que permitan reducir los resultados según criterios como dispositivo, fecha, periodo o estado.

Actualmente, si esta funcionalidad no se encuentra implementada, se puede considerar como una mejora para futuras versiones de JouleTracker, especialmente para facilitar la consulta de grandes cantidades de información.

### 4.2.5. Navigation Systems

#### Navegación superior

La navegación principal de JouleTracker se encuentra ubicada en la parte superior de la Landing Page, permitiendo acceder directamente a las diferentes secciones informativas.

Esta ubicación facilita el acceso a la información principal y permite que el usuario pueda desplazarse por la página de manera rápida y sencilla.

Dentro de la aplicación web, la navegación permite acceder al Dashboard y a las diferentes funcionalidades relacionadas con el monitoreo energético.

#### Flujo lógico

El recorrido del usuario sigue una estructura progresiva que comienza en la Landing Page y continúa hacia la aplicación web.

El usuario puede conocer primero el propósito de JouleTracker, revisar sus funcionalidades y posteriormente acceder a la plataforma para utilizar sus herramientas.

El flujo general parte de la presentación de la plataforma, continúa con la exploración de sus características y termina con el acceso al Dashboard, desde donde se pueden consultar las funcionalidades principales.

Esta organización permite mantener un recorrido intuitivo y evita pasos innecesarios durante la interacción.

#### Navegación dentro de la aplicación

El **Dashboard** funciona como uno de los principales puntos de navegación dentro de la aplicación web.

Desde este espacio, el usuario puede acceder a las funcionalidades relacionadas con los dispositivos, el consumo energético y la información disponible en la plataforma.

La sección actualmente seleccionada debe diferenciarse visualmente mediante el color principal **#0066FF**, permitiendo que el usuario reconozca fácilmente dónde se encuentra dentro de la aplicación.

#### Footer con navegación secundaria

El footer complementa la navegación principal proporcionando acceso a información adicional relacionada con JouleTracker.

Puede incluir enlaces hacia información del proyecto, contacto, políticas, términos y otros recursos relevantes.

De esta manera, el menú principal puede mantenerse enfocado en las funcionalidades y secciones más importantes, mientras que el footer concentra enlaces secundarios.

#### Estructura modular

La navegación mantiene una estructura modular que permite incorporar nuevas secciones y funcionalidades conforme evolucione JouleTracker.

Esta organización facilita la escalabilidad de la plataforma, ya que nuevos módulos pueden incorporarse siguiendo los mismos patrones de navegación sin afectar significativamente la estructura existente.

Además, mantener una estructura consistente permite que los usuarios puedan familiarizarse rápidamente con nuevas funcionalidades a medida que estas sean incorporadas.


## 4.3. Landing Page UI Design.

La interfaz del Landing Page de JouleTracker busca comunicar de forma directa el problema que resolvemos y cómo lo resolvemos, sin que el usuario tenga que pensar mucho para entenderlo. La idea principal es que cualquier persona que entre a la página, ya sea un jefe de hogar o el dueño de un pequeño negocio, entienda en los primeros segundos que puede monitorear su consumo eléctrico en tiempo real y evitar sorpresas en su recibo de luz.

Para lograr esto, ordenamos el contenido de forma progresiva: primero captamos la atención con el mensaje principal y el llamado a la acción, luego mostramos las funcionalidades clave, después explicamos paso a paso cómo funciona la plataforma, y finalmente reforzamos la confianza del usuario con la sección "Nosotros" y los testimonios, antes de invitarlo a registrarse o escribirnos. Con esta estructura evitamos que el usuario se pierda navegando o se sature de información antes de entender el valor real del producto.

A nivel visual, todavía estamos en la etapa de wireframe, por lo que la interfaz se trabajó en escala de grises para enfocarnos en la jerarquía de la información y el orden de lectura, dejando la definición de colores, tipografía y demás elementos de identidad para la siguiente etapa del diseño. Aun así, se buscó que la distribución en bloques y el espaciado entre secciones dieran una sensación clara y ordenada, tanto en escritorio como en versión móvil.

## 4.3.1. Landing Page Wireframe.

Los wireframes del Landing Page de JouleTracker representan la primera versión estructurada de la página, antes de pensar en colores o estilos. Nos sirvieron para definir qué bloques debía tener la página, en qué orden mostrarlos y qué tan visible debía quedar cada elemento importante, como el mensaje principal o los botones de acción. Esta etapa nos permitió validar que la información clave apareciera desde el primer momento y que el recorrido del usuario tuviera sentido antes de invertir tiempo en el diseño final.

**Desktop**

En la versión desktop, el wireframe prioriza una hero section amplia con el mensaje "Tu consumo eléctrico bajo control", acompañada del botón "Comenzar gratis" y una navegación superior fija con acceso directo a cada sección. A partir de la cabecera, el contenido se organiza en bloques horizontales que muestran las funcionalidades clave de la plataforma, el funcionamiento en 4 pasos, una vista previa del panel de control, la sección "Nosotros" y los testimonios de usuarios, cerrando con un bloque de contacto. Esta distribución aprovecha el ancho completo de la pantalla y permite que el usuario recorra la página de forma escaneable, sin perder de vista el mensaje principal.

<img src="../images/figma/JouleTrackerWireframe I (desktop).png" alt="Wireframe desktop del Landing Page" width="700" />

El primer contacto del usuario con la parte funcional de JouleTracker ocurre en el flujo de autenticación. Aquí buscamos que iniciar sesión o recuperar el acceso a la cuenta sea rápido y no genere fricción, ya que es el paso previo a que la persona pueda ver su consumo eléctrico. Por eso mantuvimos el mismo header del resto del sitio, y acompañamos el formulario con un mensaje que recuerda el beneficio principal de la plataforma ("Gestiona tu energía desde cualquier lugar"), para que el usuario no pierda de vista por qué está ahí.

<img src="../images/figma/JouleTrackerWirframe 1.1.png" alt="Wireframe de Iniciar sesión" width="700" />
<img src="../images/figma/JouleTrackerWireframe 1.2.png" alt="Recuperar contraseña" width="700" />

**Si el usuario no tiene cuenta** 
Se puede registrar de una forma rapida, sencilla y segura.
<img src="../images/figma/JouleTrackerWireframe 2.1.png" alt="Wireframe de registro" width="700" />

Una vez que el usuario decide crear una cuenta, lo acompañamos en tres pasos: completar sus datos, verificar su correo y confirmar que todo salió bien. Dividimos este proceso en pantallas separadas en lugar de un solo formulario largo, para que se sienta más liviano y el usuario sepa siempre en qué parte del proceso está. En el registro reforzamos por qué vale la pena unirse (fácil de usar, datos seguros, impacto real), y cerramos con una confirmación clara de que la cuenta ya está lista para usarse.

<img src="../images/figma/JouleTrackerWireframe 2.2.png" alt="Wireframe de verificación" width="700" />

<img src="../images/figma/JouleTrackerWireframe 2.3.png" alt="Wireframe de registro exitoso" width="700" />


**Mobile**

En la versión mobile, la estructura se reorganiza en una sola columna, priorizando el mensaje principal y el botón "Comenzar gratis" para que sean lo primero que vea el usuario. La navegación se compacta en un menú hamburguesa para no ocupar espacio innecesario en la pantalla, y las secciones (funcionalidades, cómo funciona, nosotros, testimonios y contacto) se apilan una debajo de otra en el mismo orden que en desktop. Así mantenemos la misma lógica de lectura, pero adaptada a una pantalla más pequeña y a una navegación táctil.
<img src="../images/figma/JouleTrackerWireframe(mobile) 1.2.png" alt="Wireframe de inicio" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 1.1.png" alt="Wireframe de tu energía" width="700" /> 

<img src="../images/figma/JouleTrackerWireframe(mobile) 2.2.png" alt="Wireframe de funcionalidades" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 2.1.png" alt="Wireframe de todo en un solo lugar" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 3.2.png" alt="Wireframe de opción de como funciona" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 3.1.png" alt="Wireframe de como funciona" width="700" />

En la versión mobile del flujo de autenticación, simplificamos cada pantalla a lo esencial: un solo formulario visible a la vez, sin distracciones, para que iniciar sesión o crear una cuenta desde el celular se sienta tan rápido como hacerlo desde una laptop. Mantuvimos las mismas opciones de acceso rápido (Google, Apple, Facebook, Instagram) y los mismos pasos del registro (crear cuenta, verificar correo, confirmación), pero apilados en una sola columna y con botones más grandes, pensados para el dedo y no para el cursor.

<img src="../images/figma/JouleTrackerWireframe(mobile) 6.1.png" alt="Wireframe mobile de Iniciar sesión" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 6.2.png" alt="Wireframe mobile de Recuperar contraseña" width="700" />

<img src="../images/figma/JouleTrackerWireframe(mobile) 6.3.png" alt="Wireframe mobile de Recuperar contraseña" width="700" />

**Crear cuenta**

<img src="../images/figma/JouleTrackerWireframe(mobile) 7.1.png" alt="Wireframe mobile de Recuperar contraseña" width="700" />
<img src="../images/figma/JouleTrackerWireframe(mobile) 7.2.png" alt="Wireframe mobile de Recuperar contraseña" width="700" />
<img src="../images/figma/JouleTrackerWireframe(mobile) 7.3.png" alt="Wireframe mobile de Recuperar contraseña" width="700" />

## 4.3.2. Landing Page Mock-up.

Los mock-ups finales del Landing Page de JouleTracker representan la consolidación visual de todo lo planteado en los wireframes. En esta etapa incorporamos la paleta cromática de la marca, basada en tonos verdes junto con blanco y negro, para transmitir la idea de sostenibilidad, energía limpia y confianza que buscamos asociar con el producto. También se sumaron íconos, imágenes reales de dispositivos y espacios del hogar, y elementos decorativos como hojas, que refuerzan visualmente el concepto de eficiencia energética.

**Desktop**

En el mock-up desktop se evidencia una jerarquía visual clara, reforzada mediante el uso del verde institucional en botones, íconos y puntos de énfasis, combinado con fondos claros y bloques bien espaciados. La hero section destaca la propuesta de valor de JouleTracker acompañada de una imagen del dashboard en un laptop, dando una idea concreta del producto desde el primer momento. Las secciones posteriores mantienen la misma lógica del wireframe (funcionalidades, cómo funciona, vista previa de la plataforma, nosotros, testimonios y contacto), pero ahora con imágenes reales, íconos ilustrativos y una paleta consistente que facilita la comprensión rápida del producto.

<img src="../images/figma/JouleTrackerMockap(desktop).png" alt="Mock-up desktop del Landing Page" width="700" />

**Iniciar sesion**

<img src="../images/figma/JouleTrackerMockap(desktop) 1.1.png" alt="Mock-up desktop del Landing Page" width="700" />
<img src="../images/figma/JouleTrackerMockap(desktop) 1.2.png" alt="Mock-up desktop del Landing Page" width="700" />

**Registro**

<img src="../images/figma/JouleTrackerMockap(desktop) 2.1.png" alt="Mock-up desktop del Landing Page" width="700" />
<img src="../images/figma/JouleTrackerMockap(desktop) 2.2.png" alt="Mock-up desktop del Landing Page" width="700" />
<img src="../images/figma/JouleTrackerMockap(desktop) 2.3.png" alt="Mock-up desktop del Landing Page" width="700" />


**Mobile**

En la versión mobile del mock-up, la estructura se adapta a pantallas reducidas manteniendo la misma paleta de verdes, tipografía y jerarquía visual que en desktop. La navegación se compacta en un menú desplegable que aparece al tocar el ícono superior, dejando siempre visibles los accesos a Registrarte e Iniciar sesión. Las secciones se apilan en una sola columna: primero el mensaje principal con la imagen del dispositivo móvil, luego las funcionalidades en tarjetas de dos columnas, el paso a paso de "¿Cómo funciona?", la vista previa de la plataforma, la sección "Nosotros" con la misión, visión y equipo, y finalmente el bloque de contacto con los datos de la empresa. Esta adaptación busca que la propuesta de JouleTracker siga siendo clara y fácil de recorrer con el dedo, sin perder la identidad visual definida para desktop.

<img src="../images/figma/JouleTrackerMockap(mobile) 1.1.png" alt="Mock-up mobile del Landing Page" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.2.png" alt="Mock-up mobile de Inicio" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.3.png" alt="Mock-up mobile del menu" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.4.png" alt="Mock-up mobile de funcionalidades" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.5.png" alt="Mock-up mobile de menu" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.6.png" alt="Mock-up mobile de Cómo funciona" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.7.png" alt="Mock-up mobile de menu" width="350" />


<img src="../images/figma/JouleTrackerMockap(mobile) 1.8.png" alt="Mock-up mobile de nosotros" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 1.9.png" alt="Mock-up mobile de menu" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 2.1.png" alt="Mock-up mobile de contacto" width="350" />



**El usuario puede ingresar con su cuenta**

<img src="../images/figma/JouleTrackerMockap(mobile) 2.2.png" alt="Mock-up mobile verifica email." width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 2.3.png" alt="Mock-up mobile del Landing Page" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 2.4.png" alt="Mock-up mobile del Landing Page" width="350" />

**El usuario puede crear su propia cuenta**

<img src="../images/figma/JouleTrackerMockap(mobile) 2.5.png" alt="Mock-up mobile del Landing Page" width="350" />

<img src="../images/figma/JouleTrackerMockap(mobile) 2.6.png" alt="Mock-up mobile del Landing Page" width="350" />

## 4.4. Aplicación Web UX/UI Design.

La propuesta UX/UI del panel interno de JouleTracker está pensada para que el usuario, una vez registrado, entienda de un vistazo cómo va su consumo eléctrico y qué puede hacer al respecto. A partir de esa necesidad, la interfaz prioriza el acceso directo a los módulos más importantes (consumo, dispositivos, alertas, reportes y recomendaciones), la visualización rápida del estado actual mediante métricas clave, y la reducción de pasos para las acciones que el usuario repetirá con más frecuencia, como revisar su gasto del mes o atender una alerta.

### 4.4.1. Aplicación Web Wireframes.

Los wireframes de la aplicación definen la estructura base de las vistas más importantes del panel antes de aplicar el diseño visual final. En ellos se observa la distribución del sidebar de navegación, el header con los datos del usuario, las tarjetas de métricas, los gráficos de consumo y las tablas de detalle. Esta etapa permitió validar que la información más relevante para el usuario (cuánto está consumiendo, cuánto le está costando y qué puede optimizar) estuviera siempre visible, sin importar en qué módulo se encuentre.

**Desktop**

En escritorio, los wireframes muestran una estructura consistente en los siete módulos del panel: un sidebar fijo a la izquierda con acceso a Inicio, Consumo, Dispositivos, Alertas, Reportes, Recomendaciones y Configuración, y un área central que cambia según el módulo seleccionado. En **Inicio** y **Consumo** se prioriza un resumen visual del gasto eléctrico mediante tarjetas de métricas y gráficos de consumo. En **Dispositivos** y **Alertas** el foco pasa a tablas con el detalle de cada dispositivo o notificación. En **Reportes** se organiza la información histórica con filtros y comparativas, mientras que en **Recomendaciones** se muestran tarjetas de sugerencias personalizadas de ahorro. Finalmente, **Configuración** agrupa los datos de la cuenta, del hogar y las preferencias del usuario en bloques independientes. Esta consistencia entre módulos facilita que el usuario aprenda a usar el panel una sola vez y lo aplique en cualquier sección.

<img src="../images/figma/JouleTrackerDashboard(desktop) 1.1.png" alt="Wireframe del Dashboard - Inicio" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.2.png" alt="Wireframe del Dashboard - Consumo" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.3.png" alt="Wireframe del Dashboard - Dispositivos" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.4.png" alt="Wireframe del Dashboard - Alertas" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.5.png" alt="Wireframe del Dashboard - Reportes" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.6.png" alt="Wireframe del Dashboard - Recomendaciones" width="700" />
<img src="../images/figma/JouleTrackerDashboard(desktop) 1.7.png" alt="Wireframe del Dashboard - Configuraciones" width="700" />

**Mobile**

En la versión mobile del Dashboard, la navegación lateral se reemplaza por una barra inferior fija con acceso directo a los módulos más usados (Inicio, Consumo, Dispositivos, Alertas) y un botón "Más" que despliega el resto de opciones (Reportes, Recomendaciones, Configuración, Contacto y Cerrar sesión) en un menú lateral. El contenido de cada módulo se reorganiza en una sola columna, apilando las tarjetas de métricas y los gráficos que en desktop iban en fila, para que toda la información siga siendo legible sin necesidad de hacer scroll horizontal. Las tablas de Dispositivos y Alertas se simplifican a listas verticales con la información esencial de cada fila, y en Configuración los bloques de información personal, hogar, preferencias y notificaciones se apilan uno debajo del otro, manteniendo el mismo criterio de agrupación que en la versión de escritorio.

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.1.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.2.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.3.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.4.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.5.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.6.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.7.png" alt="Wireframe del Dashboard - Inicio" width="700" />

<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.8.png" alt="Wireframe del Dashboard - Inicio" width="700" />


<img src="../images/figma/JouleTrackerDashboard(Mobile) 1.9.png" alt="Wireframe del Dashboard - Inicio" width="700" />


### 4.4.2. Web Applications Wireflow Diagrams

<img src="../images/wireflows/wireflow1.png" alt="WireFlows - Registrarse" width="1200" />

<img src="../images/wireflows/wireflow2.png" alt="WireFlows - Consumo" width="1200" />

<img src="../images/wireflows/wireflow3.png" alt="WireFlows - Dispostivos" width="1200" />


### 4.4.3. Web Applications Mock-ups

Los mock-ups de JouleTracker muestran la versión visual final de la aplicación, incorporando la paleta de verdes, la tipografía y el espaciado definidos para la marca. En estas vistas se evidencia cómo la jerarquía visual y la arquitectura de información definidas en los wireframes se traducen en pantallas operativas, claras y consistentes tanto para el jefe de hogar como para el dueño de un pequeño negocio.

En escritorio, los mock-ups reflejan una interfaz de trabajo con navegación lateral persistente, tarjetas de métricas, gráficos y tablas orientadas a la lectura del consumo eléctrico. En mobile, la experiencia se reorganiza en bloques táctiles de una sola columna, priorizando la consulta rápida y las acciones esenciales.
<img src="../images/figma/Dashboard_Figma_(Desktop)_1.jpeg" alt="Dashboard Inicio" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_2.jpeg" alt="Dashboard Consumo" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_3.jpeg" alt="Dashboard Dispositivos" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_4.jpeg" alt="Dashboard Alertas" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_5.jpeg" alt="Dashboard Reportes" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_6.jpeg" alt="Dashboard Recomendaciones" width="700" />

<img src="../images/figma/Dashboard_Figma_(Desktop)_7.jpeg" alt="Dashboard Configuración" width="700" />

<img src="../images/figma/Iniciar cuenta_Figma_(Desktop)_1.jpeg" alt="Dashboard Configuración" width="700" />

<img src="../images/figma/Registrarse_Figma_(Desktop)_2.jpeg" alt="Dashboard Configuración" width="700" />

**Login and Register Web**

1) El header de la plataforma, con el logo, la navegación a las secciones del Landing Page (Inicio, Funcionalidades, Cómo funciona, Nosotros, Contáctanos) y el botón de Registrate, manteniendo la misma cabecera del resto del sitio.
2) Es la sección donde el usuario podrá ingresar su información, en el caso del login pide su correo y contraseña, mientras que para registrarse pide nombre completo, correo, contraseña y confirmación de contraseña.
3) Son los campos para rellenar la información solicitada, en el caso del login son solo dos campos, mientras que para registrarse son cuatro.
4) Son los textos interactivos, estos redirigen al usuario a otras secciones del sistema según indique el texto (por ejemplo, ir al registro desde el login, o volver al login desde recuperar contraseña).
5) El botón principal, en el caso del login permite iniciar sesión, mientras que en el registro permite crear la cuenta.
6) El bloque lateral de apoyo, que refuerza el mensaje de valor de la plataforma junto con los beneficios clave (datos en tiempo real, alertas personalizadas, acceso desde cualquier dispositivo, o en el registro: fácil de usar, datos seguros, impacto real).

<img src="../images/figma/Iniciar cuenta_Figma_(Desktop)_1.jpeg" alt="Dashboard Configuración" width="700" />

**Dashboard - Inicio**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema: Inicio, Consumo, Dispositivos, Alertas, Reportes, Recomendaciones y Configuración.
2) La sección superior con la vista general del consumo eléctrico del usuario, mostrando el consumo total, el costo estimado, el ahorro estimado y la cantidad de dispositivos activos.
3) Los gráficos de consumo de energía y distribución por dispositivos, que muestran de forma visual en qué se está yendo la electricidad del hogar o negocio.
4) Los paneles de consumo en tiempo real, comparativa de consumo y emisiones evitadas, que refuerzan al usuario el impacto directo de sus hábitos de consumo.
5) Los paneles de alertas recientes y recomendaciones para el usuario, mostrando lo más urgente que necesita revisar.

<img src="../images/figma/Dashboard_Figma_(Desktop)_1.jpeg" alt="Dashboard Inicio" width="700" />

**Consumo**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) La vista detallada del consumo eléctrico del periodo seleccionado, con las mismas métricas que Inicio pero enfocadas en el detalle del periodo actual.
3) Los gráficos de consumo por día, comparativa de consumo y el historial de consumo con fecha, costo y estado de cada registro.

<img src="../images/figma/Dashboard_Figma_(Desktop)_2.jpeg" alt="Dashboard Consumo" width="700" />


**Dispositivos**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) La sección con la vista general de los dispositivos conectados a la red eléctrica, mostrando cuántos dispositivos hay, el consumo total actual, el costo estimado del mes y el CO₂ evitado.
3) La lista detallada de dispositivos, mostrando su estado, consumo actual, consumo acumulado, costo y última actividad, con acciones para gestionarlos.
4) El botón principal de esta sección, el cual permite agregar un nuevo dispositivo a la red.

<img src="../images/figma/Dashboard_Figma_(Desktop)_3.jpeg" alt="Dashboard Dispositivos" width="700" />

**Alertas**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) La sección con la vista general de las alertas del usuario, mostrando cuántas están activas, cuántas se resolvieron, el total del mes y la reducción de alertas respecto al mes anterior.
3) La lista detallada de las alertas, filtrable por tipo, mostrando el mensaje, el dispositivo relacionado, la fecha, el estado y las acciones disponibles para cada una.

<img src="../images/figma/Dashboard_Figma_(Desktop)_4.jpeg" alt="Dashboard Alertas" width="700" />

**Reportes**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) El botón para generar un nuevo reporte y el selector de rango de fechas a analizar.
3) La sección con la vista general del periodo (consumo total, costo total, emisiones de CO₂ y días analizados) junto a los gráficos de consumo, comparativa, tendencia y el historial de reportes guardados.

<img src="../images/figma/Dashboard_Figma_(Desktop)_5.jpeg" alt="Dashboard Reportes" width="700" />

**Recomendaciones**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) La sección con la vista general del ahorro potencial, la reducción estimada, el CO₂ evitado y el número de recomendaciones activas.
3) Las tarjetas de recomendaciones personalizadas, filtrables por categoría, mostrando el ahorro estimado de cada una y un acceso para ver más detalles.
<img src="../images/figma/Dashboard_Figma_(Desktop)_6.jpeg" alt="Dashboard Recomendaciones" width="700" />

**Configuración**

1) La barra de navegación lateral de la plataforma, interactuando con ella el usuario puede navegar a las diferentes secciones del sistema.
2) La sección de información personal, donde el usuario administra su nombre, correo y teléfono.
3) La sección para cambiar la contraseña, manteniendo la cuenta segura.
4) La sección "Mi hogar", donde el usuario configura el tipo de vivienda, número de habitantes, ubicación y tarifa eléctrica para obtener recomendaciones más precisas.
5) La sección de preferencias de consumo (unidad de energía, moneda, formato de fecha y hora) y la sección de notificaciones, donde el usuario elige qué avisos quiere recibir.

<img src="../images/figma/Dashboard_Figma_(Desktop)_7.jpeg" alt="Dashboard Configuración" width="700" />

**Mobile**

1) La navegación se compacta en una barra inferior con acceso a los módulos más usados, dejando el resto en un menú desplegable.
2) Cada sección conserva las mismas métricas y funcionalidades de la versión desktop, pero reorganizadas en una sola columna para facilitar la lectura y la interacción táctil.
<img src="../images/figma/Dashboard_Figma_(Mobile)_3.jpeg" alt="Dashboard Iniciar sesión" width="700" />
<img src="../images/figma/Dashboard_Figma_(Mobile)_1.jpeg" alt="Dashboard Crear Cuenta" width="700" />

<img src="../images/figma/Dashboard_Figma_(Mobile)_2.jpeg" alt="Dashboard mobile" width="700" />



### 4.4.4. Web Applications User Flow Diagrams
Los User Flow Diagrams de JouleTracker representan los recorridos funcionales principales de los usuarios dentro de la plataforma, enfocándose en la navegación hacia las principales secciones del sistema. Los flujos consideran tanto la ruta esperada como posibles situaciones que pueden interrumpir o modificar el recorrido.

**User Goal 1:** Visualizar el consumo eléctrico actual.
Happy path: el usuario ingresa a JouleTracker, inicia sesión, accede al aplicacion, entra a la sección de consumo y visualiza su consumo eléctrico actual.
Unhappy path: el sensor está desconectado o no existe una lectura disponible; el sistema informa que el consumo no está disponible.
<img src="../images/userflow/isuserflow.png" alt="userflows - Inicio de sesion" width="1200" />

**User Goal 2:** Consultar el estado de los dispositivos registrados.
Happy path: el usuario ingresa a JouleTracker, inicia sesión, accede al Dashboard, entra a la sección Dispositivos y consulta el estado e información de sus sensores.
Unhappy path: un sensor está desconectado o no posee lecturas; el sistema muestra su última comunicación o informa que no existen datos disponibles.
<img src="../images/userflow/cruserflow.png" alt="userflows - Recomendaciones" width="1200" />

**User Goal 3:** Consultar el historial de consumo eléctrico.
Happy path: el usuario ingresa a JouleTracker, inicia sesión, accede al Dashboard, entra a la sección Reportes/Historial y visualiza sus registros históricos de consumo.
Unhappy path: no existen registros históricos; el sistema informa que no hay información disponible para consultar.
<img src="../images/userflow/chuserflow.png" alt="userflows - Consultar Historial" width="1200" />

**User Goal 4:** Consultar recomendaciones de ahorro energético.
Happy path: el usuario ingresa a JouleTracker, inicia sesión, accede al Dashboard, entra a la sección Recomendaciones y visualiza recomendaciones relacionadas con sus patrones de consumo.
Unhappy path: no existe suficiente información sobre el consumo; el sistema informa que no puede generar recomendaciones todavía.
<img src="../images/userflow/cduserflow.png" alt="userflows - Consultar Dispositivos" width="1200" />


## 4.5. Aplicación Web Prototyping.

La fase de prototipado de JouleTracker nos permitió simular la navegación real de la plataforma antes de pensar en el desarrollo. Con esto validamos que la arquitectura de información, los componentes de interfaz y los flujos que definimos en los wireframes y wireflows realmente tuvieran sentido cuando alguien los recorre de principio a fin, tanto en escritorio como en mobile. Además del prototipo navegable en Figma, dejamos también evidencia en video del recorrido, para mostrar cómo se comporta la interfaz al interactuar con ella.

**Escritorio**

<img src="../images/figma/desktop-prototype.png" alt="desktop-prototype" width="700" />

https://www.figma.com/proto/I9Hbim3oES3bOynqQrzlHw/JouleTracker_Mockap-II--Desktop-?node-id=24-13&t=ywhOr6HZ8TOlJlUd-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=24%3A13

**Mobile**

<img src="../images/figma/mobile-prototype.png" alt="mobileprototype" width="700" />

https://www.figma.com/proto/2cOm4G2UT14h4DdrItKjsA/JouleTracker_Mockap_mobile?node-id=2-66&t=e5ma48eTjakvBbnU-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1

**Video prototype**

https://drive.google.com/file/d/1NVVftMkgkf8UINHr9ddtzFL6ZltgTxzm/view?usp=sharing


## 4.6. Domain-Driven Software Architecture



### 4.6.1. Design-Level Event Storming

En esta sección se detalla el proceso de Design-Level EventStorming realizado por el equipo para perfeccionar el modelo del dominio de JoulTracker. Partiendo del Big Picture, profundizamos en el comportamiento interno del sistema para alcanzar el mayor nivel de detalle arquitectónico posible.

Primero, refinamos la línea de tiempo original, eliminando eventos redundantes o procesos manuales que quedaban fuera del alcance tecnológico de la plataforma. Sobre este flujo depurado, incorporamos los elementos tácticos del Domain-Driven Design: Actores y Comandos para representar las intenciones, Read Models para la interfaz gráfica, Políticas para las reglas automáticas y de negocio, Sistemas Externos, y Agregados (Aggregates) como responsables de procesar las operaciones y emitir los eventos de dominio. Este nivel de granularidad nos permitió consolidar y justificar las fronteras definitivas de nuestros Bounded Contexts.

Bounded Context 1: Identity & Access Management

Este contexto delimitado constituye el núcleo de seguridad y gestión de accesos para los usuarios residenciales y comerciales dentro de la plataforma JoulTracker. Se identificaron entidades clave como Usuario, Credenciales y Sesión, junto con conceptos del lenguaje ubicuo como token y autenticación. A partir de comandos como Register User y Log In, se generan eventos como User registered y User authenticated. Asimismo, se definieron políticas de seguridad automatizadas, como el envío de códigos de verificación tras el registro inicial y el bloqueo preventivo de cuentas tras detectar múltiples intentos fallidos de acceso.

![bounded context 1](../images/design-level-event-storming/bc1.png)


Bounded Context 2: Device & Telemetry Management

Este contexto delimitado centraliza la gestión del hardware IoT y la ingesta física de datos hacia la plataforma. Se identificaron entidades como SensorDevice y Telemetry, junto con conceptos del lenguaje ubicuo como payload y heartbeat. A partir de comandos como Register Sensor y Send Telemetry Data, se generan eventos como Sensor registered y Data received. Se establecieron políticas reactivas críticas para mantener la consistencia del estado del hardware, como la desconexión automática del sensor al detectar un timeout prolongado en la red y su posterior reconexión automática al recuperar la transmisión.

![bounded context 2](../images/design-level-event-storming/bc2.png)

Bounded Context 3: Dashboard & Energy Analytics

Este contexto conforma el núcleo analítico de JoulTracker, responsable de procesar la telemetría y calcular el gasto energético en tiempo real. Se manejan entidades como ConsumptionMetric y TariffPlan, utilizando términos como kilovatio-hora (kWh) y estimación monetaria. Mediante comandos como Calculate Energy Consumption y Calculate Estimated Cost, el sistema emite eventos como Energy consumption calculated y Estimated cost calculated. Las políticas de este contexto aseguran la actualización continua del dashboard cada vez que se ingesta nueva data y la conversión automática del consumo a moneda local según la tarifa vigente configurada.

![bounded context 3](../images/design-level-event-storming/bc3.png)

Bounded Context 4: Profiles & History Management

Este contexto delimitado gestiona la información personal de los usuarios y la consolidación estructurada de sus series temporales de consumo. Destacan entidades como UserProfile e HistoricalLog. A través de comandos como Update User Profile y Filter Consumption History, el sistema dispara eventos como Profile updated y History date range filtered. Una política clave en este módulo es la consolidación diaria automatizada (a través de disparadores de tiempo o cronjobs), que congela y empaqueta las lecturas cada 24 horas para garantizar consultas históricas eficientes sin sobrecargar la base de datos.

![bounded context 4](../images/design-level-event-storming/bc4.png)

Bounded Context 5: Alerting & Energy Optimization

Este contexto es el motor de prevención y optimización energética de la plataforma. Gira en torno a entidades como ConsumptionThreshold y AlertNotification, integrando conceptos como umbral de advertencia y patrón de consumo. A partir de comandos como Set Consumption Limit y Evaluate Consumption Thresholds, se originan eventos como Consumption limit set y Abnormal consumption detected. Sus políticas son altamente reactivas: evalúan cada nuevo registro contra las metas del usuario para despachar notificaciones inmediatas o generar recomendaciones de ahorro de forma automática si se detectan patrones anómalos.

![bounded context 5](../images/design-level-event-storming/bc5.png)

Bounded Context 6: Facility & Small Business Analytics

Este contexto delimitado provee las herramientas avanzadas de estructuración física para el segmento comercial (MYPE). Se identificaron entidades como BusinessArea y conceptos como mapeo de zonas y rendimiento de equipamiento. Comandos como Create Business Area y Compare Areas Consumption desencadenan eventos clave como Business area registered y Area consumption compared. Las políticas de este contexto automatizan la agregación de métricas por zona y alertan sobre consumos atípicos (fugas energéticas o maquinaria encendida por error) cuando los locales comerciales se encuentran fuera de su horario de atención.

![bounded context 6](../images/design-level-event-storming/bc6.png)

Se adjunta el enlance del table de miro con el proceso: [miro](https://miro.com/welcomeonboard/TnpJZmYyak5sRFNiYk9yemozbUJtUjBLZDZyYUpTek9McmxaMk9lM0VlTkFEZy81cU5OWWxrZ0U2Rkp0aUxVbWxMOXhrbDEvNkU5QTE3djZjbDNXb0tKa0EydzdPN20yN3dxUXNXSzdXb1J4ZDJITG5ndnJXN1piUnEyeEJpdEl3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=815831854787)

### 4.6.2. Software Architecture Context Diagram


El Diagrama de Contexto (Nivel 1 del modelo C4) establece las fronteras de JouleTracker, ofreciendo una visión de alto nivel sobre cómo la plataforma se integra dentro de su entorno operativo. Este nivel abstrae los detalles internos de implementación y representa al sistema como una única entidad central, destacando exclusivamente las interacciones con los actores humanos y los sistemas de software o hardware externos.

Para este proyecto, el diagrama detalla la relación entre la plataforma y sus principales usuarios (el Jefe de Hogar y el Administrador de Negocio), evidenciando cómo consumen los servicios de monitoreo energético. Asimismo, ilustra la dependencia crítica con el ecosistema de hardware (Sensores IoT) para la ingesta continua de telemetría en tiempo real. Finalmente, establece los límites de responsabilidad del sistema al delegar procesos operativos clave a servicios de terceros, específicamente la gestión de cobros de suscripciones a la pasarela de pagos (Stripe) y la emisión de notificaciones transaccionales al proveedor de correos (Brevo).

El propósito de esta vista es proporcionar una comprensión clara y no técnica del alcance del sistema, el flujo principal de valor y sus dependencias tecnológicas externas.

![context](../images/Architecture-Diagrams/C4Context01.png)

### 4.6.3. Software Architecture Container Diagrams


El Diagrama de Contenedores (Nivel 2 del modelo C4) realiza un acercamiento al sistema central de JouleTracker para revelar su arquitectura de software interna. En este nivel, el sistema se descompone en unidades técnicas de ejecución y despliegue separadas, conocidas como contenedores, mostrando sus responsabilidades específicas, la distribución del trabajo y las decisiones tecnológicas de alto nivel adoptadas por el equipo de desarrollo.

Para la plataforma JouleTracker, el diagrama ilustra una separación arquitectónica clara. Por un lado, se expone la interfaz de usuario a través de una aplicación web interactiva (Single-Page Application) y un sitio promocional (Landing Page), mediante los cuales interactúan los distintos tipos de clientes. Por otro lado, se detalla el núcleo operativo alojado en una Backend API estructurada con Spring Boot, la cual encapsula la lógica de los dominios, y finalmente, el motor de almacenamiento persistente representado por una base de datos relacional.

Adicionalmente, esta vista mapea el flujo de los datos especificando los protocolos de comunicación utilizados (como llamadas HTTPS/REST y conexiones a base de datos). También evidencia que es la Backend API la que asume la responsabilidad exclusiva de orquestar la ingesta directa desde los sensores IoT y la integración segura con los servicios de terceros (Stripe y Brevo) identificados en el nivel anterior.

![container](../images/Architecture-Diagrams/C4Container01.png)


### 4.6.4. Software Architecture Components Diagrams

Al cierre del Sprint 4 se actualizó la vista de componentes (nivel 3 del modelo C4) para representar la estructura de la Backend API, la Web Application y la Landing Page de JouleTracker. Los componentes se agrupan por responsabilidad funcional y se identifican mediante clases y servicios presentes en el código fuente. Las agrupaciones no implican servicios desplegados de forma independiente: los tres productos mantienen sus respectivos límites de contenedor.

#### Backend API — Component Diagram

La API REST implementada con Java y Spring Boot organiza sus responsabilidades mediante módulos de dominio, servicios de aplicación, adaptadores de entrada y adaptadores de persistencia e integración. La entrada HTTP utiliza Spring MVC y Spring Security; la autorización y la autenticación de las rutas se aplican según la configuración de seguridad. La persistencia se realiza mediante Spring Data JPA sobre Supabase PostgreSQL. Stripe y Brevo se integran a través de adaptadores REST.

![Diagrama de componentes C4 de la Backend API al cierre del Sprint 4](../images/Architecture-Diagrams/C4ComponentBackendSprint4.png)

*Figura. Vista de componentes de la Backend API. Las flechas grises representan el flujo de entrada HTTP y el acceso a persistencia; las azules destacan dependencias funcionales seleccionadas. Los componentes agrupan clases relacionadas, no unidades de despliegue independientes.*

| Componente / módulo | Tecnología y elementos representativos | Responsabilidad |
|---|---|---|
| IAM | Spring Security, `AuthenticationController`, `IamContextFacade`, `JwtAuthenticationFilter` | Autenticación, verificación de correo, recuperación de contraseña y control de acceso. |
| Users | Spring Boot, `UsersController`, `IamUserAccountAclAdapter` | Modificación del perfil, cambio de contraseña, desactivación y moderación de cuentas. |
| Devices | Spring Boot, `DevicesController`, `SensorsController`, `DevicesContextFacade` | Registro y consulta de equipos, sensores y perfiles de electrodomésticos. |
| Energy | Spring Boot, `TelemetryController`, `EnergyMeasurementCommandServiceImpl`, `EnergyContextFacade` | Ingesta de telemetría, agregación de lecturas, historial y comparativas de consumo. |
| Alerts | Spring Boot, `AlertsController`, `MonthlyGoalsController`, `MonthlyConsumptionThresholdController`, `NotificationPreferencesController` | Alertas, metas mensuales, umbrales de consumo y preferencias de notificación. |
| Business Energy | Spring Boot, `BusinessAreasController`, `BusinessEnergyContextFacade` | Organización de áreas de negocio MYPE y destinatarios de alertas críticas. |
| Monitoring Space | Spring Boot, `HomeConfigurationController`, `HomeConfigurationService` | Configuración persistente del hogar, incluida la tarifa energética. |
| Recommendations | Spring Boot, `RecommendationsController`, `DynamicRecommendationGeneratorService` | Gestión y generación de recomendaciones de ahorro energético. |
| Billing | Spring Boot, `SubscriptionsController`, `CancelSubscriptionUseCaseImpl` | Checkout, consulta, confirmación y cancelación de suscripciones. |
| Persistencia | Spring Data JPA, repositorios y entidades de persistencia de los módulos | Almacenamiento y recuperación de datos en PostgreSQL. |
| Integración externa | `BrevoEmailService`, `BrevoRestClient`, `StripeRestCheckoutGateway` | Envío de correos transaccionales y comunicación con Stripe. |

Las dependencias funcionales principales se detallan a continuación para complementar las relaciones visibles en el diagrama, sin representar cada importación o clase como un componente independiente.

| Origen | Destino | Dependencia verificada |
|---|---|---|
| Users | IAM | `IamUserAccountAclAdapter` utiliza el repositorio de usuarios y el servicio de hash de contraseña de IAM. |
| Devices | Business Energy | `SensorCommandServiceImpl` consulta `BusinessAreaRepository` al asociar sensores con áreas de negocio. |
| Energy | Devices / Alerts | `EnergyMeasurementCommandServiceImpl` utiliza `DevicesContextFacade` y `AlertCommandService` para procesar la telemetría y evaluar alertas. |
| Alerts | Energy | `MonthlyConsumptionThresholdService` consulta `EnergyContextFacade`; `MonthlyGoalQueryServiceImpl` utiliza `EnergyMeasurementRepository`. |
| Alerts | IAM / Devices / Business Energy | `AlertCommandServiceImpl` utiliza las fachadas de IAM y Devices; `CriticalAlertNotificationService` consulta IAM y Business Energy, las preferencias de notificación y el servicio de correo. |
| Business Energy | Devices / Energy | `BusinessAreaQueryServiceImpl` consulta telemetría y mediciones asociadas a los dispositivos de las áreas. |
| Monitoring Space | IAM | `HomeConfigurationController` utiliza `IamContextFacade` y la identidad autenticada. |
| Recommendations | Devices / Energy | `DynamicRecommendationGeneratorService` utiliza ambas fachadas para generar recomendaciones dinámicas. |
| Billing | Stripe | `StripeRestCheckoutGateway` realiza las peticiones al servicio de pagos; `SubscriptionsController` recibe los webhooks. |

#### Web Application — Component Diagram

La aplicación web implementada con Angular y TypeScript organiza la interfaz por módulos funcionales. Las vistas consumen servicios de aplicación y adaptadores de API que gestionan el estado y la comunicación HTTP. El enrutamiento se configura en `app.routes.ts` y el acceso se controla mediante los guards de IAM, de administración y de segmento. El interceptor `iamInterceptor` se registra en `app.config.ts` para la comunicación con la Backend API. Los adaptadores que extienden `BaseApi` reutilizan su infraestructura común.

![Diagrama de componentes C4 de la Web Application al cierre del Sprint 4](../images/Architecture-Diagrams/C4ComponentFrontendSprint4.png)

*Figura. Vista de componentes de la Web Application. Se agrupan vistas, stores y adaptadores HTTP según sus responsabilidades funcionales.*

| Componente | Clases / elementos representativos | Responsabilidad |
|---|---|---|
| Navegación y acceso | `app.routes.ts`, `iamGuard`, `adminGuard`, `homeownerGuard`, `businessGuard` | Enrutamiento, navegación y control de acceso según el tipo de usuario. |
| IAM y suscripciones | `IamStore`, `IamApi` | Sesión, registro, recuperación de contraseña y gestión de planes. |
| Consumo y metas | `ConsumptionStore`, `ConsumptionApi`, `MonthlyGoalWidgetComponent` | Indicadores, gráficos de consumo y seguimiento de metas mensuales. |
| Dispositivos | `DevicesStore`, `DevicesApi` | Registro, consulta y gestión de dispositivos. |
| Sensores IoT | `SensorsStore`, `SensorsApi` | Monitoreo de sensores y su asociación con áreas. |
| Áreas de negocio | `AreasStore`, `AreasApi` | Administración de áreas y destinatarios de alertas críticas. |
| Alertas | `AlertsStore`, `AlertsApi` | Visualización, clasificación y marcado de alertas como leídas. |
| Recomendaciones | `RecommendationsStore`, `RecommendationsApi` | Presentación de recomendaciones de ahorro energético. |
| Reportes | `ReportsStore`, `ReportsApi` | Consulta del historial de consumo y exportación de reportes. |
| Configuración | `ConfigurationViewComponent`, `HomeConfigurationApi`, `MonthlyConsumptionThresholdApi`, `NotificationPreferencesApi` | Configuración del hogar, umbrales y preferencias de notificación. |
| Administración | `AdminDashboardComponent`, `AdminUsersComponent`, `AdminAlertsComponent`, `AdminRecommendationsComponent` | Moderación de usuarios y gestión administrativa de alertas y recomendaciones. |
| Comunicación HTTP | `HttpClient`, `iamInterceptor`, `BaseApi` | Peticiones REST/JSON, autorización y soporte de comunicación compartida. |

Los componentes de la Web Application se comunican con la Backend API mediante HTTPS y JSON en producción, utilizando JWT en las operaciones que requieren autenticación. La aplicación cliente no accede directamente a la base de datos. Las fuentes editables de los diagramas se mantienen junto con las imágenes en formato DOT.

#### Landing Page — Component Diagram

La Landing Page se implementa como un sitio estático mediante HTML5, CSS3 y JavaScript modular, publicado en GitHub Pages según la URL canónica declarada en `index.html`. Al cierre del Sprint 4, la presentación de beneficios, segmentos objetivo y planes se integra con el flujo de acceso y registro de la Web Application. La interacción se ejecuta en el navegador, sin requerir un framework de interfaz ni acceso directo a PostgreSQL.

![Diagrama de componentes C4 de la Landing Page al cierre del Sprint 4](../images/Architecture-Diagrams/C4ComponentLandingSprint4.png)

*Figura. Vista de componentes de la Landing Page. Las flechas representan dependencias entre recursos, acceso al almacenamiento local y navegación o contenido embebido de sistemas externos.*

| Componente | Tecnología y elementos representativos | Responsabilidad |
|---|---|---|
| Presentación y navegación hacia el producto | HTML5, `index.html` | Presentación de la propuesta de valor, beneficios, segmentos, planes y enlaces de acceso y registro. |
| Interacción y navegación | JavaScript, `js/main.js` | Navegación responsive, pestañas por segmento, carrusel, preguntas frecuentes, animaciones y validación local del formulario de contacto. |
| Páginas legales | HTML5, `terms.html`, `privacy.html` | Exposición de los términos del servicio y la política de privacidad. |
| Interacción legal | JavaScript, `js/legal.js` | Selección de idioma y aplicación de traducciones en las páginas legales. |
| Internacionalización | JavaScript, `js/i18n.js` | Diccionarios ES/EN y resolución de claves de traducción mediante `t()`. |
| Diseño visual | CSS3, `css/styles.css` | Estilos comunes, distribución responsive y adaptación visual de la interfaz. |

Los módulos `main.js` y `legal.js` importan los recursos de `i18n.js` y conservan la preferencia de idioma mediante la clave `jt-lang` de `localStorage`. Los enlaces de acceso, registro, segmento y plan dirigen al usuario a la Web Application desplegada en Render. Los videos About-the-Product y About-the-Team se incorporan mediante iframes de YouTube; Google Maps proporciona información de ubicación y direcciones. El formulario de contacto realiza validaciones y muestra una confirmación local de envío simulado, sin una integración de envío real implementada en esta versión. La Landing Page no realiza llamadas directas a la Backend API para estas operaciones.

La fuente editable del diagrama se conserva en formato DOT junto a su imagen PNG.

## 4.7. Software Object-Oriented Design

En esta sección se presenta el diseño orientado a objetos de los productos de software que integran la plataforma JouleTracker. De acuerdo con las directrices de Domain-Driven Design (DDD) y los principios de Clean Architecture, se detalla la estructura estática de clases, interfaces, atributos, métodos, visibilidades y relaciones que dan soporte tanto a los servicios de backend como a la aplicación cliente web.

### 4.7.1. Class Diagrams

El diseño orientado a objetos de JouleTracker al cierre del Sprint 4 se documenta mediante vistas UML por contexto. Se consideran las declaraciones del Backend Java/Spring Boot y de la Web Application Angular que materializan las reglas de negocio, los contratos de persistencia y los flujos de integración. Se han separado los diagramas extensos para facilitar su lectura y mantenimiento.

**Convenciones:** `+` público, `-` privado, `#` protegido y `~` acceso de paquete; flecha continua para referencias tipadas, discontinua para dependencias por firma y triángulo vacío para generalización o realización. Las vistas muestran miembros representativos (se omiten accesores repetitivos, algunos miembros y código generado); el inventario adjunto conserva las declaraciones extraídas. La marca `[*]` indica una referencia multivaluada declarada. No se interpreta un identificador escalar como asociación de objetos ni se asignan cardinalidades no demostradas por el código.

#### 4.7.1.1. Backend API Class Diagrams (RESTful Web Services)

Los módulos del Backend mantienen la separación de responsabilidades entre dominio, aplicación, interfaces REST e infraestructura. Se documentan las entidades y agregados, puertos de repositorio, servicios de aplicación y controladores relevantes para el alcance del Sprint 4.

##### IAM – identidad y autenticación

![IAM – identidad y autenticación](../images/Uml-Diagram/Sprint4/BE-IAM.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-IAM.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-IAM.dot).

##### IAM – recuperación y verificación

![IAM – recuperación y verificación](../images/Uml-Diagram/Sprint4/BE-IAM-Tokens.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-IAM-Tokens.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-IAM-Tokens.dot).

##### Users – gestión y moderación

![Users – gestión y moderación](../images/Uml-Diagram/Sprint4/BE-Users.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Users.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Users.dot).

##### Devices – dispositivos y sensores

![Devices – dispositivos y sensores](../images/Uml-Diagram/Sprint4/BE-Devices.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Devices.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Devices.dot).

##### Devices – servicios y controladores

![Devices – servicios y controladores](../images/Uml-Diagram/Sprint4/BE-Devices-Services.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Devices-Services.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Devices-Services.dot).

##### Energy – mediciones y consultas

![Energy – mediciones y consultas](../images/Uml-Diagram/Sprint4/BE-Energy.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Energy.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Energy.dot).

##### Alerts – gestión de alertas

![Alerts – gestión de alertas](../images/Uml-Diagram/Sprint4/BE-Alerts.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Alerts.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Alerts.dot).

##### Alerts – metas mensuales

![Alerts – metas mensuales](../images/Uml-Diagram/Sprint4/BE-MonthlyGoals.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-MonthlyGoals.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-MonthlyGoals.dot).

##### Alerts – umbrales y preferencias

![Alerts – umbrales y preferencias](../images/Uml-Diagram/Sprint4/BE-Thresholds.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Thresholds.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Thresholds.dot).

##### Billing – suscripciones

![Billing – suscripciones](../images/Uml-Diagram/Sprint4/BE-Billing.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Billing.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Billing.dot).

##### Business Energy – áreas de negocio

![Business Energy – áreas de negocio](../images/Uml-Diagram/Sprint4/BE-Business.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Business.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Business.dot).

##### Monitoring Space – configuración del hogar

![Monitoring Space – configuración del hogar](../images/Uml-Diagram/Sprint4/BE-Home.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Home.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Home.dot).

##### Recommendations – recomendaciones

![Recommendations – recomendaciones](../images/Uml-Diagram/Sprint4/BE-Recommendations.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/BE-Recommendations.puml) · [DOT](../images/Uml-Diagram/Sprint4/BE-Recommendations.dot).

#### 4.7.1.2. Frontend Web Application Class Diagram (JouleTracker Web App)

Las vistas Angular se organizan en componentes de presentación, stores reactivos, modelos e interfaces de dominio y clientes API. Se incluyen los contratos incorporados para metas, umbrales, preferencias, configuración del hogar y suscripciones.

##### Angular – IAM y suscripciones

![Angular – IAM y suscripciones](../images/Uml-Diagram/Sprint4/FE-IAM.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-IAM.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-IAM.dot).

##### Angular – dispositivos

![Angular – dispositivos](../images/Uml-Diagram/Sprint4/FE-Devices.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Devices.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Devices.dot).

##### Angular – sensores

![Angular – sensores](../images/Uml-Diagram/Sprint4/FE-IoT.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-IoT.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-IoT.dot).

##### Angular – consumo y metas

![Angular – consumo y metas](../images/Uml-Diagram/Sprint4/FE-Consumption.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Consumption.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Consumption.dot).

##### Angular – alertas

![Angular – alertas](../images/Uml-Diagram/Sprint4/FE-Alerts.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Alerts.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Alerts.dot).

##### Angular – áreas de negocio

![Angular – áreas de negocio](../images/Uml-Diagram/Sprint4/FE-Business.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Business.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Business.dot).

##### Angular – configuración

![Angular – configuración](../images/Uml-Diagram/Sprint4/FE-Settings.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Settings.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Settings.dot).

##### Angular – reportes y recomendaciones

![Angular – reportes y recomendaciones](../images/Uml-Diagram/Sprint4/FE-Reports.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Reports.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Reports.dot).

##### Angular – administración

![Angular – administración](../images/Uml-Diagram/Sprint4/FE-Admin.png)

Fuente editable: [PlantUML](../images/Uml-Diagram/Sprint4/FE-Admin.puml) · [DOT](../images/Uml-Diagram/Sprint4/FE-Admin.dot).

#### 4.7.1.3. Landing Page

La Landing Page emplea HTML, CSS y funciones JavaScript procedurales, sin clases de aplicación propias en el código suministrado. Por ello no corresponde introducir un diagrama de clases ficticio; su estructura funcional se representa en la sección 4.6.4.

**Inventario técnico:** [Declaraciones de clases e interfaces del Sprint 4](../images/Uml-Diagram/Sprint4/Inventario-UML-Sprint4.md).

## 4.8. Database Design

### 4.8.1. Database Diagrams

Al cierre del Sprint 4, los diagramas de persistencia de JouleTracker se actualizan de acuerdo con las entidades JPA de la Backend API y las migraciones PostgreSQL V002–V010 versionadas en el repositorio Backend. La migración V001 corresponde al diseño histórico para MySQL y no se toma como esquema objetivo de PostgreSQL. Las vistas representan 18 tablas distribuidas en los contextos funcionales implementados, incluyendo las nuevas metas, umbrales, preferencias, suscripciones, recomendaciones y configuraciones del hogar.

**Convenciones y alcance.** PK: clave primaria; FK: clave foránea declarada; UQ: unicidad; NN: no nulo; IX: índice; CK: restricción CHECK. Las líneas continuas identifican relaciones declaradas mediante claves foráneas en JPA o SQL; las discontinuas, referencias lógicas mediante identificadores, sin FK comprobada en los archivos revisados. Los tipos temporales marcados con asterisco corresponden a una representación inferida del mapeo JPA, no a una consulta directa del catálogo. Las tablas externas aparecen abreviadas para mantener la legibilidad de cada vista. No se afirma que el esquema físico de Supabase coincida íntegramente con estas definiciones.

#### 1. IAM and User Management Database Diagram

Las entidades `UserEntity`, `RoleEntity`, `UserRoleEntity`, `EmailVerificationTokenEntity` y `PasswordResetTokenEntity` sustentan IAM y gestión de usuarios. La tabla de enlace establece la asociación entre usuarios y roles, con unicidad del par. V002 declara claves foráneas de los tokens y de la tabla de enlace con eliminación en cascada. Los identificadores se muestran conforme al modelo Java vigente, que utiliza `Long`; V002 define UUID para `users`, `roles` y `user_roles` y las referencias asociadas. Esta discrepancia debe contrastarse con el esquema desplegado antes de aplicar migraciones.

![IAM and User Management Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-IAM.png)

**Figura:** Modelo de persistencia de IAM and User Management al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-IAM.dot).

#### 2. Monitoring Space Database Diagram

`home_configurations` conserva la configuración por usuario (US-48), incluyendo tipo de inmueble, ocupantes, ubicación y tarifa. V007 define la clave primaria por usuario, valores por defecto y validaciones para tipo y cantidad de ocupantes. La tarifa se almacena como texto.

![Monitoring Space Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Home.png)

**Figura:** Modelo de persistencia de Monitoring Space al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Home.dot).

#### 3. Device Management Database Diagram

`devices`, `sensors` y `appliance_profiles` registran dispositivos, sensores y perfiles de electrodomésticos. Las asociaciones por identificador con dispositivo y perfil son referencias lógicas. V003 agrega el identificador de área de negocio y V008 declara su clave foránea con `ON DELETE SET NULL` (US-32). V008 también depura asociaciones inválidas, considerando la titularidad del área y del sensor.

![Device Management Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Devices.png)

**Figura:** Modelo de persistencia de Device Management al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Devices.dot).

#### 4. Energy Monitoring and Consumption Analysis Database Diagram

`energy_measurements` conserva las lecturas de potencia, energía, tensión, corriente, costo y fecha de medición. Los servicios de consumo construyen historiales, agregaciones y comparativas a partir de estas lecturas; no se identificaron tablas independientes de perfiles de consumo o análisis de patrones en las entidades JPA del Backend entregado.

![Energy Monitoring and Consumption Analysis Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Energy.png)

**Figura:** Modelo de persistencia de Energy Monitoring and Consumption Analysis al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Energy.dot).

#### 5. Alert Management Database Diagram

`alerts` registra las alertas, su severidad, estado y lectura. Las tablas `notification_preferences` (V005, US-38) y `monthly_consumption_thresholds` (V006, US-26) almacenan las preferencias y el límite mensual por usuario. El umbral exige un valor positivo. Los canales se inicializan en falso; su almacenamiento no implica por sí mismo que exista un proveedor de envío de WhatsApp.

![Alert Management Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Alerts.png)

**Figura:** Modelo de persistencia de Alert Management al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Alerts.dot).

#### 6. Monthly Goals Database Diagram

`monthly_goals` (V009, US-28) almacena metas por usuario, año y mes, con controles de meta positiva y mes válido. El índice compuesto facilita las consultas por período. La prevención de metas duplicadas se implementa en `MonthlyGoalCommandServiceImpl` mediante una consulta de existencia; no se declara una restricción UNIQUE para ese conjunto en V009.

![Monthly Goals Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Goals.png)

**Figura:** Modelo de persistencia de Monthly Goals al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Goals.dot).

#### 7. Business Energy Management Database Diagram

`business_areas` organiza zonas físicas del negocio. `business_area_notification_recipients` conserva los destinatarios compartidos de alertas críticas, con unicidad del par área-correo y eliminación en cascada (V004). No declara clave primaria explícita en V004. Los sensores se relacionan opcionalmente con un área, mediante la clave foránea de V008.

![Business Energy Management Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Business.png)

**Figura:** Modelo de persistencia de Business Energy Management al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Business.dot).

#### 8. Billing Database Diagram

`subscriptions` mantiene una suscripción por usuario (unicidad JPA), identificadores de Stripe y fechas del período. V010 permite un plan nulo y define los estados NONE, ACTIVE, PENDING_PAYMENT y CANCELED. La ausencia de un plan activo y la cancelación pueden representarse sin introducir registros de planes ficticios.

![Billing Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Billing.png)

**Figura:** Modelo de persistencia de Billing al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Billing.dot).

#### 9. Recommendation Management Database Diagram

`recommendations` almacena recomendaciones persistidas con título, descripción, ahorro estimado, categoría, estado y fecha de creación. El servicio de consulta combina registros existentes con recomendaciones dinámicas generadas a partir de dispositivos; no se identificó una tabla separada para las recomendaciones generadas dinámicamente ni para acciones asociadas.

![Recommendation Management Database Diagram - Sprint 4](../images/db-diagrams/Sprint4/DB-Recommendations.png)

**Figura:** Modelo de persistencia de Recommendation Management al cierre del Sprint 4. Elaboración del equipo a partir del código fuente y migraciones. [Fuente editable](../images/db-diagrams/Sprint4/DB-Recommendations.dot).

#### Validación y trazabilidad del modelo

| Cambio | Evidencia versionada |
|---|---|
| IAM y gestión de usuarios | `UserEntity`, `RoleEntity`, `UserRoleEntity`, entidades de tokens y V002 |
| Asociación sensor-área | `SensorPersistenceEntity`, V003 y V008 |
| Destinatarios de alertas por área | `BusinessAreaPersistenceEntity`, V004 |
| Preferencias de notificación | `NotificationPreferencesPersistenceEntity`, V005 |
| Umbral de consumo mensual | `MonthlyConsumptionThresholdPersistenceEntity`, V006 |
| Configuración persistente del hogar | `HomeConfigurationPersistenceEntity`, V007 |
| Metas mensuales | `MonthlyGoalPersistenceEntity`, V009 |
| Cancelación y estado sin suscripción | `SubscriptionEntity`, V010 |
| Recomendaciones y lecturas | `RecommendationPersistenceEntity`, `EnergyMeasurementPersistenceEntity` |

**Consideración técnica:** antes de ejecutar migraciones sobre una nueva instancia o validar el esquema desplegado, es necesario reconciliar los tipos de identificadores de V002 con el mapeo actual y comprobar las claves, índices y restricciones directamente en PostgreSQL. Esta actualización del informe no modifica la base de datos ni los archivos de migración.
