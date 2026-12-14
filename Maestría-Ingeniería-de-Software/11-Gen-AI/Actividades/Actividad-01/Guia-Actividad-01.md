# Guía paso a paso para la actividad 1

Desarrolla un **editor Markdown en el navegador**. El usuario puede crear, abrir, nombrar, editar y eliminar documentos, revisar cómo quedan formateados y descargar el resultado en HTML. El proyecto incorpora carpetas, relaciones entre documentos e historial de guardados para que la segunda actividad pueda probar tanto la interfaz como la persistencia.

Trabaja **en modo chat, sin activar el modo agente**, según la indicación dada en clase. Tú decides el siguiente paso, compartes los archivos pertinentes, copias el código que genera el asistente y ejecutas los comandos. Solicita al chat cualquier cambio de código, dependencias, scripts o configuración y aplica el contenido que te devuelva.

La definición vale 2 puntos, las instrucciones al asistente y el funcionamiento suman 5, y la documentación y presentación completan los 3 restantes. [Consigna y rúbrica oficiales](psuiadesoft02_act1.md) · [Plantilla del informe en Word](Plantilla-Entregable-Actividad-01.docx)

## 1. Fija un alcance que también sirva para la actividad 2

**Proyecto de referencia.** Un estudiante redacta apuntes en Markdown, consulta la vista formateada, agrupa documentos por carpeta y relaciona una nota con otra. El servidor conserva sus cambios y permite descargar un documento para compartirlo. El proyecto se plantea con Next.js, TypeScript, Tailwind CSS y shadcn/ui. El backend propuesto utiliza Route Handlers de Next.js y SQLite con Drizzle ORM. [Documento inicial del editor Markdown](Documento-Inicial-Editor-Markdown.md)

### Requisitos de referencia

| ID | Requisito | Criterio de aceptación |
| --- | --- | --- |
| RF-01 | Crear, listar y abrir documentos | Al crear un documento titulado «Notas de clase», aparece en la lista y se puede abrir por su identificador. Al alternar entre dos documentos se carga el título y el contenido guardado de cada uno. |
| RF-02 | Renombrar y guardar explícitamente | Al editar el título o el Markdown se muestra que hay cambios pendientes. «Guardar» y Ctrl+S, o Cmd+S en macOS, utilizan la misma operación. Tras guardar y reiniciar la app con la misma base se conserva la edición. Un título vacío o de solo espacios se rechaza y conserva la versión anterior. Si falla el guardado, el borrador se mantiene en el editor junto con el aviso. |
| RF-03 | Eliminar un documento con confirmación | Cancelar la confirmación conserva el documento. Confirmarla lo quita de la lista y su identificador deja de estar disponible, también tras reabrir la app. Se eliminan sus revisiones y las relaciones que apuntaban a él o salían de él. Los demás documentos se conservan. |
| RF-04 | Cambiar entre vistas | El modo dividido muestra el editor y la vista formateada. También se puede elegir solo edición o vista previa a página completa. Al volver al editor se conserva el borrador y el documento activo. |
| RF-05 | Renderizar el borrador con el servidor | La vista previa se actualiza al editar sin guardar el documento. Encabezados, listas, enlaces admitidos y bloques de código se renderizan. La interfaz resalta los bloques de un lenguaje admitido, con texto legible como alternativa. El HTML escrito dentro del Markdown se trata como texto y la salida se filtra antes de mostrarse. Los enlaces que el proyecto no admite se quedan sin destino activo. |
| RF-06 | Descargar el documento en HTML | Desde un documento guardado, «Exportar HTML» descarga un archivo que se puede abrir en el navegador. Incluye el título y el contenido formateado de la última versión guardada, aunque haya un borrador distinto en pantalla. La acción indica qué versión se exporta. |
| RF-07 | Consultar revisiones | Crear un documento registra la revisión inicial. Cada guardado que modifica el título o el Markdown registra una nueva revisión con número, fecha y copia de ambos campos. Volver a guardar los mismos datos o solo previsualizar no agrega revisiones. Desde el historial se puede abrir una revisión anterior en modo lectura. |
| RF-08 | Organizar documentos en carpetas | Se puede crear una carpeta plana, mover un documento a ella o devolverlo a «Sin carpeta». Tras recargar, la lista filtrada refleja la ubicación guardada. |
| RF-09 | Relacionar documentos | Desde un documento A se puede agregar o quitar una relación a un documento B distinto. Tras recargar, el vínculo abre B por su identificador, incluso si cambió de nombre. Se rechazan las relaciones con el mismo documento, los duplicados y los destinos que no existen. |

### Decisiones de alcance

- **Guardado.** Usa guardado explícito en la versión inicial. La vista previa trabaja con el borrador. Visualizar, cambiar de modo y exportar son operaciones distintas de guardar. Si vas a abrir otro documento con cambios pendientes, presenta una decisión explícita para guardar, descartar o seguir editando.
- **Vista previa.** Envía el borrador al servidor después de una pausa breve al escribir. El navegador debe mostrar la última respuesta correspondiente al texto actual, incluso si una petición anterior termina después. La exportación utiliza el mismo renderizador sobre el contenido guardado.
- **Persistencia.** Usa identificadores estables. Guarda el documento y su revisión en la misma transacción. Define las relaciones como enlaces dirigidos entre dos IDs. La asignación a una carpeta y los cambios de relaciones se guardan por separado del historial de título y contenido.
- **Ampliaciones.** Si todos los criterios base pasan, puedes comparar revisiones con un diff, añadir plantillas o ensayar guardado tras una pausa. La exportación HTML cubre el alcance propuesto. PDF, carpetas anidadas y colaboración en tiempo real quedan como ampliaciones. Registra las que incorpores con sus criterios y pruebas separadas.

| Estrategia | Ventaja | Decisión que debe explicarse |
| --- | --- | --- |
| Guardado explícito | El usuario decide cuándo queda persistido un cambio y cuándo se crea una revisión | Qué sucede al salir con un borrador y qué conservas tras un error |
| Guardado después de una pausa | Reduce la pérdida de trabajo con menos escrituras que guardar cada tecla | Cuándo se ejecuta el guardado, cómo se indica su estado y cómo agrupas revisiones |
| Guardado por cada cambio de texto | Intenta persistir cuanto antes | Frecuencia de escrituras, respuestas fuera de orden y volumen de revisiones |

Guarda un documento inicial fechado con la necesidad, el usuario, la tabla aprobada y el alcance. Los identificadores deben coincidir con los que uses en las pruebas. [Guía de la actividad 2](../Actividad-02/Guia-Actividad-02.md)

## 2. Prepara el chat y genera la aplicación por incrementos

Usa un prompt por paso. Sustituye los campos entre corchetes. Pega el árbol y el contenido de los archivos necesarios con su ruta, o adjúntalos. Cuando reabras el trabajo en otro chat, aporta el encuadre y los archivos de la última versión que comprobaste.

### Paso 1. Fija cómo va a responder el chat

Para iniciar con el alcance del editor ya redactado, usa [el primer prompt listo para copiar](Prompt-01-Revision-de-requisitos.md), que reúne el encuadre y la revisión de requisitos de los pasos 1 y 2.

~~~text
Trabajaremos por mensajes en modo chat. Yo apruebo cada paso, proporciono
el contexto dentro del ide, copio el código generado y ejecuto los comandos. No uses modo agente solo pudes editer archivos en modo interactivo parra qwuer le de aprove. no ejecutes comandos por tu cuenta.

Usa los archivos y requisitos que te comparto. Si falta una decisión que
afecte al comportamiento, pregunta antes de generar código. Cuando pida
archivos, devuelve el contenido completo de cada archivo nuevo o modificado
con su ruta. Distingue los resultados esperados de lo que yo haya ejecutado
y comunicado.
~~~

### Paso 2. Convierte el alcance en criterios verificables

~~~text
Estoy definiendo un editor Markdown de uso individual. El usuario es
[usuario], necesita [problema] y usará [sistema, shell, stack y versiones].

<requisitos>
[Pega RF-01 a RF-09 y tus decisiones de alcance.]
</requisitos>

Revisa esta especificación antes de escribir código. Para cada RF devuelve
la precondición, la acción y el resultado observable. Señala preguntas
pendientes sobre qué se guarda, cuándo se crea una revisión, cómo manejar
un borrador al cambiar de documento y qué versión se exporta. Revisa el
borrado de documentos, carpetas y vínculos según el alcance. Mantén las
ampliaciones como opciones hasta que yo apruebe incorporarlas.
~~~

**Antes de avanzar**, deja aprobada la especificación inicial. Comprueba que la vista previa, el guardado y la exportación tengan criterios distintos y comprobables.

### Paso 3. Aprueba la arquitectura y el plan

~~~text
Adjunto la especificación aprobada, el stack y [árbol de la carpeta actual
o confirmación de que empezamos desde cero].

Propón una arquitectura local mínima para editor, API y SQLite. Para cada
operación indica entrada, respuesta, error previsto y efecto sobre la base.
Cubre crear, listar, abrir, guardar y eliminar documentos, generar una
vista previa, exportar HTML, consultar revisiones y gestionar carpetas y
vínculos. Propón el esquema de documentos, revisiones, carpetas y relaciones.
Identifica cómo se selecciona una base temporal para pruebas y qué código
comparte la vista previa con la exportación.

Divide el plan en cuatro incrementos. Primero CRUD y guardado. Después
editor y renderizado. Luego exportación e historial. Finalmente carpetas y
relaciones. Vincula cada incremento con los RF y una comprobación manual.
Detén la respuesta en el plan.
~~~

**Antes de avanzar**, guarda las rutas, los contratos de API y las decisiones de persistencia que realmente adoptes. La actividad 2 los usará para evitar inventar rutas o respuestas.

### Paso 4. Genera el CRUD y comprueba la persistencia

~~~text
Implementa RF-01, RF-02 en su parte de guardado y RF-03 según el contrato
aprobado. Adjunté [requisitos, estructura, esquema y archivos vigentes].
Entrega un CRUD navegable con una interfaz mínima, inicialización de SQLite,
manifiesto de dependencias y comandos de arranque para [mi entorno].

Usa título y Markdown como datos del documento y un identificador estable.
Distingue editar en pantalla de guardar. Aplica la validación del título y
mantén el borrador si falla el guardado. Incluye el flujo de confirmación de
borrado. Devuelve los archivos completos por ruta y una comprobación manual
para crear dos documentos, abrirlos, renombrar uno, guardar, reiniciar y
cancelar o confirmar el borrado. La tecla de guardado y la limpieza de
revisiones y relaciones se completarán en los incrementos que las incorporen.
~~~

**Antes de avanzar**, crea dos documentos. Guarda un título y cuerpo nuevos, reinicia con la misma base y abre el documento. Repite con un título inválido y comprueba que el borrador y el último guardado cumplen el contrato.

### Paso 5. Genera el editor, la vista previa y el atajo

~~~text
Mi versión [identificador] ya tiene el CRUD. Adjunto [RF-02, RF-04, RF-05,
componentes TSX, estilos y módulo del servidor que corresponda].

Genera los modos edición, vista dividida y vista previa a página completa.
Conserva el documento activo y su borrador al cambiar de modo. Incluye
Ctrl+S y Cmd+S para disparar la misma operación que «Guardar». Protege el
borrador al intentar abrir otro documento conforme al criterio aprobado.

Implementa una vista previa de servidor que reciba el borrador y devuelva
HTML sin afectar documentos o revisiones. Trata el HTML de entrada como
texto y usa una política de salida que admita solo los elementos y enlaces
que requiere el proyecto. Incluye resaltado para los bloques de código
acordados. Actualiza tras una breve pausa al escribir y descarta respuestas
atrasadas. Devuelve los archivos por ruta y cómo comprobar cada modo,
el atajo, el renderizado y que la vista previa deja intacta la base.
~~~

**Antes de avanzar**, escribe un encabezado, una lista y un bloque de código. Cambia de modo con el borrador pendiente, vuelve al editor y guarda con el atajo. Confirma luego que el título y el cuerpo guardados se conservan.

### Paso 6. Genera exportación e historial

~~~text
Implementa RF-06 y RF-07. Adjunto [contrato, archivos vigentes del renderizador,
persistencia, API e interfaz]. Reutiliza el renderizador de la vista previa
y exporta como descarga HTML la última versión guardada. La interfaz debe
indicar el origen de lo exportado si hay un borrador distinto.

Registra la revisión inicial y agrega una revisión solo cuando cambien el
título o el Markdown. Guarda el documento y la revisión en una misma
transacción. Permite consultar las revisiones y abrir una anterior en modo
lectura. Completa el borrado de revisiones según RF-03. Devuelve los archivos
afectados y pasos para comprobar exportación, historial y repeticiones de
guardado sin cambios.
~~~

**Antes de avanzar**, guarda dos versiones, edita una tercera sin guardar y exporta. Abre el archivo local y comprueba que corresponde a la segunda. Revisa que el historial mantiene la primera y que repetir un guardado idéntico no genera otra revisión.

### Paso 7. Añade carpetas y relaciones

~~~text
Implementa RF-08 y RF-09 sobre [identificador]. Adjunto [contrato y archivos
vigentes de API, persistencia e interfaz].

Permite crear una carpeta plana, filtrar documentos, mover un documento
y devolverlo a «Sin carpeta». Permite agregar y quitar una relación desde
A hacia B. Valida que el destino exista y rechaza duplicados y vínculos al
propio documento. Mantén los enlaces por ID aunque se renombre un título.
Completa la limpieza de relaciones al borrar documentos y conserva el
resto de los flujos. Devuelve archivos completos por ruta y pasos manuales
para verificar movimiento, recarga, vínculos y borrado.
~~~

**Antes de avanzar**, mueve un documento a «Apuntes», renombra el destino de una relación, recarga y verifica que ambas acciones siguen reflejadas. Borra el destino de prueba y revisa que desaparece la relación sin borrar el documento de origen.

## 3. Ejecuta la aplicación y documenta una corrección real

### Paso 8. Pide una corrección con la evidencia de tu ejecución

~~~text
En [revisión] comprobaba [ID y criterio]. Partí de [estado inicial y datos de
ejemplo] e hice [pasos o comando]. Debía observar [resultado según el
criterio]. Observé [resultado real]. Adjunto [salida, captura y archivos
vigentes con sus rutas].

Localiza la causa probable con la evidencia disponible y pídeme el dato que
falte. Genera el cambio mínimo en [alcance] manteniendo lo ya aprobado.
Devuelve cada archivo afectado completo. Indica la secuencia para repetir
el caso original y qué flujo relacionado conviene volver a comprobar.
~~~

Por ejemplo, si el HTML descargado incluye el borrador cuando debía mostrar la versión guardada, conserva ambos textos como evidencia y pide corregir solo el origen que consulta la exportación. Repite la descarga después de aplicar el cambio. Si la primera revisión funciona según lo previsto, registra el resultado y documenta las mejoras que surjan de tu comprobación.

| Requisito | Estado y acción | Esperado | Observado | Evidencia |
| --- | --- | --- | --- | --- |
| [RF-XX] | [Documento, revisión, borrador y pasos] | [Criterio aprobado] | [Resultado real] | [Figura/log y versión] |

Guarda el prompt exacto, el extracto de respuesta que aplicaste, las rutas y la verificación. Numera esas interacciones I-01, I-02 y así sucesivamente. Si usas Git, anota el hash. La demostración final puede recorrer crear, editar, cambiar de vista, guardar y exportar en un mismo documento, seguida de una consulta del historial.

## 4. Redacta el informe y prepara el paquete

### Paso 9. Genera las instrucciones de arranque

~~~text
Prepara el README de la versión [identificador]. Adjunto el manifiesto,
el árbol final y los comandos de instalación, arranque y acceso que ejecuté
en [sistema y shell] con sus resultados.

Incluye requisitos previos, instalación desde una carpeta nueva, arranque,
dirección local, datos de demostración y ubicación de la base. Explica el
guardado, la vista previa, el historial y la exportación desde la interfaz.
Marca lo que falte verificar. Devuelve el README completo.
~~~

### Paso 10. Organiza la evidencia de la entrega

~~~text
Ayúdame a ordenar el informe de la actividad 1 con la plantilla adjunta.
Te doy el documento inicial, las interacciones I-XX, mi tabla de verificación
y las capturas con su versión. [Adjunta esos materiales.]

Propón qué evidencia usar para cada criterio de la rúbrica. Redacta el
análisis en primera persona a partir de datos observados. Incluye qué
decisión de guardado tomé, cómo comprobé la persistencia y qué corrección
pedí después de una ejecución. Marca [pendiente] si falta evidencia y
mantén los extractos de conversación fieles a los que te entregué.
~~~

1. Completa la plantilla en Word y exporta a PDF. Numera las figuras y relaciona cada una con el requisito que muestra. El PDF corresponde al informe académico. El archivo HTML es una salida del editor y sirve como evidencia.
2. Entrega el código fuente en repositorio público o ZIP, el manifiesto de dependencias y las instrucciones de arranque local o acceso al despliegue.
3. Desde otra carpeta, instala y arranca la versión entregada siguiendo el README. Guarda el ZIP, la etiqueta o el hash para la actividad 2.
4. Abre el PDF y revisa que las capturas, los extractos, la versión y el acceso al código estén localizables.

Para presentar el proyecto puedes usar una descripción como «Desarrollé un editor Markdown en el navegador con vista previa, gestión de documentos, historial y exportación HTML». Ajusta la frase a las funciones que realmente hayas comprobado.

## Revisión contra la rúbrica

| Criterio oficial | Puntos | Qué debe poder comprobar quien evalúa |
| --- | ---: | --- |
| C1. Definición inicial | 2 | El problema, el usuario, el alcance y los requisitos estaban definidos antes de generar el código, con criterios comprobables. |
| C2. Instrucciones al asistente | 2,5 | Los extractos muestran contexto, condiciones, resultados esperados y una nueva instrucción motivada por lo que observaste. |
| C3. Calidad y funcionalidad | 2,5 | La versión entregada arranca y los flujos esenciales se pueden repetir. Las figuras muestran la aplicación en uso y los resultados de cada comprobación. |
| C4. Documentación y análisis crítico | 2 | Es posible seguir una iteración desde el síntoma o la decisión hasta la verificación. Las conclusiones explican qué resolviste, qué aprendiste y dónde acaba la validación. |
| C5. Organización | 1 | Se abren el PDF y el código. Las dependencias, el arranque o enlace y la versión están localizables. |



![[Pasted image 20261212115747.png]] ![[Pasted image 20261212120151.png]]


 ![[Pasted image 20261212200041.png]] ![[Pasted image 20261212212835.png]] ![[Pasted image 20261212213616.png]]
![[Pasted image 20261212215129.png]]

![[Pasted image 20261212221511.png]]
![[Pasted image 20261212222655.png]]


```
$demoPassword = Read-Host "Contraseña de la demo" -MaskInput $credentialBytes = [Text.Encoding]::UTF8.GetBytes("demo:$demoPassword")[Convert]::ToHexString([Security.Cryptography.SHA256]::HashData($credentialBytes)).ToLowerInvariant()
```



