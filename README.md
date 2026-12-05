# Cuenta Clara

**Gestión de ventas e inventario para pequeños negocios en Venezuela.**

Cuenta Clara es una aplicación móvil desarrollada con Flutter que busca facilitar la administración diaria de bodegas, tiendas y otros emprendimientos. Su objetivo es ofrecer herramientas accesibles, en español y adaptadas al contexto venezolano, donde es habitual trabajar con bolívares (VES) y dólares estadounidenses (USD).

> English summary: Cuenta Clara is a mobile business-management project for Venezuelan small businesses. It aims to make inventory, sales, reporting and dual-currency operations more accessible. The project is under active development; adoption and production-readiness metrics have not been independently established.

## Funcionalidades presentes en el código

- Gestión de productos, existencias y variantes; escaneo de códigos de barras.
- Registro de ventas, cobro e historial de transacciones.
- Conversión USD/VES mediante la tasa oficial BCV obtenida de un proveedor externo, con caché local de la última tasa conocida.
- Panel de inicio y reportes de ventas por período.
- Catálogo compartible y opciones de configuración de impresoras de tickets.
- Gestión de negocios, invitaciones y roles de propietario y empleado.
- Autenticación mediante Firebase, con correo/contraseña y Google.

La presencia de estos módulos no implica que todos sus flujos hayan sido validados en producción.

## Estado y objetivos

El proyecto está en desarrollo. El enfoque es mejorar la confiabilidad de los cálculos monetarios, el aislamiento de datos entre negocios, la experiencia móvil y la cobertura de pruebas.

Se contempla un modelo freemium; las compras y suscripciones requieren configuración adicional en las tiendas correspondientes. Las funcionalidades incompletas no deben considerarse disponibles en producción.

## Tecnologías

| Componente | Tecnología |
| --- | --- |
| Aplicación móvil | Flutter / Dart |
| Estado y navegación | Riverpod / GoRouter |
| Autenticación y datos | Firebase Authentication / Cloud Firestore |
| Servicios adicionales | Firebase Storage, Cloud Messaging y API externa de tasa BCV |

El repositorio incluye proyectos Android e iOS. Cada plataforma requiere su configuración y validación correspondientes.

## Desarrollo local

Requisitos: Flutter 3.29 o compatible con Dart 3.7.2 o superior, Git y un proyecto Firebase de desarrollo.

```bash
git clone https://github.com/mitzumitzukyh-code/cuentas-claras.git
cd cuentas-claras
flutter pub get
```

Configura tu propio proyecto Firebase siguiendo [README_SETUP.md](README_SETUP.md). Habilita correo electrónico/contraseña y Google en Firebase Authentication según los flujos actuales. Revisa la configuración de plataformas, Firestore, Storage y reglas de acceso antes de ejecutar con datos reales; la guía de configuración puede contener referencias a métodos de autenticación anteriores.

```bash
flutter run
```

No utilices credenciales ni datos de clientes reales en entornos de prueba. No publiques secretos de servicios ni claves privadas.

## Calidad y pruebas

```bash
flutter analyze
flutter test
```

El repositorio contiene pruebas de formato y conversión monetaria, además de una carpeta de pruebas de reglas de seguridad (`test_rules/`). Prioridades: ampliar cobertura de ventas, permisos, aislamiento de negocios, cálculos monetarios y regresiones.

## Contribuir

Las contribuciones, sugerencias y reportes de errores son bienvenidos. Abre un [issue](https://github.com/mitzumitzukyh-code/cuentas-claras/issues) describiendo el problema, los pasos para reproducirlo y el resultado esperado. Para cambios de código, crea una rama, realiza cambios pequeños y comprobables y presenta un pull request con sus pruebas.

No publiques información financiera, datos personales ni credenciales en issues o pull requests.

## Licencia

El código original del proyecto se propone bajo la [licencia MIT](LICENSE). Los componentes y recursos de terceros conservan sus respectivas licencias; la licencia no concede derechos sobre marcas de terceros.

## Autor

José Soto — desarrollador independiente en Venezuela.
