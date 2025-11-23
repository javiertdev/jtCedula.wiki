# Documentación de jtCedula

¿Estás confundido o cansado de estar creando funciones para validar el RUN/RUT o el número de documento?

**jtCedula** es tu respuesta.

Aquí te presento una librería simple y ligera que te ayudará a validar el RUN/RUT o número de documento de una manera rápida y eficiente. Con solo unas pocas líneas de código, podrás asegurarte de que los datos ingresados sean válidos y estén en el formato correcto. Además, incluye algunas funciones útiles para generar RUN/RUT aleatorios válidos, calcular la edad de una persona a partir de su RUN/RUT, para probar tu aplicación o simplemente para jugar un poco.

> [!NOTE]
> Este proyecto no está afiliado a ninguna entidad gubernamental ni tiene relación con el gobierno de Chile. Es una herramienta independiente creada para facilitar la validación de documentos en aplicaciones web.

## ¿Qué es el RUN/RUT?

Por si no lo sabías, el RUN (Rol Único Nacional) es un número de identificación único asignado a cada ciudadano chileno. Es utilizado para diversos fines, como la identificación en trámites gubernamentales, bancarios y comerciales. El RUN se compone de un número seguido de un dígito verificador, que puede ser un número o la letra "K".
Y el RUT (Rol Único Tributario) es un número de identificación fiscal utilizado en Chile para identificar a las personas y empresas en sus obligaciones tributarias. Y es el mismo número que el RUN, pero se utiliza en un contexto diferente.

[![Instalación](https://s6.imgcdn.dev/YKWkLq.png)](https://github.com/javiertdev/cedula/wiki)
¡Esto es realmente rápido y sencillo! Solo necesitas un gestor de paquetes como npm, yarn o pnpm. Si ya tienes uno instalado, simplemente ejecuta uno de los siguientes comandos en la raíz de tu proyecto:

```bash
npm install @javiert.dev/cedula
```

```bash
yarn add @javiert.dev/cedula
```

```bash
pnpm add @javiert.dev/cedula
```

> [!TIP]
> Este proyecto está hecho con [Typescript](https://www.typescriptlang.org) e incluye las interfaces y el tipado de las funciones.

¡Y listo! ¡Ya tienes jtCedula instalado y listo para usar!

> [!TIP]
> ¡[jtSnippets](https://marketplace.visualstudio.com/items?itemName=javiertdev.jt-snippets) es compatible con este proyecto!
> [![jtSnippets](https://s6.imgcdn.dev/YKWY7d.png)](https://marketplace.visualstudio.com/items?itemName=javiertdev.jt-snippets)


## Funciones

Aquí tienes una lista de las funciones disponibles en la librería:

- [jtCedula.run.validate](https://github.com/javiertdev/cedula/wiki/Run#validate): Valida si un RUN/RUT es válido.
- [jtCedula.run.dv](https://github.com/javiertdev/cedula/wiki/Run#dv): Calcula el dígito verificador de un RUN/RUT.
- [jtCedula.run.format](https://github.com/javiertdev/cedula/wiki/Run#format): Formatea un RUN/RUT a un formato legible (Con puntos y guion).
- [jtCedula.run.unformat](https://github.com/javiertdev/cedula/wiki/Run#unformat): Limpia el formato de un RUN/RUT.
- [jtCedula.run.generate](https://github.com/javiertdev/cedula/wiki/Run#generate): Genera un o más RUN/RUT aleatorios válidos.
- [jtCedula.run.getAge](https://github.com/javiertdev/cedula/wiki/Run#getAge): Obtiene la edad aproximada de una persona a partir de su RUN/RUT.
- [jtCedula.documentNumber.validate](https://github.com/javiertdev/cedula/wiki/DocumentNumber#validate): Valida si un número de documento es válido.
- [jtCedula.documentNumber.format](https://github.com/javiertdev/cedula/wiki/DocumentNumber#format): Formatea un número de documento a un formato legible.
- [jtCedula.documentNumber.unformat](https://github.com/javiertdev/cedula/wiki/DocumentNumber#unformat): Limpia el formato de un número de documento.
- [jtCedula.documentNumber.generate](https://github.com/javiertdev/cedula/wiki/DocumentNumber#generate): Genera un o más números de documento aleatorios válidos.

## Estructura del proyecto

El proyecto está estructurado de la siguiente manera:

```mermaid
flowchart LR
    A[jtCedula] --> B[run]
    A --> C[documentNumber]
    B --> D[validate]
    B --> E[dv]
    B --> F[format]
    B --> G[unformat]
    B --> H[generate]
    B --> I[getAge]
    C --> J[validate]
    C --> K[format]
    C --> L[unformat]
    C --> M[generate]
```
