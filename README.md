# Evaluación de Hardware y Red

Esta es una aplicación web que evalúa automáticamente los componentes de hardware de un equipo y la velocidad de la red, exportando los resultados en formato Excel.

## Características

- **Evaluación Automática del Equipo:**
  - Sistema Operativo
  - Arquitectura (32-bit o 64-bit)
  - Procesador
  - Memoria RAM
  - Espacio en Disco
  - Estado del equipo (APROBADO/DESAPROBADO)

- **Evaluación de Red:**
  - Velocidad de descarga (Mbps)
  - Velocidad de carga (Mbps)
  - Latencia
  - Estado de internet (APROBADO/DESAPROBADO)

- **Exportación a Excel:**
  - Genera archivos Excel con formato profesional
  - Incluye fecha y hora de evaluación
  - Nombre del usuario evaluado

## Criterios de Evaluación

### Estado del Equipo
- **APROBADO:** Windows 10 o Windows 11
- **DESAPROBADO:** Otros sistemas operativos
- **Nota:** La evaluación de RAM y disco requiere APIs del sistema que no están disponibles en navegadores web

### Estado de Internet
- **APROBADO:** Descarga ≥ 25 Mbps Y Carga ≥ 10 Mbps
- **DESAPROBADO:** Descarga < 25 Mbps O Carga < 10 Mbps

## Instalación y Uso

### Requisitos
- **Cualquier navegador web moderno** (Chrome, Firefox, Safari, Edge, Opera, Brave)
- **Conexión a internet** para cargar las librerías externas
- **No requiere instalación** ni permisos especiales del sistema

### Compatibilidad Universal
✅ **Sistemas Operativos:**
- Windows (7, 8, 8.1, 10, 11, Server)
- macOS (Todas las versiones)
- Linux (Ubuntu, Fedora, CentOS, Debian, etc.)
- Android (Todas las versiones)
- iOS (Todas las versiones)
- Chrome OS
- BSD (FreeBSD, OpenBSD, NetBSD)
- Solaris

✅ **Arquitecturas:**
- x86 (32-bit)
- x64 (64-bit)
- ARM
- ARM64

✅ **Navegadores:**
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Opera 47+
- Brave (cualquier versión)

### Pasos para usar
1. **Probar compatibilidad** (opcional): Abrir `test_compatibility.html` para verificar que todo funcione
2. **Abrir la aplicación**: Abrir el archivo `index.html` en cualquier navegador web
3. **Ingresar nombre**: Escribir el nombre del usuario
4. **Iniciar evaluación**: Hacer clic en "Iniciar Evaluación"
5. **Esperar resultados**: La evaluación se ejecuta automáticamente
6. **Revisar resultados**: Ver la información del equipo y la red
7. **Exportar a Excel**: Hacer clic en "Exportar a Excel" para descargar el reporte

### Verificar Compatibilidad
Antes de usar la aplicación principal, puedes verificar que tu equipo sea compatible:
1. Abrir `test_compatibility.html` en tu navegador
2. Revisar que todas las APIs necesarias estén disponibles
3. Si hay advertencias, la aplicación seguirá funcionando con funcionalidad limitada

### Archivos del Proyecto
- `index.html` - Página principal de la aplicación
- `styles.css` - Estilos y diseño de la interfaz
- `script.js` - Lógica de evaluación y exportación
- `test_compatibility.html` - Página de prueba de compatibilidad
- `README.md` - Este archivo de documentación

## Limitaciones Técnicas

### Navegador Web
- **Hardware:** La información detallada del hardware (procesador específico, RAM exacta, disco) no está disponible en navegadores web por razones de seguridad
- **Red:** Las pruebas de velocidad reales requieren servicios externos como Speedtest.net

### Alternativas para Información Real
Para obtener información real del hardware, se recomienda:
- Usar aplicaciones nativas del sistema operativo
- Utilizar herramientas de línea de comandos (Windows: `systeminfo`, Linux: `lshw`, macOS: `system_profiler`)
- Integrar con APIs del sistema operativo (requiere desarrollo nativo)

## Personalización

La aplicación puede ser personalizada modificando:
- Criterios de evaluación en `script.js`
- Estilos visuales en `styles.css`
- Formato de exportación en la función `exportToExcel()`

## Tecnologías Utilizadas

- **HTML5** - Estructura de la página
- **CSS3** - Estilos y diseño responsivo
- **JavaScript ES6+** - Lógica de la aplicación
- **SheetJS** - Librería para exportación a Excel
- **APIs del Navegador** - Detección de sistema operativo y plataforma

## Soporte

Esta aplicación está diseñada para funcionar en cualquier equipo con un navegador web moderno. Los resultados de hardware son simulados para demostración, pero la funcionalidad de exportación a Excel es completamente funcional.

## Licencia

Este proyecto es de código abierto y puede ser utilizado, modificado y distribuido libremente.
