# MyWorkStationHCVB
Homepage para RayosCentral HCVB

MyWorkstationRX/
│
├── assets/                # Recursos estáticos (imágenes, fuentes, íconos, etc.)
│   ├── images/            # Imágenes y gráficos
│   └── fonts/             # Fuentes personalizadas
│
├── src/                   # Archivos fuente
│   ├── components/        # Componentes reutilizables (si usas un framework JS)
│   ├── styles/            # Archivos CSS/SCSS
│   │   ├── base/          # Estilos base (reset, variables, mixins)
│   │   ├── layout/        # Estilos del diseño (grid, contenedores, etc.)
│   │   ├── components/    # Estilos específicos para los componentes
│   │   └── pages/         # Estilos específicos de las páginas
│   ├── pages/             # Archivos de las páginas de la web (si usas JS frameworks)
│   ├── js/                # Archivos JavaScript (funciones, lógica, etc.)
│   └── app.js             # Archivo principal donde inicializas todo (si usas React, por ejemplo)
│
├── public/                # Archivos públicos que se sirven tal cual
│   ├── index.html         # Archivo principal HTML
│   ├── favicon.ico        # Ícono del sitio web
│   └── manifest.json      # Información sobre la PWA (si fuera el caso)
│
├── dist/                  # Carpeta para archivos compilados (para producción)
│   ├── index.html         # Versión optimizada del HTML
│   ├── styles.css         # Estilos compilados
│   └── bundle.js          # Archivo JS compilado
│
├── .gitignore             # Archivos y carpetas a ignorar en Git
├── package.json           # Dependencias y configuraciones del proyecto
├── README.md              # Documentación del proyecto
└── LICENSE                # Licencia del proyecto (si la tuvieses)


Descripción de las carpetas:

assets/: Contendrá los recursos estáticos como imágenes, iconos, o fuentes que no cambian a menudo.

src/: Aquí se guardarán los archivos de código fuente. Dentro de esta carpeta, puedes dividir tu código según las funcionalidades.

components/: Si estás utilizando un framework como React o Vue, aquí estarán los componentes reutilizables.

styles/: Los estilos CSS/SCSS de tu sitio. Esta carpeta también puede ser dividida en subcarpetas dependiendo de los estilos (base, layout, componentes, etc.).

pages/: Si estás trabajando con rutas o múltiples vistas (como en un proyecto con React o Vue), aquí irán los componentes de las páginas.

js/: Si no usas un framework, puedes tener scripts JS aquí que gestionen la interactividad de la web.

public/: Archivos que se sirven directamente y no necesitan procesamiento. Aquí va tu index.html, el archivo que carga inicialmente tu sitio.

dist/: Es donde se colocan los archivos ya procesados para producción (por ejemplo, después de un build). Aquí estarán los archivos minificados y optimizados.

.gitignore: Aquí puedes colocar las carpetas y archivos que no deseas subir a tu repositorio Git (por ejemplo, node_modules o archivos temporales).

package.json: Aquí se gestionan las dependencias del proyecto si usas NPM o Yarn, y también algunos scripts útiles como para iniciar el servidor de desarrollo o hacer el build para producción.

Consideraciones Adicionales

Si en algún momento decides usar un framework como React, la estructura de carpetas podría incluir más detalles específicos (como src/components, src/hooks, etc.).

Si planeas integrar un sistema de administración de contenido o bases de datos (por ejemplo, con Node.js o PHP), la estructura se puede extender para incluir un backend.
