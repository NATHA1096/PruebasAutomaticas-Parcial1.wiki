## Descripción
ReadReader es un cliente no oficial de código abierto para reddit. Sus características son las siguientes:
- Gratis y de código abierto - sin anuncios / seguimiento
- Ligero y rápido.
- Las descargas se comprimen para ahorrar ancho de banda.
- Soporte para múltiples cuentas.
- Varios temas como el modo nocturno (es decir, tema oscuro) y Holo.
- Deslice las publicaciones hacia la izquierda y hacia la derecha para realizar acciones personalizables, como upvote / downvote o save / hide.
- Administración avanzada de caché: almacena automáticamente versiones anteriores de publicaciones y comentarios.
- Modo tableta de dos columnas (se puede usar en su teléfono, si es lo suficientemente grande).
- Preinstalación de imagen y comentarios (opcional: siempre, nunca o solo Wi-Fi).
- Visor de imágenes incorporado, visor de álbumes imgur, reproductor GIF y reproductor webm / mp4 / gifv.

### Funcionalidades:
- Creación de cuenta
- Temas
- Preferencias
- Apariencia
- Sureddits suscritos
- Buscar publicación
- Comentar publicación
- Editar subtarea
- Versiones anteriores
- Tipos de subreddit
- Enviar publicación
- Todos los subreddits

RedReader está construido con Gradle. Se requieren varias dependencias (y se enumeran en build.gradle), pero se manejan automáticamente si usa Gradle.
 
## Contexto de ejecución

  * ### Recursos Disponibles
  Se cuenta solo con un integrante en el equipo, en donde 
  este integrante tiene 4 horas disponibles para las 
  pruebas de esta aplicación. Esto se toma teniendo en 
  cuenta que un integrante tiene disponibles 8 horas para realizar las pruebas sobre las dos aplicaciones del parcial.

  Dentro de las 4 horas establecidas se incluye el tiempo 
  de documentación del proceso y resultado de las 
  pruebas.
  
  Además se cuenta con las siguientes máquinas para realizar las pruebas.

  * Dispositivo móvil:

| Especificaciones |
|----|
| Xiaomi Redmi Note 7, Procesador Snapdragon 660, RAM 3-6GB, SSD 128GB |

  * Hardware:

| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |

## Objetivos del proceso de pruebas

  * Detectar defectos en la aplicación a través de pruebas exploratorias sobre las dos archivos apk proporcionados.
  * Ejecutar VRT usando la herramienta ResembleJS para comparar los screenshots de las pruebas exploratorias.

## Tipos y niveles de pruebas
Las pruebas que serán ejecutadas son a nivel de sistema, nuestra idea es probar funcionalidades de la aplicación utilizando las pruebas exploratorias para ambos apk. Además se van a realizar pruebas de tipo VRT usando ResembleJS como herramienta para comparar screenshots de las pruebas exploratorias.

* <a href="https://github.com/NATHA1096/PruebasAutomaticas-Parcial1/wiki/RedReader-Pruebas-exploratorias">Pruebas exploratorias</a>
* <a href="https://github.com/NATHA1096/PruebasAutomaticas-Parcial1/wiki/RedReader-VRT">VRT</a>