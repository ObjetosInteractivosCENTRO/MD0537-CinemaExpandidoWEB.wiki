## Fecha de entrega
20 de febrero de 2018.

## Requisitos de la Entrega

### Prepara tu repositorio

1. Te llegará un correo para que aceptes la invitación a colaborar en el Repositorio **CinemaExpandidoWeb**.
2. Crea una carpeta "CinemaExpandido" en la cual alojarás todos los proyectos de la materia. Por buenas prácticas, recomendamos usar el *path*:

```
MY_CUSTOM_PATH/documentos/developer/p5/sketches/CENTRO/CinemaExpandido
```
3. Abre la **Terminal** (macOS) o **Simbolo de Sistema** (Windows) y *navega* hasta la carpeta que acabas de crear:

```
cd MY_CUSTOM_PATH/documentos/developer/p5/sketches/CENTRO/CinemaExpandido
```

4. Clona el repositorio dentro de esa carpeta:

```
clone https://github.com/ObjetosInteractivosCENTRO/MD0537-CinemaExpandidoWeb
```

5. Notarás que se ha creado una carpeta de nombre *MD0537-CinemaExpandidoWeb*. Navega dentro de esta nueva carpeta desde la **Terminal**

```
cd MY_CUSTOM_PATH/documentos/developer/p5/sketches/CENTRO/CinemaExpandido/MD0537-CinemaExpandidoWeb/
```

6. Dentro encontrarás la carpeta **grupo**. Crea una con tu nombre. Por ejemplo, si te llamas Adrián Santuario Hernández deberás crear la carpeta *adrian_santuario_hernandez*.

```
MY_CUSTOM_PATH/.../CinemaExpandido/MD0537-CinemaExpandidoWeb/grupo/adrian_santuario_hernandez
```

7. Dentro de esta carpeta será donde alojes todos tus trabajos.

### Acompleta el ejercicio visto en clase con lo siguiente:

1. ¿Tu video es muy grande?: Usa tu *software* favorito para cambiarlo de tamaño y hacerlo más pequeño.
2. Crea un **filtro** para tu video como el visto en clase.

### Sube tu primer trabajo

1. Una vez que tengas listo tu trabajo del día navega a la carpeta principal del repositorio desde la **Terminal**

```
cd MY_CUSTOM_PATH/documentos/developer/p5/sketches/CENTRO/CinemaExpandido/MD0537-CinemaExpandidoWeb/
```

2. Trae todo los nuevos cambios del servidor.
```
git pull origin master
```

3. Agrega los nuevos archivos que hayas generado.
```
git add -A
```

4. Prepara los archivos con un comentario descriptivo de lo que has hecho.
```
git commit -m “un comentario”
```

5. Sube tu trabajo al servidor.
```
git push origin master
```

6. ¿Hubo algún error? Intenta:
```
git push --force
```

