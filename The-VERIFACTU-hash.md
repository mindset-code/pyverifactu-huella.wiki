> 🇬🇧 **English first · 🇪🇸 Español más abajo**

# The VERI\*FACTU hash

The hash is not "SHA-256 of the invoice". It is SHA-256 of **one specific string,
built from specific fields, in a specific order, with specific formatting**. Almost
every wrong implementation is wrong in the string, not in the hash — and a wrong
string still produces a perfectly valid-looking 64-character hash.

That is why this library exposes `cadena_de_entrada()` as a public function
rather than hiding it inside `huella_alta()`. See [[Design decisions]].

---

## The three record types

| Record | Constant | Fields |
|---|---|---|
| Alta (new invoice) | `CAMPOS_ALTA` | 8 |
| Anulación (cancellation) | `CAMPOS_ANULACION` | 5 |
| Evento (system event) | `CAMPOS_EVENTO` | 9 |

### Alta — `CAMPOS_ALTA`

```
IDEmisorFactura
NumSerieFactura
FechaExpedicionFactura
TipoFactura
CuotaTotal
ImporteTotal
Huella
FechaHoraHusoGenRegistro
```

### Anulación — `CAMPOS_ANULACION`

```
IDEmisorFacturaAnulada
NumSerieFacturaAnulada
FechaExpedicionFacturaAnulada
Huella
FechaHoraHusoGenRegistro
```

### Evento — `CAMPOS_EVENTO`

```
NIF
ID
IdSistemaInformatico
Version
NumeroInstalacion
NIF
TipoEvento
HuellaEvento
FechaHoraHusoGenEvento
```

`NIF` appears **twice on purpose**: the first is the NIF of the *informatic
system*, the second is the NIF of the party obliged to issue the invoice. It
looks like a copy-paste bug in the spec and it is not. The library keeps the
duplicate because removing it would produce a different — and wrong — hash.

---

## How the string is built

Each field becomes `Name=value`, joined with `&`. **Nothing is omitted**: an
empty field still contributes `Huella=` with nothing after the `=`. That is the
single most common mistake, and it is exactly what the first official vector
tests.

Two fields — `CuotaTotal` and `ImporteTotal` — go through numeric
normalisation rather than plain string conversion.

The result is hashed with SHA-256 and rendered as **64 uppercase hexadecimal
characters** (`LONGITUD_HUELLA = 64`).

---

## The three official AEAT vectors

These come from section 6 of the AEAT specification, pages 10–12. They are the
only tests in the suite that compare against a figure from the Tax Agency rather
than against our own idea of what should come out. **If any of these three
fails, the library is wrong even if everything else is green.**

### 6.1 — first record of the system, no previous hash

```
IDEmisorFactura=89890001K&NumSerieFactura=12345678/G33&FechaExpedicionFactura=01-01-2024&TipoFactura=F1&CuotaTotal=12.35&ImporteTotal=123.45&Huella=&FechaHoraHusoGenRegistro=2024-01-01T19:20:30+01:00
```

| | |
|---|---|
| Length | **199** characters |
| Hash | `3C464DAF61ACB827C65FDA19F352A4E3BDC2C640E9E9FC4CC058073F38F12F60` |

Note `&Huella=&` in the middle: the empty previous hash is present, not skipped.

### 6.2 — an alta chained to the previous record

```
IDEmisorFactura=89890001K&NumSerieFactura=12345679/G34&FechaExpedicionFactura=01-01-2024&TipoFactura=F1&CuotaTotal=12.35&ImporteTotal=123.45&Huella=3C464DAF61ACB827C65FDA19F352A4E3BDC2C640E9E9FC4CC058073F38F12F60&FechaHoraHusoGenRegistro=2024-01-01T19:20:35+01:00
```

| | |
|---|---|
| Length | **263** characters |
| Hash | `F7B94CFD8924EDFF273501B01EE5153E4CE8F259766F88CF6ACB8935802A2B97` |

### 6.3 — cancellation of the record above

```
IDEmisorFacturaAnulada=89890001K&NumSerieFacturaAnulada=12345679/G34&FechaExpedicionFacturaAnulada=01-01-2024&Huella=F7B94CFD8924EDFF273501B01EE5153E4CE8F259766F88CF6ACB8935802A2B97&FechaHoraHusoGenRegistro=2024-01-01T19:20:40+01:00
```

| | |
|---|---|
| Length | **232** characters |
| Hash | `177547C0D57AC74748561D054A9CEC14B4C4EA23D1BEFD6F2E69E3A388F90C68` |

The lengths are asserted in the test suite alongside the hashes. A hash mismatch
tells you *that* you are wrong; a length mismatch tells you *where*.

---

## Errors

| Exception | Raised when |
|---|---|
| `ErrorDeHuella` (subclass of `ValueError`) | The number of values does not match the number of fields, or a value cannot be normalised |
| `ErrorDeEncadenamiento` (subclass of `ErrorDeHuella`) | A record is chained to a hash that is not the previous one |

Both are `ValueError` subclasses, so an existing `except ValueError` in your code
keeps working.

---
---

# 🇪🇸 Español

# La huella de VERI\*FACTU

La huella no es «el SHA-256 de la factura». Es el SHA-256 de **una cadena
concreta, construida con unos campos concretos, en un orden concreto y con un
formato concreto**. Casi todas las implementaciones incorrectas fallan en la
cadena, no en el hash — y una cadena mal construida sigue produciendo una huella
de 64 caracteres con toda la pinta de ser válida.

Por eso esta biblioteca expone `cadena_de_entrada()` como función pública en vez
de esconderla dentro de `huella_alta()`. Ver [[Design decisions]].

---

## Los tres tipos de registro

| Registro | Constante | Campos |
|---|---|---|
| Alta | `CAMPOS_ALTA` | 8 |
| Anulación | `CAMPOS_ANULACION` | 5 |
| Evento | `CAMPOS_EVENTO` | 9 |

### Alta — `CAMPOS_ALTA`

```
IDEmisorFactura
NumSerieFactura
FechaExpedicionFactura
TipoFactura
CuotaTotal
ImporteTotal
Huella
FechaHoraHusoGenRegistro
```

### Anulación — `CAMPOS_ANULACION`

```
IDEmisorFacturaAnulada
NumSerieFacturaAnulada
FechaExpedicionFacturaAnulada
Huella
FechaHoraHusoGenRegistro
```

### Evento — `CAMPOS_EVENTO`

```
NIF
ID
IdSistemaInformatico
Version
NumeroInstalacion
NIF
TipoEvento
HuellaEvento
FechaHoraHusoGenEvento
```

`NIF` aparece **dos veces a propósito**: el primero es el del sistema
informático y el segundo el del obligado a expedir la factura. Parece un error
de copiar y pegar en la especificación y no lo es. La biblioteca mantiene el
duplicado porque quitarlo produciría una huella distinta —y equivocada—.

---

## Cómo se construye la cadena

Cada campo se convierte en `Nombre=valor` y se unen con `&`. **No se omite
nada**: un campo vacío sigue aportando `Huella=` sin nada detrás del `=`. Ese es
el error más frecuente, y es exactamente lo que comprueba el primer vector
oficial.

Dos campos —`CuotaTotal` e `ImporteTotal`— pasan por normalización numérica en
lugar de por conversión directa a texto.

El resultado se pasa por SHA-256 y se representa como **64 caracteres
hexadecimales en mayúsculas** (`LONGITUD_HUELLA = 64`).

---

## Los tres vectores oficiales de la AEAT

Salen del apartado 6 de la especificación de la AEAT, páginas 10 a 12. Son las
únicas pruebas de la batería que comparan contra un dato de la Agencia y no
contra nuestra propia idea de lo que debería salir. **Si alguno de los tres
falla, la biblioteca está mal aunque el resto esté en verde.**

### 6.1 — primer registro del sistema, sin huella anterior

```
IDEmisorFactura=89890001K&NumSerieFactura=12345678/G33&FechaExpedicionFactura=01-01-2024&TipoFactura=F1&CuotaTotal=12.35&ImporteTotal=123.45&Huella=&FechaHoraHusoGenRegistro=2024-01-01T19:20:30+01:00
```

| | |
|---|---|
| Longitud | **199** caracteres |
| Huella | `3C464DAF61ACB827C65FDA19F352A4E3BDC2C640E9E9FC4CC058073F38F12F60` |

Fíjate en el `&Huella=&` del medio: la huella anterior vacía está presente, no se
salta.

### 6.2 — alta encadenada al registro anterior

```
IDEmisorFactura=89890001K&NumSerieFactura=12345679/G34&FechaExpedicionFactura=01-01-2024&TipoFactura=F1&CuotaTotal=12.35&ImporteTotal=123.45&Huella=3C464DAF61ACB827C65FDA19F352A4E3BDC2C640E9E9FC4CC058073F38F12F60&FechaHoraHusoGenRegistro=2024-01-01T19:20:35+01:00
```

| | |
|---|---|
| Longitud | **263** caracteres |
| Huella | `F7B94CFD8924EDFF273501B01EE5153E4CE8F259766F88CF6ACB8935802A2B97` |

### 6.3 — anulación del registro anterior

```
IDEmisorFacturaAnulada=89890001K&NumSerieFacturaAnulada=12345679/G34&FechaExpedicionFacturaAnulada=01-01-2024&Huella=F7B94CFD8924EDFF273501B01EE5153E4CE8F259766F88CF6ACB8935802A2B97&FechaHoraHusoGenRegistro=2024-01-01T19:20:40+01:00
```

| | |
|---|---|
| Longitud | **232** caracteres |
| Huella | `177547C0D57AC74748561D054A9CEC14B4C4EA23D1BEFD6F2E69E3A388F90C68` |

Las longitudes se fijan en la batería de pruebas junto a las huellas. Una huella
distinta te dice *que* estás mal; una longitud distinta te dice *dónde*.

---

## Errores

| Excepción | Cuándo se lanza |
|---|---|
| `ErrorDeHuella` (hereda de `ValueError`) | El número de valores no coincide con el de campos, o un valor no se puede normalizar |
| `ErrorDeEncadenamiento` (hereda de `ErrorDeHuella`) | Se encadena un registro a una huella que no es la anterior |

Las dos heredan de `ValueError`, así que un `except ValueError` que ya tuvieras
en tu código sigue funcionando.
