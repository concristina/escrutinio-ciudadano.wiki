# Idea general

En cuanto un fiscal o autoridad de mesa tiene actas, les saca fotos y las "sube" via web/app (o las manda a un mail o por whatsapp). Cada una de esas actas se catalogan (de qué mesa es) y quedan en cola para ser cargadas por voluntarios que están online (via web o app). Al voluntario le van llegando actas a llenar, y el propio sistema va regulando cuales priorizar, en funcion de las actas disponibles y la informacion ya relevada. Los datos que se releven se pueden contrastar con los oficiales a medida que estén disponibles. 

## Roles

- Administrador: tiene acceso al `/admin` y permisos de superusuario para todos los modelos. Puede ver resultados. 
- Staff: puede ver resultados
- Voluntari@ data-entry: utiliza la interfaz de carga de datos (reciben fotos y llenan formulario o avisan sobre un problema)
  - Voluntario identificado (puede ser un fiscal)
  - Voluntario anónimo (se puede pedir login con google o facebook ¿? )
- Fiscales: suben/envian (mecanismo/s a definir) fotos de los documentos asociados a una mesa que permiten la carga de datos. 

# Funcionamiento

## Subida de Imágenes


## Transcripcion / Carga de datos
Llamamos Carga de datos a dar lectura al texto manuscrito en un Acta/Certificado/Telegrama y digitalizarlo para que pueda ser almacenado en la base de datos y computado.

 - Opción 1: El voluntario ve toda el acta, y carga cada uno de los valores en el textbox correspondiente
 - Opción 2: El voluntario ve solo una celda del acta, y escribe el valor (tipo captcha). Lo malo de esto es que si el dato no está dentro de la celda, el voluntario no lo ve.
 - Opción 3: Reconocimiento de imagenes
    - Proyecto RECON de Democracia con Códigos 2013 https://github.com/democraciaconcodigos/recon
    - Deep Learning

## Visualización

 - Tablero de control: Permite visualizar una tabla con todas las mesas de una región (ciudad) coloreandolas por estado (sin foto, foto subida pero no transcripta, menos de 3 transcripciones, más de N transcripciones)

## Ideas

# Historias
## Historias de usuario

(todo)
- Como <A> quiero <X...> 


