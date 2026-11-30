---
name: conventional-commits
description: Redacta o revisa mensajes de commits de Git según Conventional Commits 1.0.0. Úsala al proponer un mensaje, comprobar su conformidad o crear un commit solicitado con esta convención.
---

# Conventional Commits

Si el mensaje se basa en cambios locales, revisa la configuración de commitlint o la guía de contribución cuando existan. Para un commit con cambios preparados, usa `git diff --cached` como fuente del contenido. Si aún no hay cambios preparados y solo se pide una propuesta, usa el diff pertinente. Para revisar un mensaje proporcionado, evalúa su formato directamente y comprueba su significado si también tienes el diff. Distingue los requisitos del repositorio de los de la especificación.

## Formato

```text
<tipo>[(ámbito)][!]: <descripción>

[cuerpo]

[pie(s)]
```

- El encabezado requiere un tipo, dos puntos seguidos de un espacio y una descripción breve del cambio. Usa `feat` para una funcionalidad nueva y `fix` para una corrección de errores. Para otros cambios, usa un tipo adecuado según las convenciones del repositorio, como `docs`, `refactor`, `test` o `chore`. Si incluyes un ámbito, usa un sustantivo que identifique el área del código entre paréntesis.
- Separa el cuerpo y la sección de pies con una línea en blanco de la sección anterior. El cuerpo admite varios párrafos. Cada pie usa un identificador seguido de `: ` o ` #` y un valor. Usa guiones en los identificadores compuestos, salvo en `BREAKING CHANGE`. Un valor puede continuar en líneas sucesivas hasta el siguiente pie válido.
- Señala cualquier cambio incompatible, sea cual sea el tipo, con `!` inmediatamente antes de los dos puntos, un pie `BREAKING CHANGE: <descripción>`, o ambos. Si solo usas `!`, describe la incompatibilidad en el encabezado. En el pie, usa mayúsculas y acepta `BREAKING-CHANGE` como equivalente. Al validar la sintaxis base, admite variantes de mayúsculas y minúsculas en los demás elementos.
- En SemVer, un cambio incompatible implica MAJOR, `feat` implica MINOR y `fix` implica PATCH. Los otros tipos no implican por sí solos un incremento.

## Entrega

Sigue el idioma y el estilo del historial cuando sean consistentes o usa el idioma solicitado. Incluye cuerpo cuando ayude a entender la motivación y pies cuando haya referencias verificadas o detalles de incompatibilidad. Si los cambios contienen intenciones independientes, puedes proponer mensajes separados. Una solicitud de redacción o revisión se resuelve con texto. Ejecuta `git commit` únicamente si el usuario solicita crear el commit.

Al revisar, señala cada infracción concreta y ofrece una versión corregida. Si el mensaje cumple la especificación, indícalo y separa las sugerencias de estilo de los requisitos. Los límites de longitud, la lista cerrada de tipos y la exigencia de un ámbito dependen del repositorio.

```text
fix(consumo): evita contar dos veces la lectura del mes

Refs: #42
```

```text
refactor(api)!: elimina el campo watts

BREAKING CHANGE: Usa el campo kilowatts y convierte las lecturas de W a kW.
```

[Especificación oficial de Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
