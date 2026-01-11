
# AR CONTROL INTELIGENTE

Sistema de control y gestión inteligente para negocios. Esta aplicación está diseñada para centralizar las operaciones clave, desde ventas y inventario hasta la gestión de contactos y finanzas, adaptándose a una amplia variedad de giros comerciales.

## Funcionalidades Principales

### 1. Centro de Operaciones (Dashboard)
- **Visión General Instantánea**: Al iniciar sesión, obtén un panorama claro del estado de tu negocio con KPIs (Indicadores Clave de Rendimiento) como ventas del día, pagos pendientes y niveles de inventario crítico.

### 2. Punto de Venta (POS) Avanzado
- **Sistema de Ventas Versátil**: Registra ventas de productos, servicios o manufactura de forma rápida y eficiente.
- **Gestión de Turnos y Caja**: Habilita la apertura y cierre de caja para un control total del efectivo, arqueos precisos y reportes por turno.
- **Múltiples Métodos de Pago**: Acepta pagos en efectivo (con cálculo de cambio), tarjeta, transferencia, divisa extranjera y otros métodos personalizables.
- **Cotizaciones Profesionales**: Genera cotizaciones formales y conviértelas en ventas con un solo clic.
- **Ventas a Crédito**: Otorga crédito a tus clientes de confianza y gestiona los saldos pendientes de forma automática.
- **Tickets y Recibos Flexibles**: Imprime comprobantes en formato de ticket (80mm y 58mm) o genera recibos PDF de tamaño carta, adaptándose a cualquier tipo de impresora.

### 3. Gestión de Inventario
- **Control Total**: Administra productos, servicios o artículos de manufactura. Define precios, costos, y gestiona el stock.
- **Alertas de Stock Bajo**: Recibe notificaciones visuales cuando un producto alcanza su nivel mínimo de existencias.
- **Catálogo Digital**: Genera catálogos de productos en PDF con un diseño profesional (en formato de lista o cuadrícula) para compartir con tus clientes.

### 4. Contactos 360°
- **Gestión Unificada**: Administra clientes, proveedores y empleados en un solo lugar.
- **Historial Completo**: Consulta el historial de transacciones de cada cliente o proveedor.
- **Gestor de Credenciales Seguro**: Guarda de forma segura las contraseñas y datos de acceso de los equipos de tus clientes (DVRs, routers, etc.), una función esencial para negocios de soporte técnico.

### 5. Finanzas y Pagos
- **Registro de Gastos**: Lleva un control detallado de todas las salidas de dinero (renta, servicios, insumos, etc.) para una contabilidad precisa.
- **Gestión de Pagos**: Registra abonos de clientes, pagos a proveedores y pagos de nómina o adelantos a empleados.

### 6. Reportes Inteligentes
- **Centro de Reportes**: Un hub centralizado para visualizar la información clave de tu negocio.
- **Reportes de Ventas Detallados**: Filtra ventas por período, cliente, método de pago o tipo de ítem.
- **Análisis de Saldos**: Consulta reportes de cuentas por cobrar (deudas de clientes) y cuentas por pagar (deudas a proveedores).
- **Reportes Operativos**: Visualiza el registro de asistencia del personal y consulta bitácoras de actividad.

### 7. Documentos y Contratos
- **Generación Automática**: Crea contratos de servicio y otros documentos a partir de plantillas, rellenando automáticamente los datos del cliente y la transacción.
- **Firma Digital**: Permite la captura de firmas digitales directamente en la aplicación para validar los documentos generados.

### 8. Tienda Online Integrada
- **Catálogo Web**: Activa tu propia tienda en línea para que los clientes puedan ver tus productos.
- **Pedidos por WhatsApp**: Los clientes pueden armar un carrito de compras y enviarte el pedido directamente a tu WhatsApp con un solo botón.

### 9. Asistente Inteligente y Herramientas (Smart FAB)
- **Acceso Rápido**: Un botón flotante te da acceso a herramientas útiles sin salir de tu pantalla actual.
- **Funcionalidades**: Incluye un conversor de unidades, una herramienta para tomar notas rápidas, y acceso directo al calendario.

### 10. Módulos Especializados por Giro
- **Gestión de Herramientas**: Ideal para talleres o equipos técnicos, permite asignar herramientas a empleados y controlar su estado y ubicación.
- **Repertorio Musical**: Un módulo exclusivo para músicos y bandas, permitiendo gestionar su lista de canciones, artistas y géneros.
- **Calendario Avanzado**: Agenda citas, eventos o recordatorios. Incluye notificaciones, adjuntos y categorías personalizables.
- **Asistencia y Bitácoras**: Lleva un registro diario de la asistencia del personal y anota las actividades importantes del día.

### 11. Seguridad y Gestión de Usuarios
- **Roles y Permisos**: Crea perfiles para tus empleados (ej. Cajero, Vendedor) y limita su acceso solo a los módulos que necesitan.
- **Acceso por PIN de Usuario**: Habilita un PIN de 4 dígitos para que los empleados accedan rápidamente al sistema, registrando cada venta a su nombre.
- **Gestión Multi-Negocio**: Un administrador principal puede crear y gestionar múltiples perfiles de negocio, cada uno con su propia configuración y datos aislados.

---

## Seguridad y Aislamiento de Datos

**¿Qué pasa si comparto la aplicación con otro usuario? ¿Puede ver mis datos?**

**No, nunca.** La seguridad y el aislamiento de los datos son el pilar de esta aplicación.

- **Los Datos están en la Nube, no en la App**: Tu información (ventas, clientes, etc.) se guarda de forma segura en la base de datos de Firebase en la nube. La aplicación web es solo una puerta de acceso.
- **Aislamiento por Negocio**: Cada negocio que creas tiene un identificador único en la base de datos. Cuando inicias sesión con el PIN de un negocio, la aplicación solo puede solicitar y mostrar los datos asociados a ese identificador. Es técnicamente imposible acceder a la información de otro negocio.
- **La Información de Acceso es Local**: La lista de negocios que creas y sus PINs se guardan **únicamente en el almacenamiento de tu propio dispositivo** (en tu navegador). Cuando compartes la URL de la aplicación con otra persona, esa persona empieza desde cero, con una configuración limpia, y no tiene acceso a tu lista de negocios.

Puedes compartir la aplicación con la total confianza de que la información de cada negocio es completamente privada y segura.

---

## Guía de Instalación y Despliegue

A continuación se detallan los pasos para instalar el proyecto localmente, distribuirlo como una aplicación móvil (PWA, APK, iOS) y alojarlo como una aplicación web.

### 1. Instalación en Local

Sigue estos pasos para ejecutar el proyecto en tu propia computadora para desarrollo o pruebas.

**Requisitos Previos:**
- **Node.js**: Asegúrate de tener instalado Node.js (versión 18 o superior).
- **npm** o **yarn**: Gestor de paquetes de Node.js (npm se instala junto con Node.js).

**Pasos de Instalación:**
1.  **Descarga o Clona el Proyecto**:
    Descarga el código fuente como un archivo `.zip` y descomprímelo, o clona el repositorio si estás usando Git.

2.  **Instala las Dependencias**:
    Abre una terminal en la carpeta raíz del proyecto y ejecuta el siguiente comando para instalar todos los paquetes necesarios:
    ```bash
    npm install
    ```

3.  **Configura las Variables de Entorno**:
    Crea un archivo llamado `.env.local` en la raíz del proyecto. De momento, las configuraciones principales de Firebase están en el código, pero este archivo es útil para futuras claves de API. Puedes dejarlo vacío por ahora.

4.  **Ejecuta el Servidor de Desarrollo**:
    Una vez instaladas las dependencias, inicia la aplicación con el siguiente comando:
    ```bash
    npm run dev
    ```
    La aplicación estará disponible en `http://localhost:9002`.

### 2. Alojamiento como Aplicación Web (PWA)

Esta aplicación es una **Aplicación Web Progresiva (PWA)**, lo que significa que puede ser "instalada" en dispositivos móviles directamente desde el navegador.

**Pasos para el Usuario Final:**

1.  **Aloja la Aplicación**: Primero, necesitas desplegar tu aplicación en un servicio de hosting. Las opciones más recomendadas para proyectos Next.js son:
    - **Vercel**: Es la opción más sencilla. Simplemente importa tu repositorio de Git y Vercel se encargará del resto.
    - **Firebase Hosting**: Una excelente opción si quieres mantener todo tu ecosistema en Firebase.

2.  **Instalación en el Dispositivo**:
    Una vez que tu aplicación esté en línea (ej. `https://tu-app.com`), los usuarios pueden instalarla de la siguiente manera:
    - **En Android (usando Chrome)**:
        1.  Visita la URL de tu aplicación.
        2.  Toca el menú de los tres puntos (`⋮`).
        3.  Selecciona la opción **"Instalar aplicación"** o **"Agregar a la pantalla principal"**.
    - **En iOS (usando Safari)**:
        1.  Visita la URL de tu aplicación.
        2.  Toca el botón de "Compartir" (el icono con un cuadrado y una flecha hacia arriba).
        3.  Desliza hacia abajo y selecciona **"Agregar a la pantalla de inicio"**.

    Un icono de la aplicación aparecerá en el dispositivo, permitiendo un acceso rápido y una experiencia de pantalla completa.

### 3. Generación de Instaladores para Android (APK) e iOS

Para publicar tu aplicación en la Google Play Store o la Apple App Store, puedes empaquetarla usando una herramienta como **Capacitor**.

**Pasos Generales:**

1.  **Instala Capacitor en tu Proyecto**:
    ```bash
    npm install @capacitor/core @capacitor/cli
    npx cap init "AR Control Inteligente" "com.arcontrolinteligente.app"
    ```

2.  **Genera la Versión de Producción de tu App Web**:
    Antes de empaquetar, crea una versión estática y optimizada de tu aplicación.
    ```bash
    npm run build
    ```
    Por defecto, Next.js guarda la salida en la carpeta `out/`. Deberás configurar `next.config.ts` para la exportación estática.

3.  **Añade las Plataformas Nativas**:
    - **Para Android**:
      ```bash
      npm install @capacitor/android
      npx cap add android
      ```
    - **Para iOS** (requiere una Mac):
      ```bash
      npm install @capacitor/ios
      npx cap add ios
      ```

4.  **Sincroniza tu Código Web**:
    Cada vez que hagas cambios en tu aplicación web, ejecuta este comando para copiarlos a las plataformas nativas:
    ```bash
    npx cap sync
    ```

5.  **Abre y Compila en el IDE Nativo**:
    - **Para Android**:
      ```bash
      npx cap open android
      ```
      Esto abrirá tu proyecto en **Android Studio**. Desde allí, puedes compilar, firmar y generar el archivo `.aab` para la Play Store.
    - **Para iOS**:
      ```bash
      npx cap open ios
      ```
      Esto abrirá tu proyecto en **Xcode**. Desde allí, necesitarás una cuenta de desarrollador de Apple para compilar, archivar y subir tu aplicación a la App Store.

---
Elaborado por ChrisRey91 - [www.arcontrolinteligente.com](http://www.arcontrolinteligente.com)
