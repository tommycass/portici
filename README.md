# Portici

App para estudiar italiano, lección por lección: audio original, gramática, ejercicios que se corrigen solos, repaso espaciado y conversación. Sin servidor, sin publicidad y sin costos.

**https://tommycass.github.io/portici/**

## Cómo está hecha

- HTML, CSS y JavaScript sin dependencias ni compilación. Se publica con GitHub Pages.
- El contenido de las lecciones está cifrado (AES-GCM) en `contenuto/` y se abre con una contraseña. Las fuentes no están en este repositorio.
- El progreso queda en el navegador de cada persona. Se puede descargar y abrir en otro dispositivo.
- La conversación y la corrección de fotos usan la clave gratuita de Gemini de cada usuario, que solo se guarda en su navegador.
- El audio original se reproduce desde YouTube con su reproductor oficial.

## Otro idioma

La app lee el curso desde `contenuto/indice.bin`: lecciones, calendario y voces. Para sumar un idioma se prepara otro índice con la misma estructura.

## Créditos

Fotos de Unsplash: Florian Klassen, Daniel Seßler, Constantin Mutaf, Petr Slováček, Bianca Ackermann, Oleksandr, Ekaterina Bogdan, Jamie Kettle, Hugo Kruip y Wojciech Wyszkowski. Tipografía Geist, licencia OFL.
