# Auditoría de seguridad en Android mediante ADB

## Investigación de sysDLL en un dispositivo OPPO

### 1. Descripción del proyecto

Este proyecto documenta una investigación de seguridad realizada sobre un dispositivo Android mediante Android Debug Bridge (ADB).

La investigación comenzó después de detectar problemas para recibir códigos de verificación SMS de una aplicación financiera.

Durante la revisión se identificó una aplicación denominada sysDLL, cuya función y procedencia inicialmente eran desconocidas.

El objetivo fue analizar sus características sin modificar ni eliminar componentes del sistema.

### 2. Entorno de trabajo

| Componente | Descripción |
|---|---|
| Sistema anfitrión | Ubuntu Linux |
| Dispositivo | OPPO Reno12 F 5G |
| Modelo | CPH2637 |
| Sistema operativo | Android 16 |
| Herramienta | Android Debug Bridge (ADB) |
| Conexión | USB con depuración autorizada |

### 3. Objetivos

- Identificar aplicaciones instaladas.
- Revisar aplicaciones del sistema.
- Investigar la aplicación sysDLL.
- Analizar permisos relacionados con telefonía y SMS.
- Consultar servicios de filtrado de llamadas.
- Verificar el estado de ejecución de la aplicación.
- Documentar los hallazgos sin modificar el dispositivo.

### 4. Metodología

La investigación se realizó mediante comandos ADB de consulta.

#### 4.1 Verificación de conexión

```bash
adb devices
```

Se confirmó que el dispositivo estaba conectado y autorizado.

#### 4.2 Identificación del dispositivo

```bash
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
```

Resultados:

- Modelo: CPH2637.
- Android: versión 16.

#### 4.3 Enumeración de aplicaciones

```bash
adb shell pm list packages -3
adb shell pm list packages -s
```

Se revisaron aplicaciones de terceros y componentes del sistema.

#### 4.4 Identificación de servicios de llamadas

```bash
adb shell cmd package query-services --brief -a android.telecom.CallScreeningService
```

Se identificaron cuatro servicios de filtrado de llamadas:

- co.sitic.pp
- com.google.android.dialer
- com.speedymovil.wire
- com.truecaller

#### 4.5 Identificación de sysDLL

Se identificó que la aplicación sysDLL corresponde al paquete:

```text
co.sitic.pp
```

Su ubicación fue consultada mediante:

```bash
adb shell pm path co.sitic.pp
```

Resultado:

```text
/my_carrier/priv-app/co.sitic.pp_v006130/co.sitic.pp_v006130.apk
```

La ubicación corresponde a un directorio de aplicaciones privilegiadas asociado al operador.

### 5. Análisis de permisos

Se consultaron los permisos de la aplicación:

```bash
adb shell dumpsys package co.sitic.pp
```

Entre los permisos concedidos se identificaron:

| Permiso | Estado |
|---|---|
| RECEIVE_SMS | Concedido |
| READ_PHONE_STATE | Concedido |
| RECEIVE_BOOT_COMPLETED | Concedido |

La existencia de estos permisos no demuestra comportamiento malicioso.

### 6. Estado de ejecución

Se consultó el proceso mediante:

```bash
adb shell pidof co.sitic.pp
```

Se obtuvo un identificador de proceso, confirmando que la aplicación tenía un proceso activo durante la consulta.

### 7. Hallazgos principales

1. Se identificó sysDLL como co.sitic.pp.
2. La aplicación está ubicada en una partición asociada al operador.
3. Tiene permisos relacionados con SMS y telefonía.
4. Se confirmó que tenía un proceso activo durante la investigación.
5. El dispositivo recibía correctamente mensajes SMS normales.
6. No se encontraron pruebas suficientes para atribuir el problema de los códigos de verificación a sysDLL.

### 8. Conclusiones

La investigación permitió identificar una aplicación inicialmente desconocida mediante técnicas básicas de auditoría Android.

Los resultados muestran que sysDLL forma parte del software asociado al operador y dispone de permisos relacionados con telefonía.

Sin embargo, no se demostró que realizara actividades maliciosas ni que interfiriera con la recepción de códigos de verificación.

Por precaución, no se modificó ni desinstaló la aplicación.

### 9. Recomendaciones

- Revisar periódicamente las aplicaciones instaladas.
- Mantener Android actualizado.
- Evitar eliminar componentes del sistema sin conocer su función.
- Utilizar ADB únicamente en dispositivos propios o autorizados.
- Desactivar la depuración USB al finalizar las pruebas.
- Proteger los datos personales antes de publicar evidencias.

### 10. Alcance y limitaciones

Este trabajo corresponde a una revisión técnica de seguridad.

No constituye un análisis forense completo ni una certificación de ausencia de malware.

Las pruebas se realizaron mediante consultas ADB sin acceso root.

### 11. Privacidad

Se omitieron deliberadamente:

- IMEI.
- Número de serie.
- Número telefónico.
- Información financiera.
- Códigos de autenticación.
- Identificadores personales del dispositivo.

---

**Proyecto educativo de ciberseguridad realizado sobre un dispositivo propio.**
