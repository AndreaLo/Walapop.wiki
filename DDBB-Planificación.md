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

**PRODUCTOS**
- idVendedor (enlaza con USUARIOS)
- idProducto (enlaza con USUARIOS)
- nombre
- titulo
- descrpición
- precio
- fecha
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

**CIUDADES**
- id: key autincr.
- codigo_postal (enlaza con USUARIOS)
- nombre

**VALORACIONES**
- idComprador (enlaza con USUARIOS)
- idVendedor (enlaza con USUARIOS)
- idProducto (enlaza con PRODUCTOS)
- comentario
- puntuación: (rango 1-5)
- fecha
- he_vendido: boleano
- he_comprado: boleano

**FAVORITOS**
- idProducto (enlaza con PRODUCTOS)
- idUsuario (enlaza con USUARIOS)
- fecha

**FAQ**
- orden
- pregunta
- respuesta