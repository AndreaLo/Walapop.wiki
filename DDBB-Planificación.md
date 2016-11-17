**USUARIO** (registro)
- id: key autoincr
- nombre
- apellido
- direccion
- fecha_nacimiento
- sexo: enum (hombre, mujer)
- email
- pasword
- foto: puede ser null
- codigo_postal (enlaza con CIUDADES)

**CATEGORIAS**
- id: key autoincr.
- nombre
- orden

**MENSAJES**
- idConversacion
- idUsuario
- mensaje
- fechasConHora


**PRODUCTOS**
- idVendedor (enlaza con USUARIOS)
- idComprador (enlaza con USUARIOS)
- idProducto (enlaza con USUARIOS)
- imagen(url)
- nombre
- titulo
- descrpición
- precio
- fecha_publicacion
- vendido: booleano
- activo: boleano //?
- trato_hecho: boleano //?
- reservado: boleano //?
- contador_Favoritos //?
- contador_Visitas //?
- idCategoria (enlace con CATEGORIAS)
- intercambio (boleano)
- hago_envio (boleano)
- precio_negociable (boleano)
- comentario_vendedor
- comentario_comprador
- puntuacion_vendedor 
- puntuacion_comprador
- fechaTransaccion

**CIUDADES**
- id: key autincr.
- codigo_postal (enlaza con USUARIOS)
- nombre

**FAVORITOS**
- idProducto (enlaza con PRODUCTOS)
- idUsuario (enlaza con USUARIOS)
- fecha

**FAQ**
- orden
- pregunta
- respuesta