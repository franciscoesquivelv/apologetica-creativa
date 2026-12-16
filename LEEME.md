# Apologética Creativa

El sitio de apologeticacreativa.com. Son archivos de texto en GitHub, y
GitHub arma el sitio solo cada vez que se guarda un cambio. No hay que
instalar nada ni saber programar.

## Agregar un kit nuevo

Un kit es un archivo. Agregar un kit es agregar un archivo, y el sitio solo
lo pone en la portada y le arma su propia página.

1. En github.com, entrar a la carpeta `_kits`.
2. Botón **Add file**, luego **Create new file**.
3. Ponerle nombre, en minúsculas y con guiones en vez de espacios, terminado
   en `.md`. Por ejemplo `kit-de-adviento.md`. Ese nombre es la dirección de
   la página: `apologeticacreativa.com/kit-de-adviento/`.
4. Copiar adentro la plantilla de abajo y cambiar lo que corresponde.
5. Abajo, botón **Commit changes**.

En uno o dos minutos la página está en vivo.

### La plantilla

```
---
titulo: "Kit de Adviento"
orden: 7
lema: "Una frase corta, la que se quiera que resalte."
resumen: "Una o dos líneas. Es lo que se ve en la portada."
foto: /img/kits/adviento.jpg
alt: "Lo que se ve en la foto, para quien no la puede ver."
precio: 30
precio_digital: 15
estado: disponible
contenido:
  - Guía de cómo utilizar el kit
  - Corona de adviento
  - Lo que venga adentro, una cosa por línea
---

Aquí va el texto largo, el que explica de qué se trata. Pueden ser varios
párrafos. Se deja una línea en blanco entre uno y otro.
```

### Qué significa cada cosa

| Campo | Para qué sirve |
|---|---|
| `titulo` | El nombre del kit. Sale como título de la página y en el asunto del mensaje de WhatsApp. |
| `orden` | En qué lugar aparece en la portada. El 1 va primero. |
| `lema` | La frase en rojo debajo del título. Si no se quiere, se borra la línea. |
| `resumen` | Lo que se lee en la tarjeta de la portada. Dos líneas bastan. |
| `foto` | La foto. Hay que subirla antes a `img/kits/` y escribir aquí la misma ruta. |
| `alt` | Descripción de la foto. La leen los buscadores y quien usa lector de pantalla. |
| `precio` | El precio de la caja física, solo el número, sin el signo de dólar. |
| `precio_digital` | El precio de la versión digital. Si no hay, se borra la línea. |
| `estado` | `disponible` o `pronto`. Con `pronto` sale la etiqueta dorada. |
| `contenido` | Lo que trae la caja. Una cosa por línea, cada una con guion adelante. |

Si algo del contenido lleva comillas, la línea entera va entre comillas
sencillas. Por ejemplo: `- 'Libro "El Gran Desconocido"'`

## Subir una foto

1. En github.com, entrar a la carpeta `img/kits`.
2. **Add file**, luego **Upload files**, y arrastrar la foto.
3. **Commit changes**.

Conviene que la foto sea vertical o cuadrada y que no pase de 500 KB. Una
foto de teléfono pesa mucho más, así que hay que achicarla antes. En Mac se
abre con Vista Previa, menú Herramientas, Ajustar tamaño, y se pone 1400
puntos de lado mayor.

## Cambiar un precio

Entrar al archivo del kit en `_kits`, botón del lápiz, cambiar el número y
**Commit changes**.

## Cambiar el teléfono o el correo

Están en `_config.yml`, arriba. Al cambiarlos ahí cambian en todo el sitio,
incluidos los botones de WhatsApp.

## Qué es cada carpeta

| Carpeta | Qué hay |
|---|---|
| `_kits` | Un archivo por kit. Es lo único que se toca para publicar. |
| `img/kits` | Las fotos de los kits. |
| `img` | El logo. |
| `_layouts` | El molde de las páginas. No hace falta tocarlo. |
| `assets` | Los colores y la tipografía. No hace falta tocarlo. |
| `CNAME.cuando-toque` | El dominio. Todavía no está encendido. Ver abajo. |

## Cuando el dominio esté listo

Mientras apologeticacreativa.com siga apuntando a Wix, el sitio vive aquí:
https://franciscoesquivelv.github.io/apologetica-creativa/

Para pasarlo al dominio propio son dos cosas, en este orden:

1. Donde se administre el DNS del dominio, apuntarlo a GitHub. Son cuatro
   registros A, a `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y
   `185.199.111.153`, y un CNAME de `www` a `franciscoesquivelv.github.io`.
2. En este repositorio, cambiarle el nombre al archivo `CNAME.cuando-toque`
   y dejarlo solo como `CNAME`. Eso le dice a GitHub cuál es el dominio.

Después, en Settings, Pages, encender **Enforce HTTPS**. El certificado
tarda unos minutos en salir.

Al terminar hay que abrir el sitio en el dominio y comprobar que el logo y
los colores salgan. Si salieran sin formato, es que GitHub dejó puesta la
subcarpeta: se arregla agregando una línea `baseurl: ""` en `_config.yml`.

## Si algo sale mal

GitHub avisa por correo cuando no logra armar el sitio, y mientras tanto deja
en vivo la versión anterior. Casi siempre es un error de dos puntos o de
comillas en la parte de arriba del archivo. Se corrige y se vuelve a guardar.
