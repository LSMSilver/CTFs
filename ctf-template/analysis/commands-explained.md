`comando`

### ¿Qué hace?

- Descripción técnica corta y clara de qué hace el comando a nivel sistema.

### ¿Qué información intenta obtener?

- Qué tipo de datos o comportamiento estás buscando.

## ¿Por qué es relevante en este desafío?

- Conexión directa con el objetivo del CTF (hipótesis).

## ¿Qué se observó?

- Resultado concreto en este desafío (no genérico).

## Conclusión

Qué decisión tomás a partir de este comando
(seguir, descartar, pasar a dinámico, etc).



# 🧩 Ejemplo aplicado (resumido)

`file exfiltrator`

## ¿Qué hace?

- Identifica el tipo de archivo usando magic numbers.

## ¿Qué información intenta obtener?

- Arquitectura, formato, linking, símbolos.

## ¿Por qué es relevante en este desafío?

- Permite decidir si el análisis será estático o dinámico.

## ¿Qué se observó?

- ELF 64-bit, dynamically linked, stripped.

## Conclusión

- El binario no es trivial de analizar → se prioriza análisis dinámico.

# 🧩 Ejemplo para comando complejo

`strace -f -xx -e trace=sendto ./exfiltrator 2> dns.log`

## ¿Qué hace?

- Intercepta llamadas al sistema, mostrando buffers enviados por red.

## ¿Qué información intenta obtener?

- Datos enviados por el binario a nivel syscall.

## ¿Por qué es relevante en este desafío?

- Se sospecha exfiltración de datos sin output visible.

## ¿Qué se observó?

- Múltiples llamadas sendto() hacia 8.8.8.8 con payloads hexadecimales.

## Conclusión

Confirmada exfiltración por DNS → se procede a reconstrucción del mensaje.


