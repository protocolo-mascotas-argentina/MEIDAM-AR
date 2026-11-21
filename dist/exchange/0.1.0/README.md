# MEIDAM-AR Intercambio 0.1.0

Protocolo de intercambio de casos entre plataformas de MEIDAM-AR.

- Versión: 0.1.0
- Estado: Borrador
- Fecha de publicación: 2026-11-20
- Editor: Misión Mascota
- Licencia: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)
- Datos: [MEIDAM-AR 0.3.0](https://misionmascota.org/desarrolladores/estandar/0.3.0)
- Ruta base: `/meidam/v1`
- OpenAPI 3.1: <https://misionmascota.org/desarrolladores/intercambio/0.1.0/openapi.json>

## Propósito

MEIDAM-AR Intercambio define cómo dos plataformas de búsqueda de mascotas comparten casos de pérdida, hallazgo y avistamiento descritos con MEIDAM-AR. Toda plataforma que lo implementa expone los mismos puntos de acceso, de modo que el intercambio funciona en ambos sentidos.

El flujo central es la búsqueda: una plataforma envía uno de sus casos, la otra lo compara con los suyos y devuelve solo los candidatos que vale la pena revisar. Con esos candidatos, quien preguntó descarga fotos, compara imágenes y decide si sigue el caso.

Los datos de contacto nunca viajan por este protocolo. Quien reconoce a una mascota sigue origin.url y se comunica en la plataforma de origen.

Esta versión es un borrador: puede cambiar antes de la versión 1.0.0.

## Convenciones

- **Transporte**: Solo HTTPS. Cuerpos JSON en UTF-8 (application/json).
- **Autenticación**: Cada plataforma emite claves a las demás. La clave viaja en la cabecera Authorization: Bearer <clave> y habilita permisos concretos.
- **Documentos**: Cada caso viaja como un documento MEIDAM-AR (mascota + un caso), sin la clave $schema. Cada documento declara su meidam_version.
- **Identidad**: Un caso se identifica por el par origin.publisher + origin.id. En las rutas, {id} es origin.id codificado según RFC 3986.
- **Paginación**: Por cursor opaco. La respuesta trae next_cursor; null indica el final. Un cursor puede vencer: ante 400 invalid-cursor se vuelve a empezar sin cursor.
- **Fechas y horas**: Fechas AAAA-MM-DD. Momentos (at) en ISO 8601 con zona horaria, por ejemplo 2026-11-20T14:05:00-03:00.
- **Ventana**: Se comparten casos actualizados en los últimos 180 días. Un caso cerrado (status distinto de A) se sigue compartiendo dentro de la ventana para que las copias se cierren.
- **Errores**: RFC 9457 (application/problem+json). El campo type es un URN urn:meidam-ar:problem:<código>.
- **Límites**: Cada plataforma fija los suyos y los informa en su descubrimiento. Al excederlos responde 429 con la cabecera Retry-After.
- **Versionado**: La versión mayor del protocolo va en la ruta (/meidam/v1). Dentro de una versión mayor, los clientes ignoran los campos que no conocen.

## Permisos

- `cases:read`: Leer casos, cambios y fotos
- `search`: Buscar casos parecidos
- `matches:write`: Proponer coincidencias

## Descubrimiento: `GET /.well-known/meidam.json`

Cada plataforma publica, sin autenticación, quién es y dónde atiende. El dominio que sirve el archivo es la identidad de la plataforma: publisher debe coincidir con él.

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `publisher` **requerido** | string | Dominio de la plataforma |
| `name` **requerido** | string | Nombre para mostrar |
| `base_url` **requerido** | string | URL base del protocolo. Termina en la versión mayor, por ejemplo https://misionmascota.org/meidam/v1. |
| `protocol_versions` **requerido** | array | Versiones del protocolo que atiende |
| `meidam_versions` **requerido** | array | Versiones de MEIDAM-AR que produce y acepta |
| `keys_url` **requerido** | string | Dónde pedir una clave |
| `terms_url` **requerido** | string | Condiciones de uso de los datos |
| `contact_email` **requerido** | string | Correo del equipo técnico |
| `limits` | object | Límites por clave. per_minute, per_day y searches_per_day. |

```json
{
    "publisher": "misionmascota.org",
    "name": "Misión Mascota",
    "base_url": "https://misionmascota.org/meidam/v1",
    "protocol_versions": [
        "0.1.0"
    ],
    "meidam_versions": [
        "0.3.0"
    ],
    "keys_url": "https://misionmascota.org/desarrolladores",
    "terms_url": "https://misionmascota.org/desarrolladores/intercambio",
    "contact_email": "info@misionmascota.org",
    "limits": {
        "per_minute": 60,
        "per_day": 10000,
        "searches_per_day": 500
    }
}
```

## `GET /meidam/v1/cases` · Listar casos

Permiso: `cases:read`.

Casos compartidos dentro de la ventana, del más reciente al más antiguo. Pensado para una primera carga o para consultar casos puntuales por identificador.

### Parámetros

| Nombre | Dónde | Tipo | Descripción |
| --- | --- | --- | --- |
| `type` | query | string | Tipo de caso. Valores: `lost`, `found`, `seen` |
| `species` | query | string | Especie. Valores: `D`, `C` |
| `state` | query | string | Provincia. Un valor de location.state. |
| `lat` | query | number | Latitud del centro. Junto con lng y radius_km. |
| `lng` | query | number | Longitud del centro |
| `radius_km` | query | number | Radio. Hasta 50 km. |
| `ids` | query | string | Identificadores. origin.id separados por comas, hasta 50. Excluye los demás filtros. Para seguir casos puntuales. |
| `limit` | query | integer | Tamaño de página. Hasta 100. Por omisión, 50. |
| `cursor` | query | string | Cursor |

### Respuesta 200

```json
{
    "data": [
        {
            "meidam_version": "0.3.0",
            "pet": {
                "species": "D",
                "name": "Toby",
                "name_response": true,
                "gender": "M",
                "breed": "Mestizo",
                "is_pure_bred": false,
                "date_of_birth": "2021-03-01",
                "is_exact_dob": false,
                "is_neutered": "Y",
                "size": 3,
                "weight_kg": 14.5,
                "coat_length": 1,
                "coat_pattern": "B",
                "coat_color_1": "#654321",
                "coat_color_2": "#FFFFFF",
                "eyes_color": "#5A3C28",
                "tail_type": "L",
                "ear_type": "C",
                "collar": "Y",
                "collar_color": "#FF0000",
                "idtag": "N",
                "description": "Mancha blanca en el pecho, muy sociable.",
                "photos": [
                    {
                        "url": "https://misionmascota.org/storage/1842/toby.jpg",
                        "thumbnail_url": "https://misionmascota.org/storage/1842/conversions/toby-thumbnail.jpg"
                    }
                ]
            },
            "lost_pet": {
                "status": "A",
                "source": "INTERNAL",
                "origin": {
                    "publisher": "misionmascota.org",
                    "id": "MMN 1842",
                    "url": "https://misionmascota.org/mascota/ficha/1842"
                },
                "lost_at": "2026-11-15",
                "reported_at": "2026-11-16",
                "location": {
                    "country": "AR",
                    "state": "Buenos Aires",
                    "city": "Lanús",
                    "zone": "Remedios de Escalada",
                    "postal_code": "1826",
                    "street": "Av. Hipólito Yrigoyen y 29 de Septiembre",
                    "lat": -34.727,
                    "lng": -58.395
                },
                "storytelling": "Se asustó con la pirotecnia y salió por el portón.",
                "reward_optin": true
            }
        }
    ],
    "next_cursor": "eyJpZCI6MTg0Mn0"
}
```

Errores: `invalid-request`, `invalid-cursor`, `unauthenticated`, `forbidden`, `rate-limited`.

## `GET /meidam/v1/cases/{id}` · Leer un caso

Permiso: `cases:read`.

Un caso compartido. Si dejó de compartirse, responde 410: la copia debe borrarse.

### Parámetros

| Nombre | Dónde | Tipo | Descripción |
| --- | --- | --- | --- |
| `id` **requerido** | path | string | origin.id del caso |

### Respuesta 200

```json
{
    "meidam_version": "0.3.0",
    "pet": {
        "species": "D",
        "name": "Toby",
        "name_response": true,
        "gender": "M",
        "breed": "Mestizo",
        "is_pure_bred": false,
        "date_of_birth": "2021-03-01",
        "is_exact_dob": false,
        "is_neutered": "Y",
        "size": 3,
        "weight_kg": 14.5,
        "coat_length": 1,
        "coat_pattern": "B",
        "coat_color_1": "#654321",
        "coat_color_2": "#FFFFFF",
        "eyes_color": "#5A3C28",
        "tail_type": "L",
        "ear_type": "C",
        "collar": "Y",
        "collar_color": "#FF0000",
        "idtag": "N",
        "description": "Mancha blanca en el pecho, muy sociable.",
        "photos": [
            {
                "url": "https://misionmascota.org/storage/1842/toby.jpg",
                "thumbnail_url": "https://misionmascota.org/storage/1842/conversions/toby-thumbnail.jpg"
            }
        ]
    },
    "lost_pet": {
        "status": "A",
        "source": "INTERNAL",
        "origin": {
            "publisher": "misionmascota.org",
            "id": "MMN 1842",
            "url": "https://misionmascota.org/mascota/ficha/1842"
        },
        "lost_at": "2026-11-15",
        "reported_at": "2026-11-16",
        "location": {
            "country": "AR",
            "state": "Buenos Aires",
            "city": "Lanús",
            "zone": "Remedios de Escalada",
            "postal_code": "1826",
            "street": "Av. Hipólito Yrigoyen y 29 de Septiembre",
            "lat": -34.727,
            "lng": -58.395
        },
        "storytelling": "Se asustó con la pirotecnia y salió por el portón.",
        "reward_optin": true
    }
}
```

Errores: `unauthenticated`, `forbidden`, `not-found`, `gone`, `rate-limited`.

## `GET /meidam/v1/changes` · Seguir los cambios

Permiso: `cases:read`.

Altas, modificaciones y bajas en orden, desde el comienzo de la ventana o desde el cursor indicado. Un cambio upsert trae el documento completo; un cambio delete solo trae el origen: la copia debe borrarse dentro de las 24 horas.

### Parámetros

| Nombre | Dónde | Tipo | Descripción |
| --- | --- | --- | --- |
| `limit` | query | integer | Tamaño de página. Hasta 500. Por omisión, 100. |
| `cursor` | query | string | Cursor. Sin cursor, desde el comienzo de la ventana. Una página vacía con next_cursor indica que no hay novedades: se vuelve a consultar más tarde con el mismo cursor. |

### Respuesta 200

```json
{
    "changes": [
        {
            "event": "upsert",
            "at": "2026-11-20T09:12:00-03:00",
            "origin": {
                "publisher": "misionmascota.org",
                "id": "MMN 1842",
                "url": "https://misionmascota.org/mascota/ficha/1842"
            },
            "document": {
                "meidam_version": "0.3.0",
                "pet": {
                    "species": "D",
                    "name": "Toby",
                    "name_response": true,
                    "gender": "M",
                    "breed": "Mestizo",
                    "is_pure_bred": false,
                    "date_of_birth": "2021-03-01",
                    "is_exact_dob": false,
                    "is_neutered": "Y",
                    "size": 3,
                    "weight_kg": 14.5,
                    "coat_length": 1,
                    "coat_pattern": "B",
                    "coat_color_1": "#654321",
                    "coat_color_2": "#FFFFFF",
                    "eyes_color": "#5A3C28",
                    "tail_type": "L",
                    "ear_type": "C",
                    "collar": "Y",
                    "collar_color": "#FF0000",
                    "idtag": "N",
                    "description": "Mancha blanca en el pecho, muy sociable.",
                    "photos": [
                        {
                            "url": "https://misionmascota.org/storage/1842/toby.jpg",
                            "thumbnail_url": "https://misionmascota.org/storage/1842/conversions/toby-thumbnail.jpg"
                        }
                    ]
                },
                "lost_pet": {
                    "status": "A",
                    "source": "INTERNAL",
                    "origin": {
                        "publisher": "misionmascota.org",
                        "id": "MMN 1842",
                        "url": "https://misionmascota.org/mascota/ficha/1842"
                    },
                    "lost_at": "2026-11-15",
                    "reported_at": "2026-11-16",
                    "location": {
                        "country": "AR",
                        "state": "Buenos Aires",
                        "city": "Lanús",
                        "zone": "Remedios de Escalada",
                        "postal_code": "1826",
                        "street": "Av. Hipólito Yrigoyen y 29 de Septiembre",
                        "lat": -34.727,
                        "lng": -58.395
                    },
                    "storytelling": "Se asustó con la pirotecnia y salió por el portón.",
                    "reward_optin": true
                }
            }
        },
        {
            "event": "delete",
            "at": "2026-11-20T10:40:00-03:00",
            "origin": {
                "publisher": "misionmascota.org",
                "id": "MMN 1790",
                "url": "https://misionmascota.org/mascota/ficha/1790"
            }
        }
    ],
    "next_cursor": "eyJzZXEiOjQ0MTJ9"
}
```

Errores: `invalid-cursor`, `unauthenticated`, `forbidden`, `rate-limited`.

## `GET /meidam/v1/cases/{id}/media` · Fotos de un caso

Permiso: `cases:read`.

Las fotos públicas del animal, en tamaño completo, para comparar imágenes. Se piden solo para los candidatos que vale la pena revisar.

### Parámetros

| Nombre | Dónde | Tipo | Descripción |
| --- | --- | --- | --- |
| `id` **requerido** | path | string | origin.id del caso |

### Respuesta 200

```json
{
    "photos": [
        {
            "url": "https://misionmascota.org/storage/1842/toby.jpg",
            "thumbnail_url": "https://misionmascota.org/storage/1842/conversions/toby-thumbnail.jpg"
        }
    ]
}
```

Errores: `unauthenticated`, `forbidden`, `not-found`, `gone`, `rate-limited`.

## `POST /meidam/v1/search` · Buscar casos parecidos

Permiso: `search`.

Se envía un caso propio; quien responde lo compara con sus casos de tipo opuesto (una pérdida contra hallazgos y avistamientos, y viceversa) y devuelve hasta 20 candidatos que superan su propio umbral, del más parecido al menos parecido. Los documentos de la respuesta no traen fotos. Quien responde puede, además, revisar el caso recibido por su cuenta y seguirlo si lo considera prometedor.

### Solicitud

Un documento con pet y un caso, que incluye origin. Requiere al menos pet.species, pet.size y pet.coat_color_1.

```json
{
    "meidam_version": "0.3.0",
    "pet": {
        "species": "D",
        "gender": "M",
        "size": 3,
        "coat_length": 1,
        "coat_pattern": "B",
        "coat_color_1": "#654321",
        "coat_color_2": "#FFFFFF",
        "collar": "Y",
        "collar_color": "#FF0000",
        "idtag": "N",
        "description": "Macho mediano, marrón con el pecho blanco. Collar rojo sin chapita."
    },
    "found_pet": {
        "status": "A",
        "found_at": "2026-11-17",
        "reported_at": "2026-11-17",
        "source": "INTERNAL",
        "origin": {
            "publisher": "otraplataforma.org",
            "id": "F-5521",
            "url": "https://otraplataforma.org/casos/F-5521"
        },
        "location": {
            "country": "AR",
            "state": "Buenos Aires",
            "city": "Lanús",
            "zone": "Monte Chingolo",
            "street": "Camino General Belgrano y Río de Janeiro",
            "lat": -34.733,
            "lng": -58.352
        },
        "storytelling": "Estaba en la parada del colectivo, asustado pero sano."
    }
}
```

### Respuesta 200

```json
{
    "candidates": [
        {
            "score": 87,
            "breakdown": {
                "physical": 91,
                "distance_km": 4.2,
                "days_apart": 2
            },
            "document": {
                "meidam_version": "0.3.0",
                "pet": {
                    "species": "D",
                    "name": "Toby",
                    "name_response": true,
                    "gender": "M",
                    "breed": "Mestizo",
                    "is_pure_bred": false,
                    "date_of_birth": "2021-03-01",
                    "is_exact_dob": false,
                    "is_neutered": "Y",
                    "size": 3,
                    "weight_kg": 14.5,
                    "coat_length": 1,
                    "coat_pattern": "B",
                    "coat_color_1": "#654321",
                    "coat_color_2": "#FFFFFF",
                    "eyes_color": "#5A3C28",
                    "tail_type": "L",
                    "ear_type": "C",
                    "collar": "Y",
                    "collar_color": "#FF0000",
                    "idtag": "N",
                    "description": "Mancha blanca en el pecho, muy sociable."
                },
                "lost_pet": {
                    "status": "A",
                    "source": "INTERNAL",
                    "origin": {
                        "publisher": "misionmascota.org",
                        "id": "MMN 1842",
                        "url": "https://misionmascota.org/mascota/ficha/1842"
                    },
                    "lost_at": "2026-11-15",
                    "reported_at": "2026-11-16",
                    "location": {
                        "country": "AR",
                        "state": "Buenos Aires",
                        "city": "Lanús",
                        "zone": "Remedios de Escalada",
                        "postal_code": "1826",
                        "street": "Av. Hipólito Yrigoyen y 29 de Septiembre",
                        "lat": -34.727,
                        "lng": -58.395
                    },
                    "storytelling": "Se asustó con la pirotecnia y salió por el portón.",
                    "reward_optin": true
                }
            }
        }
    ]
}
```

Errores: `invalid-document`, `insufficient-pet`, `unauthenticated`, `forbidden`, `rate-limited`.

## `POST /meidam/v1/matches` · Proponer una coincidencia

Permiso: `matches:write`.

Avisa que un caso de quien responde parece el mismo animal que un caso de quien envía. Se envía solo después de que una persona del equipo de quien envía la revisó. Quien recibe la procesa con su propio circuito de moderación.

### Solicitud

```json
{
    "case": {
        "publisher": "misionmascota.org",
        "id": "MMN 1842",
        "url": "https://misionmascota.org/mascota/ficha/1842"
    },
    "candidate": {
        "publisher": "otraplataforma.org",
        "id": "F-5521",
        "url": "https://otraplataforma.org/casos/F-5521"
    },
    "score": 87,
    "note": "Misma mancha blanca en el pecho y collar rojo."
}
```

### Respuesta 202

```json
{
    "id": "MMS 412",
    "status": "received"
}
```

Errores: `invalid-request`, `unauthenticated`, `forbidden`, `not-found`, `rate-limited`.

## Errores

| Código | Estado | Título | Detalle |
| --- | --- | --- | --- |
| `urn:meidam-ar:problem:invalid-request` | 400 | Solicitud inválida | Un parámetro falta, sobra o tiene un valor no válido. |
| `urn:meidam-ar:problem:invalid-cursor` | 400 | Cursor inválido o vencido | Volver a empezar sin cursor. |
| `urn:meidam-ar:problem:unauthenticated` | 401 | Sin autenticar | Falta la clave o no es válida. |
| `urn:meidam-ar:problem:forbidden` | 403 | Sin permiso | La clave no tiene el permiso necesario, o está pausada o revocada. |
| `urn:meidam-ar:problem:not-found` | 404 | No encontrado | El caso no existe o nunca se compartió. |
| `urn:meidam-ar:problem:gone` | 410 | Ya no se comparte | El caso se compartió y dejó de compartirse. La copia debe borrarse. |
| `urn:meidam-ar:problem:invalid-document` | 422 | Documento inválido | El documento no cumple MEIDAM-AR o le falta origin. El detalle va en errors. |
| `urn:meidam-ar:problem:insufficient-pet` | 422 | Mascota insuficiente para buscar | Una búsqueda requiere al menos pet.species, pet.size y pet.coat_color_1. |
| `urn:meidam-ar:problem:rate-limited` | 429 | Límite excedido | Reintentar después de los segundos indicados en Retry-After. |

```json
{
    "type": "urn:meidam-ar:problem:insufficient-pet",
    "title": "Mascota insuficiente para buscar",
    "status": 422,
    "detail": "Falta pet.size."
}
```

## Obligaciones

- Implementar todos los puntos de acceso de esta versión y publicar el archivo de descubrimiento.
- No enviar nunca datos de contacto: ni en campos, ni en textos libres, ni en fotos.
- Compartir solo fotos del animal que sean públicas en la plataforma de origen. Nunca afiches ni fotos con personas.
- Redondear las coordenadas a tres decimales antes de compartirlas.
- No compartir casos cuyos responsables se opusieron, ni casos importados de otras fuentes sin derecho a redistribuirlos.
- Borrar una copia dentro de las 24 horas de recibir un cambio delete o una respuesta 410, y descartar las copias no actualizadas en 180 días.
- Usar los datos solo para reunir mascotas con sus familias. No revenderlos ni cederlos.
- Mostrar el origen de cada caso ajeno, con un enlace a origin.url.
- Rechazar búsquedas sin origin y devolver como máximo 20 candidatos por búsqueda.
- Proponer coincidencias solo después de una revisión humana.

## Historial de versiones

- **0.1.0** (2026-11-20): Borrador inicial: descubrimiento, casos, cambios, fotos, búsqueda y coincidencias.
