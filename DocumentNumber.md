# Número de documento

> [!NOTE]
> El número de documento siempre se retornará en mayúscula.

## Validate

Esta función permite validar si un número de documento es válido.

> [!NOTE]
> Puedes validar números de documento tanto antiguos de esos que comienzan con una A o B y tienen 10 dígitos totales, los no tan antiguos que eran solo números y además valida los nuevos que pueden contener letras en los primeros 3 dígitos y tienen 9 dígitos totales.

### Estructura

```typescript
jtCedula.documentNumber.validate(serial: string): boolean
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| serial | `String` | Obligatorio |  | Número de documento a validar. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.documentNumber.validate('123456789'); // Ejemplo de respuesta: true
jtCedula.documentNumber.validate('123.456.789'); // Ejemplo de respuesta: true
jtCedula.documentNumber.validate('A123.456.789'); // Ejemplo de respuesta: true
jtCedula.documentNumber.validate('1B3456789'); // Ejemplo de respuesta: true
jtCedula.documentNumber.validate('ABC456789'); // Ejemplo de respuesta: true
jtCedula.documentNumber.validate('12345678'); // Ejemplo de respuesta: false
jtCedula.documentNumber.validate('1234567890'); // Ejemplo de respuesta: false
jtCedula.documentNumber.validate('123JTINC9'); // Ejemplo de respuesta: false
```

## Format

Esta función permite formatear un número de documento.

### Estructura

```typescript
jtCedula.documentNumber.format(serial: string): string
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| serial | `String` | Obligatorio |  | Número de documento a formatear. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.documentNumber.format('123456789'); // Ejemplo de respuesta: '123.456.789'
jtCedula.documentNumber.format('123.456.789'); // Ejemplo de respuesta: '123.456.789'
jtCedula.documentNumber.format('A123456789'); // Ejemplo de respuesta: 'A123.456.789'
jtCedula.documentNumber.format('1B3456789'); // Ejemplo de respuesta: '1B3.456.789'
jtCedula.documentNumber.format('ABC456789'); // Ejemplo de respuesta: 'ABC.456.789'
```

## Unformat

Esta función permite desformatear un número de documento.

### Estructura

```typescript
jtCedula.documentNumber.unformat(serial: string): string
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| serial | `String` | Obligatorio |  | Número de documento a desformatear. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.documentNumber.unformat('123456789'); // Ejemplo de respuesta: '123456789'
jtCedula.documentNumber.unformat('123.456.789'); // Ejemplo de respuesta: '123456789'
jtCedula.documentNumber.unformat('A123.456.789'); // Ejemplo de respuesta: 'A123456789'
jtCedula.documentNumber.unformat('1B3.456.789'); // Ejemplo de respuesta: '1B3456789'
jtCedula.documentNumber.unformat('ABC.456.789'); // Ejemplo de respuesta: 'ABC456789'
```

## Generate

Esta función permite generar un o más números de documento aleatorios válidos.

### Estructura

```typescript
jtCedula.documentNumber.generate(quantity: number = 1, options: { onlyOld?: boolean, onlyNew?: boolean } = { onlyOld: false, onlyNew: false }): string[]
```

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---|:---:|:---:|:---:|:---|
| quantity | `Number` | Opcional | `1` | Cantidad de números de documento a generar. |
| options.onlyOld | `Boolean` | Opcional | `false` | Si es `true`, generará solo números de documento antiguos. |
| options.onlyNew | `Boolean` | Opcional | `false` | Si es `true`, generará solo números de documento nuevos. |

### Ejemplos de uso

```typescript
import jtCedula from '@javiert.dev/cedula';

jtCedula.documentNumber.generate(1); // Ejemplo de respuesta: ["A480.895.625"]
jtCedula.documentNumber.generate(5); // Ejemplo de respuesta: ["A118.313.469", "306.981.435", "A939.326.679", "E62.584.109", "D23.953.836"]
jtCedula.documentNumber.generate(3, { onlyOld: true }); // Ejemplo de respuesta: ["A043.763.910", "B625.459.659", "A550.159.517"]
jtCedula.documentNumber.generate(2, { onlyNew: true }); // Ejemplo de respuesta: ["B3B.198.703", "06C.062.064"]
```
