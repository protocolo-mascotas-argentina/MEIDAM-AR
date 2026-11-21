# MEIDAM-AR 0.3.0

Modelo Estándar de Intercambio de Datos Abiertos de Mascotas de Argentina.

- Versión: 0.3.0
- Estado: Borrador
- Fecha de publicación: 2026-11-20
- Editor: Misión Mascota
- Licencia: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)
- JSON Schema: <https://misionmascota.org/desarrolladores/estandar/0.3.0/pet.schema.json>

## Propósito

MEIDAM-AR define un lenguaje formal y uniforme para describir mascotas y sus casos (pérdidas, hallazgos y avistamientos), de modo que cualquier sistema pueda producir, intercambiar y procesar estos datos sin ambigüedad.

Los nombres de campos y los códigos de valores están en inglés y coinciden con los que Misión Mascota utiliza internamente. Cada valor lleva su etiqueta en español, que es la que debe mostrarse a las personas usuarias.

Esta versión es un borrador: puede cambiar antes de la versión 1.0.0.

## Convenciones

- **Códigos**: Los valores enumerados se intercambian siempre por su código, nunca por su etiqueta. Las etiquetas en español son de referencia para la interfaz de usuario.
- **null / ausente**: No reportado: nadie informó el dato.
- **U**: En los rasgos de la mascota (sexo y campos Sí/No): observado, no determinable. Alguien miró y no pudo establecerlo. En el estado de un caso, U significa No contactable.
- **Fechas**: ISO 8601, formato AAAA-MM-DD.
- **Países**: ISO 3166-1 alfa-2, dos letras en mayúsculas (AR).
- **Documento**: Un documento lleva una mascota (pet) y, opcionalmente, uno solo de sus casos: lost_pet, found_pet o seen_pet. La clave misma indica el tipo de caso.
- **Unidades**: Peso en kilogramos (kg), altura en centímetros (cm).
- **Colores**: Hexadecimal #RRGGBB en mayúsculas, restringido a la paleta cerrada de cada campo.
- **Obsoleto**: Un campo obsoleto se sigue aceptando, pero los productores deben preferir su reemplazo. Se retira solo en una versión mayor.
- **Origen**: Cada caso lleva origin: quién lo publicó (publisher, su dominio), con qué identificador y en qué dirección. El par publisher + id identifica al caso entre plataformas.
- **Contacto**: Los datos de contacto nunca forman parte del estándar. El único camino hacia la familia o hacia quien tiene a la mascota es origin.url.
- **Fotos**: Solo fotos del animal, públicas en su plataforma de origen. Nunca afiches (suelen tener teléfonos o direcciones) ni fotos con personas.
- **Versionado**: SemVer. Una versión menor agrega campos o valores; una versión mayor rompe la compatibilidad.

## `pet` · Mascota

Las características de un animal, independientes de cualquier caso. Es la fuente autoritativa de sus rasgos.

### Identidad

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `species` **requerido** | string | Especie | `D` Perro · `C` Gato |
| `name` | string, ≤ 255 | Nombre | — |
| `name_response` | boolean | Responde a su nombre | — |
| `gender` | string | Sexo | `M` Macho · `F` Hembra · `U` Sin determinar |
| `breed` | string, ≤ 255 | Raza | Texto libre. Un catálogo de razas está previsto. |
| `is_pure_bred` | boolean | De raza pura | — |
| `date_of_birth` | string (date) | Fecha de nacimiento | — |
| `is_exact_dob` | boolean | Fecha de nacimiento exacta | false indica que date_of_birth es aproximada. |
| `is_neutered` | string | Castrado/a | `Y` Sí · `N` No · `U` Sin determinar |

### Rasgos físicos

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `size` | integer | Tamaño | `1` Mini / Toy · `2` Pequeño · `3` Mediano · `4` Grande · `5` Gigante |
| `weight_kg` | number | Peso | Unidad: kg. Hasta dos decimales. |
| `height_cm` | integer | Altura a la cruz | Unidad: cm. |

### Pelaje y ojos

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `coat_length` | integer | Largo del pelaje | `0` Sin pelo · `1` Pelo corto · `2` Pelo medio · `3` Pelo largo |
| `coat_pattern` | string | Patrón del pelaje | `S` Sólido (un solo color) · `B` Bicolor · `T` Tricolor · `A` Atigrado / brindle · `M` Manchado · `P` Moteado / ruano · `C` Carey · `I` Siamés (puntos) |
| `coat_color_1` | string | Color de pelaje principal | Paleta `coat` |
| `coat_color_2` | string | Color de pelaje secundario | Paleta `coat` |
| `coat_color_3` | string | Color de pelaje terciario | Paleta `coat` |
| `eyes_color` | string | Color de ojos | Paleta `eyes` |
| `eyes_color_2` | string | Color del segundo ojo | Paleta `eyes`. Solo ante heterocromía (ojos de distinto color). |

### Cola y orejas

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `tail_type` | string | Tipo de cola | `L` Larga · `M` Media · `C` Corta · `E` Enroscada · `X` Cortada (amputada) · `U` Muñón · `N` Sin cola (de nacimiento) |
| `tail_length` *obsoleto* | integer | Cola | `0` Sin cola (cortada) · `1` Con cola (natural). Obsoleto: usar tail_type. |
| `tail_notes` | string, ≤ 255 | Detalle de la cola | — |
| `ear_type` | string | Tipo de orejas | `E` Erguidas / paradas · `C` Caídas · `S` Semierguidas (quebradas) · `X` Cortadas · `P` Muy peludas / con flecos |

### Identificación

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `collar` | string | Collar | `Y` Sí · `N` No · `U` Sin determinar |
| `collar_color` | string | Color del collar | Paleta `collar` |
| `collar_description` | string, ≤ 255 | Descripción del collar | — |
| `idtag` | string | Chapita identificatoria | `Y` Sí · `N` No · `U` Sin determinar |
| `idtag_description` | string, ≤ 255 | Descripción de la chapita | — |
| `description` | string | Descripción | Texto libre: señas particulares, comportamiento, contexto. |

### Fotos

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `photos` | array | Fotos | Lista de `photo`, hasta 10. La primera es la principal. |

## `lost_pet` · Mascota perdida

Una familia busca a su mascota. Se intercambia junto a la mascota que describe.

Excluyente: un documento no la lleva junto a `found_pet` ni `seen_pet`.

### Caso

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `status` **requerido** | string | Estado | `A` Activo · `T` Adoptado · `D` Fallecido · `R` Reunido · `E` Expirado · `I` Desistido · `U` No contactable |
| `lost_at` **requerido** | string (date) | Fecha de la pérdida | — |
| `reported_at` | string (date) | Fecha del reporte | — |
| `reunited_at` | string (date) | Fecha del reencuentro | Solo con status R. |
| `source` | string | Origen | `INTERNAL` Interno · `INSTAGRAM` Instagram. Dónde se publicó el caso originalmente. |
| `location` **requerido** | object | Lugar de la pérdida | Estructura `location` |
| `origin` **requerido** | object | Origen del caso | Estructura `origin` |

### Relato y recompensa

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `storytelling` | string | Relato | Texto libre: qué pasó y cómo. |
| `reward_optin` | boolean | Ofrece recompensa | Solo indica que hay recompensa. El monto es privado y no se intercambia. |

## `found_pet` · Mascota encontrada

Alguien tiene a una mascota que encontró, en tránsito, y busca a su familia. Se intercambia junto a la mascota que describe.

Excluyente: un documento no la lleva junto a `lost_pet` ni `seen_pet`.

### Caso

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `status` **requerido** | string | Estado | `A` Activo · `T` Adoptado · `D` Fallecido · `R` Reunido · `E` Expirado · `I` Desistido · `U` No contactable |
| `found_at` **requerido** | string (date) | Fecha del hallazgo | — |
| `reported_at` | string (date) | Fecha del reporte | — |
| `reunited_at` | string (date) | Fecha del reencuentro | Solo con status R. |
| `source` | string | Origen | `INTERNAL` Interno · `INSTAGRAM` Instagram. Dónde se publicó el caso originalmente. |
| `location` **requerido** | object | Lugar del hallazgo | Estructura `location`. Dónde se encontró a la mascota, no dónde está en tránsito. |
| `origin` **requerido** | object | Origen del caso | Estructura `origin` |

### Relato

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `storytelling` | string | Relato | Texto libre: cómo y en qué estado se la encontró. |

### Tránsito

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `adoption_flagged_at` | string (date) | En adopción desde | Quien la tiene la ofrece en adopción. El caso sigue activo: la familia todavía puede aparecer. |
| `transit_flagged_at` | string (date) | Busca nuevo tránsito desde | Quien la tiene ya no puede alojarla. |
| `transit_reason` | string | Motivo del pedido de tránsito | — |

## `seen_pet` · Mascota avistada

Alguien vio a una mascota que parecía perdida, sin retenerla. Se intercambia junto a la mascota que describe.

Excluyente: un documento no la lleva junto a `lost_pet` ni `found_pet`.

### Caso

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `status` **requerido** | string | Estado | `A` Activo · `T` Adoptado · `D` Fallecido · `R` Reunido · `E` Expirado · `I` Desistido · `U` No contactable |
| `seen_at` **requerido** | string (date) | Fecha del avistamiento | — |
| `reported_at` | string (date) | Fecha del reporte | — |
| `reunited_at` | string (date) | Fecha del reencuentro | Solo con status R. |
| `source` | string | Origen | `INTERNAL` Interno · `INSTAGRAM` Instagram. Dónde se publicó el caso originalmente. |
| `location` **requerido** | object | Lugar del avistamiento | Estructura `location` |
| `origin` **requerido** | object | Origen del caso | Estructura `origin` |

## `location` · Ubicación

Dónde ocurrió un caso. No es una clave del documento: se usa dentro de lost_pet, found_pet y seen_pet. La altura exacta de la calle no forma parte del estándar, para no exponer domicilios.

Estructura anidada: no es una clave del documento.

### Ubicación

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `country` | string | País | Código ISO 3166-1 alfa-2 en mayúsculas, por ejemplo AR. |
| `state` **requerido** | string | Provincia | `Ciudad Autónoma de Buenos Aires` Ciudad Autónoma de Buenos Aires · `Buenos Aires` Buenos Aires · `Catamarca` Catamarca · `Chaco` Chaco · `Chubut` Chubut · `Córdoba` Córdoba · `Corrientes` Corrientes · `Entre Ríos` Entre Ríos · `Formosa` Formosa · `Jujuy` Jujuy · `La Pampa` La Pampa · `La Rioja` La Rioja · `Mendoza` Mendoza · `Misiones` Misiones · `Neuquén` Neuquén · `Río Negro` Río Negro · `Salta` Salta · `San Juan` San Juan · `San Luis` San Luis · `Santa Cruz` Santa Cruz · `Santa Fe` Santa Fe · `Santiago del Estero` Santiago del Estero · `Tierra del Fuego` Tierra del Fuego · `Tucumán` Tucumán |
| `city` | string, ≤ 50 | Ciudad o partido | — |
| `zone` | string, ≤ 80 | Barrio o localidad | — |
| `postal_code` | string, ≤ 255 | Código postal | Cuatro dígitos (1826) o una letra y cuatro dígitos (B1826). |
| `street` | string, ≤ 255 | Calle o intersección | Sin altura. |
| `lat` | number | Latitud | WGS 84, grados decimales. Hasta tres decimales (unos 110 m) al intercambiar, para no señalar un domicilio. |
| `lng` | number | Longitud | WGS 84, grados decimales. Hasta tres decimales (unos 110 m) al intercambiar, para no señalar un domicilio. |

## `origin` · Origen

Quién publicó el caso y dónde verlo. Es la única vía de contacto: quien reconozca a la mascota sigue url y se comunica en la plataforma de origen.

Estructura anidada: no es una clave del documento.

### Origen

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `publisher` **requerido** | string (hostname) | Plataforma | Dominio de la plataforma que publicó el caso, por ejemplo misionmascota.org. |
| `id` **requerido** | string, ≤ 255 | Identificador | Identificador del caso en esa plataforma. Estable: no cambia si el caso se edita. Sin comas. |
| `url` **requerido** | string (uri) | Dirección del caso | Página pública del caso en la plataforma de origen. |

## `photo` · Foto

Una foto del animal, servida por su plataforma de origen.

Estructura anidada: no es una clave del documento.

### Foto

| Campo | Tipo | Etiqueta | Valores |
| --- | --- | --- | --- |
| `url` **requerido** | string (uri) | Imagen | Tamaño completo, apta para comparar imágenes. |
| `thumbnail_url` | string (uri) | Miniatura | — |

## Paletas de colores

### `coat`

- `#000000` Negro
- `#FFFFFF` Blanco
- `#FFFDD0` Crema
- `#E5AA70` Arena / Beige
- `#FFD700` Marrón Dorado
- `#B5651D` Marrón Madera
- `#654321` Marrón Chocolate
- `#A52A2A` Marrón Rojizo
- `#808080` Gris
- `#C0C0C0` Plata
- `#8099B2` Azul Grisáceo

### `eyes`

- `#5A3C28` Marrón Oscuro
- `#C58E55` Marrón Claro / Ámbar
- `#997C57` Avellana
- `#81878B` Gris
- `#6B8E23` Verde Oliva
- `#6495ED` Azul Cielo

### `collar`

- `#000000` Negro
- `#FFFFFF` Blanco
- `#FF0000` Rojo
- `#00FF00` Verde
- `#0000FF` Azul
- `#FFFF00` Amarillo
- `#FFA500` Naranja
- `#800080` Púrpura
- `#00FFFF` Cian
- `#FFC0CB` Rosa
- `#808080` Gris
- `#800000` Granate
- `#008000` Verde Oscuro
- `#000080` Azul Marino
- `#FFD700` Dorado
- `#A52A2A` Marrón

## Ejemplos

### Mascota perdida

```json
{
    "$schema": "https://misionmascota.org/desarrolladores/estandar/0.3.0/pet.schema.json",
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

### Mascota encontrada

```json
{
    "$schema": "https://misionmascota.org/desarrolladores/estandar/0.3.0/pet.schema.json",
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
    "found_pet": {
        "status": "A",
        "source": "INTERNAL",
        "origin": {
            "publisher": "misionmascota.org",
            "id": "MMN 1907",
            "url": "https://misionmascota.org/mascota/ficha/1907"
        },
        "found_at": "2026-11-17",
        "reported_at": "2026-11-17",
        "location": {
            "country": "AR",
            "state": "Buenos Aires",
            "city": "Lanús",
            "zone": "Monte Chingolo",
            "postal_code": "1825",
            "street": "Camino General Belgrano y Río de Janeiro",
            "lat": -34.733,
            "lng": -58.352
        },
        "storytelling": "Estaba en la parada del colectivo, asustado pero sano."
    }
}
```

### Mascota avistada

```json
{
    "$schema": "https://misionmascota.org/desarrolladores/estandar/0.3.0/pet.schema.json",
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
    "seen_pet": {
        "status": "A",
        "source": "INTERNAL",
        "origin": {
            "publisher": "misionmascota.org",
            "id": "MMN 1911",
            "url": "https://misionmascota.org/mascota/ficha/1911"
        },
        "seen_at": "2026-11-16",
        "location": {
            "country": "AR",
            "state": "Buenos Aires",
            "city": "Lanús",
            "zone": "Valentín Alsina",
            "street": "Av. Remedios de Escalada de San Martín y Margarita Weild",
            "lat": -34.67,
            "lng": -58.412
        }
    }
}
```

## Previsto

- Catálogo de razas.

## Historial de versiones

- **0.3.0** (2026-11-20): Origen del caso (origin), fotos del animal y coordenadas de hasta tres decimales al intercambiar.
- **0.2.0** (2026-11-20): Casos lost_pet, found_pet y seen_pet, con su ubicación.
- **0.1.0** (2026-11-19): Borrador inicial: estructura de la mascota.
