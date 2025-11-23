# RUN/RUT

> [!NOTE]
> El rut retornado siempre será en minúscula (por ejemplo: `k` en vez de `K`).
> Por lo que si tu sistema requiere el dígito verificador en mayúscula, deberás convertir el resultado, puedes usar `resultado.toUpperCase()`.

## Validate

Esta función permite validar si un RUN/RUT es válido.

### Estructura

```typescript
jtCedula.run.validate(run: string): boolean
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| run | `String` | Obligatorio |  | RUN/RUT a validar. Debe ser un string que contenga solo números y el dígito verificador. |

> **Nota:** El RUN/RUT puede estar en diferentes formatos, como `12345678-9`, `12.345.678-9`, `12345678K`.

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.validate('12345678-9'); // Ejemplo de respuesta: true
jtCedula.run.validate('12345678-0'); // Ejemplo de respuesta: false
jtCedula.run.validate('12345678-K'); // Ejemplo de respuesta: false
jtCedula.run.validate('123456789'); // Ejemplo de respuesta: true
jtCedula.run.validate('123456780'); // Ejemplo de respuesta: false
jtCedula.run.validate('12345678K'); // Ejemplo de respuesta: false
jtCedula.run.validate('12.345.678-9'); // Ejemplo de respuesta: true
jtCedula.run.validate('12.345.678-0'); // Ejemplo de respuesta: false
jtCedula.run.validate('12.345.678-K'); // Ejemplo de respuesta: false
```

## DV

Esta función permite calcular el dígito verificador de un RUN/RUT.

### Estructura

```typescript
jtCedula.run.dv(run: string): string
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| run | `String` | Obligatorio |  | RUN/RUT para calcular el dígito verificador, sólo debe ser el cuerpo sin el dígito verificador. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.dv('12345678'); // Ejemplo de respuesta: '9'
jtCedula.run.dv('12.345.678'); // Ejemplo de respuesta: '9'
```

## Format

Esta función permite formatear un RUN/RUT a un formato legible (Con puntos y guion).

### Estructura

```typescript
jtCedula.run.format(run: string, zero?: boolean = false): string
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| run | `String` | Obligatorio |  | RUN/RUT a formatear. |
| zero | `Boolean` | Opcional | `false` | Si es `true`, agregará ceros a la izquierda para siempre tener la misma longitud de texto. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.format('12345678-9'); // Ejemplo de respuesta: '12.345.678-9'
jtCedula.run.format('123456780'); // Ejemplo de respuesta: '12.345.678-0'
jtCedula.run.format('12345678K'); // Ejemplo de respuesta: '12.345.678-k'

jtCedula.run.format('123456789', true); // Ejemplo de respuesta: '0.012.345.678-9'
jtCedula.run.format('12345678k', true); // Ejemplo de respuesta: '0.012.345.678-k'
```

## Unformat

Esta función permite eliminar los puntos y guion de un RUN/RUT.

### Estructura

```typescript
jtCedula.run.unformat(run: string, zero?: boolean = false): string  
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| run | `String` | Obligatorio |  | RUN/RUT a desformatear. |
| zero | `Boolean` | Opcional | `false` | Si es `true`, agregará ceros a la izquierda para siempre tener la misma longitud de texto. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.unformat('12.345.678-9'); // Ejemplo de respuesta: '123456789'
jtCedula.run.unformat('12.345.678-0'); // Ejemplo de respuesta: '123456780'
jtCedula.run.unformat('12.345.678-K'); // Ejemplo de respuesta: '12345678k'

jtCedula.run.unformat('12.345.678-9', true); // Ejemplo de respuesta: '00123456789'
jtCedula.run.unformat('12.345.678-0', true); // Ejemplo de respuesta: '00123456780'
jtCedula.run.unformat('12.345.678-k', true); // Ejemplo de respuesta: '0012345678k'
```

## Generate

Esta función permite generar un o más RUN/RUT aleatorios válidos. Y además puedes indicar un mínimo y máximo de números para generar RUN/RUT dentro de ese rango.

### Estructura

```typescript
jtCedula.run.generate(quantity: number = 1, range?: { min: number, max: number } = { min: 1, max: 27 }): string[]
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| quantity | `Number` | Opcional | `1` | Cantidad de RUN/RUT a generar. |
| range.min | `Number` | Opcional | `1` | Valor mínimo del rango para generar RUN/RUT. |
| range.max | `Number` | Opcional | `27` | Valor máximo del rango para generar RUN/RUT. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.generate(); // Ejemplo de respuesta: ['12345678-9']
jtCedula.run.generate(5); // Ejemplo de respuesta: ["12.057.921-5", "1.754.315-6", "3.663.710-2", "3.496.763-6", "21.365.259-1"]

jtCedula.run.generate(5, { min: 10, max: 11 }); // Ejemplo de respuesta: ["12.048.099-5", "12.066.305-4", "11.169.776-0", "11.335.153-5", "10.276.254-1"]
```

## getAge

Esta función permite obtener la edad aproximada de una persona a partir de su RUN/RUT.

> [!NOTE]
> Esta función está basada en el cálculo matemático de [Fabian Villena](https://villena.cl/blog/obtener-la-edad-de-un-individuo-desde-su-rut).

La edad aproximada se calcula en base al número correlativo del RUN/RUT, que puede variar según la fecha de registro de la persona. Por lo tanto, la edad obtenida es una estimación y no debe considerarse exacta.

> [!IMPORTANT]
>
> * No se recomienda utilizar esta función para fines legales o administrativos.
> * No funcionará con RUN/RUT de personas extranjeras nacionalizadas.

### Estructura

```typescript
jtCedula.run.getAge(run: string): number
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| run | `String` | Obligatorio |  | RUN/RUT a partir del cual se desea obtener la edad. Puede ser con o sin puntos y guion. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.run.getAge('12345678-9'); // Ejemplo de respuesta: 26
jtCedula.run.getAge('12.345.678-9'); // Ejemplo de respuesta: 26
jtCedula.run.getAge('123456789'); // Ejemplo de respuesta: 26
```
