# Contexto del Proyecto ERP - Valiant

## Descripción General
Sistema ERP (Enterprise Resource Planning) desarrollado en PHP que maneja múltiples módulos empresariales. El proyecto está en proceso de migración de una arquitectura PHP vanilla a Laravel, manteniendo la funcionalidad existente.

## Arquitectura Actual
- **Legacy**: PHP vanilla con estructura MVC personalizada en `/public/old/`
- **Migración**: Laravel (en desarrollo)
- **Base de datos**: MySQL
- **Frontend**: jQuery, Bootstrap, HTML

## Módulos Principales

### 1. Gestión de Proyectos (`proj/`)
- **Entidades**: `en01proj`, `dt01proj`, `en01acti`, `en01comm`
- **Funcionalidades**:
  - Creación y gestión de proyectos
  - Seguimiento de tareas y actividades
  - Vinculación con documentos (facturas, órdenes)
  - Dashboard con métricas y gráficos
  - Sistema de comentarios y bitácora

### 2. Facturación (`fact/`)
- **Entidades**: `en01move`, `dt01move`, `dt02move`
- **Funcionalidades**:
  - Facturas de venta (VTA) y compra (COM)
  - Gestión de artículos y precios
  - Cálculo de impuestos (ITBMS)
  - Descuentos y recargos
  - Integración con inventario

### 3. Órdenes y Pedidos (`orde/`)
- **Entidades**: `en01orde`
- **Funcionalidades**:
  - Pedidos de cliente (PCL)
  - Órdenes de compra (ORC)
  - Conversión a facturas
  - Control de stock

### 4. Inventario (`inve/`)
- **Entidades**: `en01arti`, `dt01move`
- **Funcionalidades**:
  - Gestión de artículos
  - Control de almacenes y ubicaciones
  - Movimientos de entrada/salida
  - Variaciones de productos

### 5. CRM (`crm/`)
- **Entidades**: `en01cupr`, `en01acti`
- **Funcionalidades**:
  - Gestión de clientes y proveedores
  - Actividades y llamadas
  - Seguimiento comercial

## Estructura de Archivos Legacy

```
public/old/
├── proj/           # Módulo de proyectos
├── fact/           # Módulo de facturación
├── orde/           # Módulo de órdenes
├── inve/           # Módulo de inventario
├── crm/            # Módulo CRM
├── public/
│   ├── controller/ # Controladores PHP
│   ├── model/      # Modelos PHP
│   └── js/         # Scripts JavaScript
└── updater/        # Versión actualizada de módulos
```

## Convenciones de Nomenclatura

### Base de Datos
- **Tablas de encabezado**: `en01[módulo]` (ej: `en01proj`, `en01move`)
- **Tablas de detalle**: `dt01[módulo]` (ej: `dt01proj`, `dt01move`)
- **Tablas maestras**: `mt01[entidad]` (ej: `mt01stfa`, `mt01stac`)

### Campos Comunes
- `proj_id`: ID de proyecto
- `move_id`: ID de movimiento (facturas, órdenes)
- `cupr_id`: ID de cliente/proveedor
- `arti_id`: ID de artículo
- `sts_id`: ID de estado
- `create_user`, `date_create`: Auditoría de creación
- `mod_user`, `date_mod`: Auditoría de modificación

## Funcionalidades Clave

### Sistema de Estados
- Proyectos: Diferentes estados de avance
- Facturas: PEN (Pendiente), EMI (Emitida), PAG (Pagada)
- Tareas: Estados configurables con colores

### Vinculación de Documentos
- Proyectos pueden tener facturas asociadas
- Sistema de trazabilidad entre módulos
- Campo `c_or_v` indica si es Compra o Venta

### Cálculos Automáticos
- Totales de facturas con impuestos
- Porcentajes de avance de proyectos
- Stock por artículo y ubicación

## JavaScript y Frontend

### Librerías Utilizadas
- jQuery para manipulación DOM
- Bootstrap para UI
- AutoNumeric para campos numéricos
- C3.js para gráficos
- Bootbox para modales

### Patrones JavaScript
- Funciones globales por módulo (ej: `queryArt`, `calculaTotal`)
- AJAX para comunicación con controllers
- Validaciones del lado cliente

## APIs y Controladores

### Estructura de Controladores
```php
switch ($mode) {
    case '1': // Crear
    case '2': // Actualizar  
    case '3': // Eliminar
    case '4': // Consultar
}
```

### Respuestas JSON
- Consultas: Arrays de objetos
- Operaciones: `{msj: "mensaje de respuesta"}`

## Migración a Laravel

### Consideraciones
1. **Mantener compatibilidad** con estructura de BD existente
2. **Migrar progresivamente** módulo por módulo
3. **Preservar funcionalidades** existentes
4. **Mejorar arquitectura** aprovechando Laravel

### Prioridades de Migración
1. Módulo de proyectos (más complejo)
2. Sistema de usuarios y autenticación
3. Facturación e inventario
4. CRM y reportes

## Estado actual de la API REST (Laravel) — Agosto 2025

- Documentación OpenAPI: `/public/api-docs.yaml` (versión 1.3.0)
- Autenticación: Laravel Sanctum (Bearer Token)
- Estructura de respuesta estándar:
  - `success`, `message`, `data`, `errors`
- Endpoints implementados y documentados:
  - Autenticación: `POST /login`, `POST /logout`, `GET /me`, `POST /refresh`, `GET /user`
  - Pedidos/Órdenes: `GET/POST /orders`, `GET/PUT/DELETE /orders/{id}`
  - Facturas: `POST /invoices` (modo borrador)
  - Clientes: `GET/POST /clients`, `GET /clients/search`, `GET/PUT/DELETE /clients/{id}`
  - Productos: `GET/POST /products`, `GET /products/search`, `GET/PUT/DELETE /products/{id}`, `GET /products/{id}/stock`, `GET /products/{id}/locations`, `GET /products/{id}/kardex`
  - Inventario: `GET /inventory`, `POST /inventory` (crear movimiento), `GET /inventory/movements/{id}`, `GET /inventory/stock/warehouse`, `GET /inventory/stock/low`
  - Vendedores: `GET /vendors`
  - Empresas: `GET /companies`
  - Pruebas: `GET /test`
- Seguridad: rutas protegidas con middleware de Sanctum (Bearer Token) donde aplica
- Versionado de la especificación: aumentar `info.version` en YAML con cada cambio funcional

## Notas Importantes
- El sistema maneja múltiples empresas (`empr_id`)
- Existe control de accesos por módulo (`$_SESSION['access']`)
- Sistema de impresión fiscal integrado
- Generación de PDFs para documentos
- Sistema de numeración automática de documentos

## Comandos Útiles para Copilot

Para trabajar con este proyecto, usa estos contextos:
- **Proyectos**: Tablas `en01proj`, `dt01proj`, archivos en `proj/`
- **Facturación**: Tablas `en01move`, `dt01move`, archivos en `fact/`
- **JavaScript**: Funciones en archivos `.js` específicos por módulo
- **Controladores**: Archivos `*Controller.php` con switch por `$mode`

## Migración Laravel - Próximos Pasos
1. Crear modelos Eloquent para entidades principales
2. Implementar autenticación Laravel
3. Utilizar livewire
4. Mejorar estilos y responsive