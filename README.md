# get_next_line-42
Este proyecto implementa get_next_line, una función que permite leer un archivo línea a línea, gestionando internamente un buffer estático y manteniendo el estado entre llamadas sucesivas.


# get_next_line

Implementación de `get_next_line`, una función que devuelve **la siguiente línea** leída desde un descriptor de archivo, preservando el estado entre llamadas sucesivas mediante un almacenamiento intermedio estático.

La función principal expuesta es:

```c
char *get_next_line(int fd);

Descripción

get_next_line lee del descriptor fd en bloques de tamaño BUFFER_SIZE, acumula los datos en una “stash” interna y retorna una línea completa (terminada en '\n' si existe).
Cuando no hay más datos o ocurre un error, devuelve NULL.

BUFFER_SIZE en este proyecto está definido en la cabecera como 512.

La versión bonus permite manejar múltiples descriptores simultáneamente (una “stash” por fd).

Estructura del repositorio
get_next_line.c
get_next_line.h
get_next_line_utils.c
get_next_line_bonus.c
get_next_line_bonus.h
get_next_line_utils_bonus.c

Compilación (ejemplo)

Compila tu librería o un ejecutable de prueba enlazando estos ficheros. Por ejemplo:

cc -Wall -Wextra -Werror -D BUFFER_SIZE=512 \
   get_next_line.c get_next_line_utils.c \
   -o gnl_test


Para la versión bonus (multi-FD):

cc -Wall -Wextra -Werror -D BUFFER_SIZE=512 \
   get_next_line_bonus.c get_next_line_utils_bonus.c \
   -o gnl_bonus_test


Nota: aunque BUFFER_SIZE está definido en las cabeceras, puedes forzarlo al compilar con -D BUFFER_SIZE=... si lo deseas.

Uso (ejemplo mínimo)
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int   fd = open("file.txt", O_RDONLY);
    char *line;

    if (fd < 0)
        return 1;
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return 0;
}

Ficheros y responsabilidad
get_next_line.c

Implementación base de get_next_line y lógica de lectura/ensamblado de línea.

Funciones (según prototipos en la cabecera):

char *get_next_line(int fd);
Punto de entrada: gestiona la stash, busca fin de línea y retorna la siguiente línea. Devuelve NULL en EOF o error.

char *read_and_extract_line(char *line, char *stash, int *eol_loc, int fd);
Lee del fd en bloques BUFFER_SIZE cuando es necesario, concatena a la stash y extrae una línea completa en line cuando encuentra '\n' o se agota la lectura. eol_loc ayuda a marcar la posición del salto de línea.

char *init_stash_line(char *stash, int *eol_loc);
Inicializa/normaliza punteros de trabajo: prepara line desde la stash actual (si ya hay '\n' previo), y actualiza eol_loc.

size_t find_eol_position(char *line);
Devuelve la posición del fin de línea ('\n') si existe; si no, una posición equivalente a “no encontrado”.

get_next_line_utils.c

Utilidades necesarias para la versión base (sin bonus):

size_t ft_strlen(const char *s);
Longitud de cadena.

void ft_bzero(void *s, size_t n);
Pone a cero un bloque de memoria.

void *ft_memcpy(void *dst, const void *src, size_t n);
Copia memoria sin proteger solapes (ajustado al uso interno de GNL).

char *ft_strjoin_gnl(char *s1, char *s2, int *eol_loc);
Concatena cadenas para construir la stash y actualiza eol_loc si detecta '\n' en el bloque recién unido.

void ft_strlcpy_gnl(char *dst, const char *src, size_t dstsize);
Copia segura para componer la línea de salida o mover el “resto” (lo que queda tras el '\n') a la stash.

get_next_line_bonus.c

Implementación bonus con soporte de múltiples fd a la vez.
La lógica es similar a la base, pero la “stash” se indexa por descriptor (p. ej., con un array/tabla) para mantener estados independientes por archivo.

Funciones (análogas a la base):

char *get_next_line(int fd);

char *read_and_extract_line(char *line, char *stash, int *eol_loc, int fd);

char *init_stash_line(char *stash, int *eol_loc);

size_t find_eol_position(char *line);

get_next_line_utils_bonus.c

Utilidades equivalentes a las de la versión base, usadas por el bonus:

ft_strlen, ft_bzero, ft_memcpy, ft_strjoin_gnl, ft_strlcpy_gnl.

get_next_line.h y get_next_line_bonus.h

Cabeceras con prototipos de todas las funciones anteriores y #define BUFFER_SIZE 512.

Detalles de diseño

Stash estática: se preserva el resto de lectura entre llamadas (...XYZ\nRESTO) para que la siguiente llamada empiece desde RESTO.

Búsqueda de '\n': usada para decidir cuándo devolver una línea completa.

Lectura incremental: se sigue leyendo en bloques BUFFER_SIZE hasta encontrar '\n' o EOF.

Bonus multi-FD: cada fd mantiene su propia stash, permitiendo alternar lecturas en varios descriptores.

Errores y casos límite

fd < 0, BUFFER_SIZE <= 0 o fallo de read → devuelve NULL.

line == NULL sin datos restantes → NULL.

Manejo de EOF sin '\n' pendiente: se devuelve la última porción si existe; si no, NULL.

Pruebas rápidas

Archivo sin saltos de línea: debe devolver una sola línea con todo el contenido.

Archivo con muchas líneas cortas: debe devolver línea por línea.

Alternar llamadas con dos archivos (bonus): cada descriptor mantiene su propio estado.