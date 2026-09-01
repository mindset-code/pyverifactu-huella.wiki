> 🇬🇧 **English first · 🇪🇸 Español más abajo**

# Design decisions

Every decision here has a cost. This page states the cost as well as the reason,
so that you can disagree with the trade-off knowingly rather than discover it
later.

---

## 1. Zero dependencies

`hashlib` is in the standard library. Nothing else is needed, so nothing else is
required.

**Why it matters here specifically.** This code is going to be dropped into an
existing invoicing system that already has its own ORM, its own XML stack and
its own opinions about versions. A library that computes a hash has no business
constraining any of that.

**The cost.** No dataclass validation helpers, no `pydantic` models, no
date-parsing conveniences. You pass strings, and you are responsible for their
format.

---

## 2. The input string is public API

`cadena_de_entrada()` is exported, documented and pinned in the tests. The
obvious alternative — a single `huella_alta(**fields)` that hides the string —
would be a smaller API.

**Why.** When your hash does not match the AEAT's, a function that only returns
the hash gives you no way to find out why. Being able to print the string, and
diff it against the official vector, turns an afternoon of guessing into a
five-second comparison. The library's own tests do exactly this: they assert the
strings *and* their lengths, not just the hashes.

**The cost.** A larger public surface that must stay stable.

---

## 3. Nothing is omitted from the string, ever

An empty `Huella` still emits `Huella=`. It would be tempting to skip empty
fields — the resulting string is shorter and looks tidier.

**Why not.** Because the AEAT's first official vector is precisely a record with
an empty previous hash, and it is 199 characters, which only works if the empty
field is written out. Tidiness that changes the hash is not tidiness.

---

## 4. `NIF` appears twice in `CAMPOS_EVENTO`

It reads like a duplication error. It is in the specification, where the first
`NIF` is the informatic system's and the second is that of the party obliged to
issue the invoice.

**The decision.** Reproduce the spec, and leave a comment in the source saying
why, so that the next person to read it does not "fix" it. A deduplicated field
list produces a hash the AEAT will not recognise.

---

## 5. Errors are `ValueError` subclasses

`ErrorDeHuella` inherits from `ValueError`; `ErrorDeEncadenamiento` inherits from
`ErrorDeHuella`.

**Why.** A library that invents a parallel exception hierarchy forces every
caller to import it. Inheriting from `ValueError` means an existing
`except ValueError` around your invoice-building code keeps catching what it
should, and callers who want the detail can still catch the specific class.

---

## 6. Chaining refuses rather than warns

`Encadenador` raises `ErrorDeEncadenamiento` if you chain a record onto anything
other than the immediately preceding hash.

**Why.** The point of the chain is that a gap is detectable. A library that
accepted a broken link and logged a warning would be producing a chain whose
whole value — that it cannot be silently altered — has been removed. The failure
mode of a hash chain must be loud.

---

## 7. It stops at the hash, and says so

No XML, no signature, no submission to the AEAT, no storage.

**Why.** Each of those pulls in a decision that belongs to your application: a
schema version, a certificate store, an endpoint and a retry policy, a database.
A library that did *almost* all of it would be a system, and a system requires a
*declaración responsable* from its producer under art. 13 RD 1007/2023 and art.
15 of Order HAC/1177/2024.

This library is published **without** one, deliberately, because on its own it is
a component and not a *sistema informático de facturación*. If you assemble it
into a SIF, the responsible declaration is **yours**, not ours. The full notice
is in the [README](https://github.com/mindset-code/pyverifactu-huella#legal-notice-and-disclaimer).

---
---

# 🇪🇸 Español

# Decisiones de diseño

Cada decisión de aquí tiene un coste. Esta página cuenta el coste además de la
razón, para que puedas estar en desacuerdo con el compromiso a sabiendas en
lugar de descubrirlo más tarde.

---

## 1. Cero dependencias

`hashlib` está en la biblioteca estándar. No hace falta nada más, así que no se
exige nada más.

**Por qué importa aquí en concreto.** Este código va a caer dentro de un sistema
de facturación que ya tiene su ORM, su pila de XML y sus opiniones sobre las
versiones. Una biblioteca que calcula un hash no tiene por qué condicionar nada
de eso.

**El coste.** Ni ayudas de validación, ni modelos de `pydantic`, ni comodidades
para interpretar fechas. Pasas cadenas, y su formato es responsabilidad tuya.

---

## 2. La cadena de entrada es API pública

`cadena_de_entrada()` se exporta, se documenta y se fija en las pruebas. La
alternativa evidente —un único `huella_alta(**campos)` que esconda la cadena—
sería una API más pequeña.

**Por qué.** Cuando tu huella no coincide con la de la AEAT, una función que solo
devuelve el hash no te deja averiguar por qué. Poder imprimir la cadena y
compararla con la del vector oficial convierte una tarde de conjeturas en una
comparación de cinco segundos. Las pruebas de la propia biblioteca hacen justo
eso: fijan las cadenas *y* sus longitudes, no solo las huellas.

**El coste.** Una superficie pública mayor que hay que mantener estable.

---

## 3. Nunca se omite nada de la cadena

Una `Huella` vacía sigue emitiendo `Huella=`. Sería tentador saltarse los campos
vacíos: la cadena queda más corta y más limpia.

**Por qué no.** Porque el primer vector oficial de la AEAT es precisamente un
registro con la huella anterior vacía, y mide 199 caracteres, cosa que solo
cuadra si el campo vacío se escribe. Una limpieza que cambia el hash no es
limpieza.

---

## 4. `NIF` aparece dos veces en `CAMPOS_EVENTO`

Parece un error de duplicado. Está así en la especificación: el primer `NIF` es
el del sistema informático y el segundo el del obligado a expedir la factura.

**La decisión.** Reproducir la especificación y dejar un comentario en el código
explicando por qué, para que quien lo lea después no lo «arregle». Una lista de
campos sin el duplicado produce una huella que la AEAT no va a reconocer.

---

## 5. Los errores heredan de `ValueError`

`ErrorDeHuella` hereda de `ValueError`; `ErrorDeEncadenamiento` hereda de
`ErrorDeHuella`.

**Por qué.** Una biblioteca que se inventa una jerarquía de excepciones paralela
obliga a importarla a todo el que la use. Heredando de `ValueError`, un
`except ValueError` que ya rodeara tu código de facturación sigue capturando lo
que debe, y quien quiera el detalle puede capturar la clase concreta.

---

## 6. El encadenado se niega, no avisa

`Encadenador` lanza `ErrorDeEncadenamiento` si encadenas un registro a algo que
no sea la huella inmediatamente anterior.

**Por qué.** La gracia de la cadena es que un hueco se detecta. Una biblioteca
que aceptara un eslabón roto y escribiera un aviso en el log estaría produciendo
una cadena a la que se le ha quitado justo su valor: que no se pueda alterar en
silencio. El modo de fallo de una cadena de hashes tiene que ser ruidoso.

---

## 7. Se detiene en la huella, y lo dice

Ni XML, ni firma, ni envío a la AEAT, ni almacenamiento.

**Por qué.** Cada una de esas cosas arrastra una decisión que le corresponde a tu
aplicación: una versión de esquema, un almacén de certificados, un endpoint con
su política de reintentos, una base de datos. Una biblioteca que hiciera *casi*
todo sería un sistema, y un sistema exige *declaración responsable* de su
productor conforme al art. 13 del RD 1007/2023 y al art. 15 de la Orden
HAC/1177/2024.

Esta biblioteca se publica **sin** ella, deliberadamente, porque por sí sola es
un componente y no un sistema informático de facturación. Si la integras dentro
de un SIF, la declaración responsable es **tuya**, no nuestra. El aviso completo
está en el [README](https://github.com/mindset-code/pyverifactu-huella#legal-notice-and-disclaimer).
