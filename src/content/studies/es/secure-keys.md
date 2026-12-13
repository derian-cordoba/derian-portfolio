---
locale: es
studyId: secure-keys
kind: project
order: 5
title: 'Secure Keys: secretos en tiempo de compilación para iOS'
description: Una herramienta de Ruby que cifra claves de API dentro de una aplicación de iOS en cada compilación de Xcode, leyéndolas de Keychain en local o de variables de entorno en CI, para que nunca estén en el repositorio.
organization: Proyecto independiente de código abierto
role: Autor del proyecto
period: Desarrollo de código abierto
tags: [Ruby, Swift, Xcode, CI/CD]
result: '0'
resultLabel: nombres de secretos, valores en texto plano o claves AES completas encontrados por la prueba de fugas sobre el binario sin símbolos
visual: secure-keys
repository: https://github.com/derian-cordoba/secure-keys
---

## El problema

Una aplicación de iOS suele necesitar claves del lado del cliente: analítica, mapas, claves públicas de API. Guardarlas en el repositorio las expone a cualquiera con acceso al código, y configurarlas a mano en cada equipo y en cada ejecutor de CI es difícil de reproducir.

Secure Keys saca esos valores del repositorio y los lleva a la compilación. La versión 1 generaba un XCFramework. Al reforzarlo, medí lo que un framework compilado ocultaba en realidad: los nombres de las claves se leían con `strings` y la clave AES estaba junto al texto cifrado. La versión 2 reemplaza ese enfoque.

## Cómo funciona

`secure-keys source install --target MyApp` añade una fase Run Script que se ejecuta primero en cada compilación. Lee la lista de nombres y sus valores desde macOS Keychain en local, o desde variables de entorno en CI. Después escribe un archivo Swift ignorado por git que se compila directamente en el destino de la aplicación; no hay framework que enlazar ni nada que importar.

Cada secreto se cifra con su propia clave AES-256-GCM. La clave se guarda como dos partes XOR aleatorias en extremos opuestos del archivo generado, y los secretos son propiedades estáticas de un enum sin casos, porque los nombres de los casos de un enum siguen siendo legibles en un binario sin símbolos. Una función basada en `KeyPath`, `key(for: \.apiKey)`, convierte un nombre mal escrito en un error de compilación.

Un modo redactado opcional envuelve cada secreto en un tipo que se imprime como `<redacted>`. Con `--strict`, imprimir, interpolar o registrar un secreto hace fallar la compilación mediante sobrecargas obsoletas y `-Werror DeprecatedDeclaration`. Un comando de lint señala secretos pasados a llamadas de `print` o `Logger`, y los entornos con nombre asocian cada configuración de compilación de Xcode a un conjunto de secretos distinto. Se distribuye por RubyGems y Homebrew.

## Prueba el flujo de generación

En macOS con Ruby 3.3 o posterior y Xcode instalado, este ejemplo genera el código Swift sin un proyecto de Xcode. Usa un origen de API ilustrativo y un valor de demostración, así que no requiere credenciales reales ni escribe en Keychain.

```sh
gem install secure-keys
SECURE_KEYS_IDENTIFIER=apiOrigin,analyticsKey \
APIORIGIN=https://example.invalid ANALYTICSKEY=demo-analytics-key \
secure-keys source --ci --output SecureKeys.swift
```

Compila el archivo generado junto con tu código y lee los valores:

```swift
let apiOrigin = SecureKeys.apiOrigin
let analyticsKey = key(for: \.analyticsKey) // Swift 6.1+
```

En una aplicación, `secure-keys source install --target MyApp` ejecuta la misma generación en cada compilación. Es un ejemplo de uso basado en la [documentación fijada a la versión 2.0.1](https://github.com/derian-cordoba/secure-keys/blob/80413bac07070ef096305d2df519f272b4afcbd5/README.md), comprobado con la herramienta publicada, no una transcripción de compilación capturada. El portafolio no ejecuta comandos de Ruby ni de Swift.

## Decisiones y límites

**Medir antes de confiar.** El rediseño partió de inspeccionar el resultado compilado en lugar de suponer que el cifrado bastaba. Una prueba de fugas compila el archivo generado con `swiftc -O`, elimina los símbolos del binario y falla si aparece un nombre, un valor en texto plano o una clave completa.

**Generar en cada compilación, no en cada versión.** Una fase Run Script mantiene el archivo generado fuera de git y da claves nuevas a cada compilación. El modo XCFramework sigue funcionando en la versión 2.0 con un aviso de obsolescencia, para que quien ya lo usa migre a su ritmo.

**Convertir las fugas en un problema del compilador.** La mayoría de las fugas reales vienen de un `print` de depuración o de una línea de registro. Los modos redactado y estricto llevan esa comprobación al sistema de tipos en lugar de depender de la revisión de código.

**Hacer explícito el camino seguro.** Las claves marcadas como `server_only` y los valores que parecen credenciales de producción se rechazan salvo que el usuario lo permita expresamente.

## Alcance de seguridad

Los valores cifrados incluidos en una aplicación cliente siguen siendo recuperables por un atacante con la capacidad suficiente, por ejemplo interceptando el descifrado en tiempo de ejecución en un dispositivo con jailbreak. Secure Keys encarece la extracción estática; no convierte una aplicación de iOS en una bóveda segura ni sustituye la gestión de secretos en el servidor.

Las claves que deben permanecer confidenciales, como credenciales de pago o de administración, pertenecen a un backend de confianza. El valor del proyecto es mantener los secretos fuera del repositorio, automatizar la compilación y hacer visibles las fugas accidentales, teniendo presente ese límite del cliente.

## Evidencia

El repositorio público en la [versión 2.0.1](https://github.com/derian-cordoba/secure-keys/tree/80413bac07070ef096305d2df519f272b4afcbd5) documenta la instalación, la generación en la fase de compilación, el modo redactado y la gestión de entornos, e incluye la [prueba de fugas sobre el binario](https://github.com/derian-cordoba/secure-keys/blob/80413bac07070ef096305d2df519f272b4afcbd5/spec/generation/binary_leak_spec.rb). Una [guía interactiva](https://derian-cordoba.github.io/secure-keys/) recorre el archivo generado. Aquí no se afirma adopción en producción ni certificación de seguridad.
