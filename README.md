# 🎟️ SistemaTickets — Plataforma Help Desk y Gestión de Incidentes

[![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-MVC-blue.svg)]()
[![Database](https://img.shields.io/badge/Database-SQL_Server-red.svg)]()

**SistemaTickets** es una plataforma web empresarial de nivel técnico orientada a la gestión, automatización y seguimiento del ciclo de vida de incidencias y requerimientos de soporte de TI (Mesa de Ayuda / Help Desk). El sistema centraliza los flujos de comunicación entre los usuarios finales que reportan anomalías y los equipos de soporte encargados de su resolución.

Desarrollado bajo el patrón de diseño arquitectónico **Model-View-Controller (MVC)** con tecnologías del ecosistema **.NET**, el sistema garantiza una clara separación de responsabilidades, alta mantenibilidad y un rendimiento optimizado mediante inyección de dependencias y filtros personalizados.

---

## 📌 ¿De qué trata el proyecto? (Visión General)

En entornos corporativos y operativos, los fallos técnicos no gestionados (caídas de red, problemas de software, averías de hardware) provocan pérdidas de productividad. **SistemaTickets** resuelve esto digitalizando el flujo de trabajo bajo los siguientes principios:

1. **Captura y Registro:** Los usuarios reportan incidentes categorizados de forma intuitiva.
2. **Clasificación y Filtraje:** El sistema procesa las solicitudes a través de controladores especializados que evalúan prioridades.
3. **Asignación Eficiente:** Los administradores delegan la carga operativa a los técnicos de soporte idóneos según su disponibilidad o especialidad.
4. **Métricas en Tiempo Real:** Paneles analíticos interactivos permiten supervisar los Tiempos de Resolución (SLA) y la eficiencia del departamento.

---

## 📂 Arquitectura del Software y Estructura del Directorio

El código fuente está estructurado de acuerdo a las convenciones nativas de **ASP.NET Core MVC**:

```text
SistemaTickets-master/
│
├── 📂 Atributos/           # Decoradores y Filtros personalizados (Filtros de Acción y Autorización)
│                           # Ejemplo: [ValidarSesion], [ManejoErroresLogs].
│
├── 📂 Controllers/         # Orquestadores de la lógica de negocio; manejan las peticiones HTTP.
│   ├── AsignacionesController.cs   # Flujo de derivación y reasignación de tickets a técnicos.
│   ├── DashboardController.cs      # Procesamiento de métricas clave y volumetrías.
│   ├── HomeController.cs           # Enrutamiento de landing pages y accesos generales.
│   ├── InformesAdminController.cs  # Extracción analítica y consultas pesadas de auditoría.
│   ├── LoginController.cs          # Gestión de sesiones, cookies/tokens y cifrado de accesos.
│   ├── SoporteTecnicoController.cs # Operaciones del día a día del perfil resolutor.
│   └── TicketsController.cs        # ABM/CRUD principal del ciclo de vida del ticket.
│
├── 📂 Models/              # Clases C# que mapean las entidades de base de datos y ViewModels.
│                           # Contiene las validaciones de datos mediante Data Annotations.
│
├── 📂 Properties/          # Configuraciones de compilación y perfiles de ejecución (launchSettings.json).
│
├── 📂 Views/               # Capa de presentación renderizada mediante el motor Razor (.cshtml).
│   ├── 📁 Asignaciones/    # Interfaces para delegar responsabilidades operativas.
│   ├── 📁 Dashboard/       # Tableros con indicadores de rendimiento (KPIs).
│   ├── 📁 Home/            # Vistas estáticas, manuales de usuario o bienvenida.
│   ├── 📁 InformesAdmin/   # Reportes detallados, filtros de fechas y exportación de datos.
│   ├── 📁 Login/           # Formulario de autenticación seguro.
│   ├── 📁 Shared/          # Plantillas comunes, navegación principal (_Layout) y vistas parciales.
│   ├── 📁 SoporteTecnico/  # Bandeja de entrada especializada para técnicos asignados.
│   └── 📁 Tickets/         # Formularios de apertura, historial de estados y comentarios.
│
└── 📂 wwwroot/             # Recursos estáticos del navegador (CSS, JavaScript nativo, librerías y multimedia).
