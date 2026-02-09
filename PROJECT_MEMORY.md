# 📋 MEMORIA DEL PROYECTO PRAXIS ERP

## 🏗️ **ARQUITECTURA GENERAL**

### **Estructura de Carpetas:**
- **`/mobile/`** → App móvil Ionic/Angular que se conectará a la API Laravel
- **`/erp/`** → Sistema ERP principal con Laravel + Livewire 2
- **`/erp/public/old/`** → Sistema legacy en PHP vanilla (a migrar gradualmente)
- **`/erp/public/api-docs.yaml`** → Documentación OpenAPI 3.0 de la API REST

## 🚀 **API REST - SISTEMA LARAVEL**

### **📊 Documentación OpenAPI:**
- **Ubicación:** `/public/api-docs.yaml`
- **Versión:** OpenAPI 3.0 **v1.3.0** ✅ **ACTUALIZADA**
- **Visualización:** Swagger UI disponible en herramientas como Postman, Insomnia
- **URLs de acceso:**
  - Desarrollo: `https://sandbox.praxispty.com/api-docs.yaml`
  - Producción: `https://erp.praxispty.com/api-docs.yaml`

### **🔐 Autenticación API:**
- **Método:** Laravel Sanctum (Token-based)
- **Modelo:** `C_En01user` (tabla legacy `en01user`)
- **Campos de login:** `email` y `password`
- **Token:** Bearer token para requests autenticados

### **📡 Endpoints Disponibles:**

#### **Autenticación:**
- `POST /api/login` - Login y obtención de token
- `POST /api/logout` - Invalidar token actual
- `GET /api/me` - Información del usuario autenticado  
- `POST /api/refresh` - Refrescar token de acceso
- `GET /api/user` - Usuario actual (endpoint legacy de Sanctum)

#### **Productos/Artículos:** ✅ **NUEVOS**
- `GET /api/products` - Listar artículos con filtros y paginación
- `POST /api/products` - Crear nuevo artículo/producto
- `GET /api/products/search` - Buscar productos (autocomplete)
- `GET /api/products/{id}` - Obtener producto específico
- `PUT /api/products/{id}` - Actualizar producto existente
- `DELETE /api/products/{id}` - Eliminar producto
- `GET /api/products/{id}/stock` - Obtener stock del producto
- `GET /api/products/{id}/locations` - Obtener ubicaciones disponibles
- `GET /api/products/{id}/kardex` - Obtener kardex/historial de movimientos

#### **Inventario:** ✅ **NUEVOS**
- `GET /api/inventory` - Listar movimientos de inventario
- `POST /api/inventory/movements` - Crear movimiento (entrada/salida)
- `GET /api/inventory/movements/{id}` - Obtener movimiento específico
- `GET /api/inventory/stock/warehouse` - Reporte de stock por almacén
- `GET /api/inventory/stock/low` - Productos con stock mínimo

#### **Pedidos/Órdenes de Compra:**
- `GET /api/orders` - Listar pedidos con filtros y paginación
- `POST /api/orders` - Crear nuevo pedido/orden de compra
- `GET /api/orders/{id}` - Obtener pedido específico
- `PUT /api/orders/{id}` - Actualizar pedido existente
- `DELETE /api/orders/{id}` - Eliminar pedido

#### **Cotizaciones:** ✅ **NUEVOS**
- `GET /api/quotations` - Listar cotizaciones con filtros y paginación
- `POST /api/quotations` - Crear nueva cotización
- `GET /api/quotations/search` - Buscar cotizaciones (autocomplete)
- `GET /api/quotations/{id}` - Obtener cotización específica
- `PUT /api/quotations/{id}` - Actualizar cotización existente
- `DELETE /api/quotations/{id}` - Eliminar cotización
- `PATCH /api/quotations/{id}/status` - Cambiar estado de cotización (ACT, A, CON, VDA)
- `PATCH /api/quotations/{id}/lock` - Bloquear/Desbloquear cotización
- `GET /api/quotations/customer/{id}` - Obtener cotizaciones de un cliente específico

#### **Facturas:**
- `POST /api/invoices` - Crear factura en modo borrador

#### **Clientes:**
- `GET /api/clients` - Listar clientes
- `POST /api/clients` - Crear cliente
- `GET /api/clients/search` - Buscar clientes (autocomplete)
- `GET /api/clients/{id}` - Obtener cliente específico
- `PUT /api/clients/{id}` - Actualizar cliente
- `DELETE /api/clients/{id}` - Eliminar cliente

#### **Vendedores:** ✅ **NUEVO**
- `GET /api/vendors` - Listar vendedores con filtros (búsqueda por nombre/email/teléfono), estado, orden y paginación

#### **Empresas:** ✅ **NUEVO**
- `GET /api/companies` - Listar empresas con filtros (búsqueda por nombre/RUC/teléfono), estado, orden y paginación

#### **Estructura de Respuestas:**
```json
{
  "success": true/false,
  "message": "Mensaje descriptivo",
  "data": {}, // Solo en respuestas exitosas
  "errors": {} // Solo en respuestas con errores
}
```

### **🛠️ Componentes API:**

#### **Controladores:**
- `App\Http\Controllers\Api\AuthController` - Autenticación
- `App\Http\Controllers\Api\InvoiceController` - Gestión de facturas
- `App\Http\Controllers\Api\OrderController` - Gestión de pedidos y órdenes de compra
- `App\Http\Controllers\Api\ClientController` - Gestión de clientes
- `App\Http\Controllers\Api\ProductController` - Gestión de artículos/productos ✅ **NUEVO**
- `App\Http\Controllers\Api\InventoryController` - Gestión de inventario y stock ✅ **NUEVO**
- `App\Http\Controllers\Api\VendorController` - Gestión de vendedores ✅ **NUEVO**
- `App\Http\Controllers\Api\CompanyController` - Gestión de empresas ✅ **NUEVO**
- `App\Http\Controllers\Api\QuotationController` - Gestión de cotizaciones ✅ **NUEVO**

#### **Requests:**
- `App\Http\Requests\Api\LoginRequest` - Validación de login
- `App\Http\Requests\Api\CreateInvoiceRequest` - Validación de creación de facturas
- `App\Http\Requests\Api\CreateClientRequest` - Validación de creación de clientes

#### **Modelos:**
- `App\Models\C_En01user` - Usuario legacy con `HasApiTokens`
- `App\Models\C_En01move` - Movimientos/Facturas legacy
- `App\Models\C_Dt01move` - Detalles de movimientos legacy
- `App\Models\C_En01orde` - Pedidos/Órdenes legacy
- `App\Models\C_Dt01orde` - Detalles de pedidos legacy
- `App\Models\C_En01coti` - Cotizaciones legacy ✅ **ACTUALIZADO**
- `App\Models\C_Dt01coti` - Detalles de cotizaciones legacy ✅ **NUEVO**
- `App\Models\C_En01arti` - Artículos legacy ✅ **ACTUALIZADO**
- `App\Models\C_En01artivari` - Variaciones de artículos ✅ **NUEVO**
- `App\Models\C_Dt01ware` - Stock por ubicaciones ✅ **NUEVO**
- `App\Models\C_Mt01ware` - Almacenes ✅ **NUEVO**
- `App\Models\C_Mt01loca` - Ubicaciones dentro de almacenes ✅ **NUEVO**
- `App\Models\C_En01cupr` - Clientes/Proveedores legacy
- `App\Models\C_Mt01empr` - Empresas legacy
- `App\Models\C_Mt01vend` - Vendedores legacy
- `App\Models\C_Mt01movi` - Configuración de movimientos legacy

#### **Rutas:**
- `routes/api.php` - Definición de endpoints API ✅ **ACTUALIZADO** (se agregan `/vendors` y `/companies` protegidos con Sanctum)

### **⚙️ Configuración API:**
- **Sanctum:** Configurado para tokens API
- **CORS:** Habilitado para requests cross-origin
- **Autenticación:** `config/auth.php` usa modelo `C_En01user`
- **Validación:** Mensajes en español

## 🏛️ **SISTEMA LEGACY (PHP Vanilla)**

### **Arquitectura MVC:**
- **Controllers:** `/old/public/controller/` - Manejan CRUD con `switch/case`
- **Models:** `/old/public/model/` - Extienden clase `Base` para conexión DB
- **Base Model:** Clase principal con métodos CRUD y conexión PDO

### **Convenciones de Tablas:**
- **`en01*`** → Encabezados (facturas, órdenes, movimientos)
- **`dt01*`** → Detalles de documentos
- **`mt01*`** → Maestros/Catálogos

### **Módulos Principales:**
- **Facturación:** `factController.php` - Ventas/Compras
- **Inventario:** `wareController.php` - Almacenes/Stock ✅ **ANALIZADO PARA API**
- **CRM:** Sistema de seguimiento clientes
- **Contabilidad:** Asientos automáticos
- **Órdenes:** `ordeController.php` - Pedidos/Órdenes de compra

### **Sistema de Inventario Legacy (Analizado):** ✅ **NUEVO**

#### **Estructura de Control de Stock:**
- **Control por ubicaciones específicas:** Cada producto tiene stock en ubicaciones exactas
- **Ubicaciones:** Formato `Zona-Pasillo-Posición-Altura` (ej: "A-01-001-1")
- **Movimientos de inventario:** AJE (Ajuste Entrada), AJS (Ajuste Salida)
- **Validaciones automáticas:** Stock disponible, productos vs servicios
- **Cálculos automáticos:** Stored procedures actualizan totales

#### **Flujo de Movimientos de Inventario:**
1. **Validar** datos y stock disponible (para salidas)
2. **Insertar encabezado** en `en01move`
3. **Insertar detalles** en `dt01move` con ubicaciones
4. **Actualizar stock** en `dt01ware` por ubicación
5. **Ejecutar stored procedure** `updateTotalEn01move`

#### **Validaciones del Sistema Legacy:**
- **Servicios no manejan inventario** (p_or_s = 0)
- **Stock insuficiente** para salidas
- **Ubicaciones válidas** por almacén
- **Precios requeridos** para movimientos

### **Flujo de Creación de Pedidos (Legacy):**
1. **Insertar encabezado** en `en01orde`
2. **Obtener ID** del último registro insertado
3. **Insertar detalles** en `dt01orde` línea por línea
4. **Ejecutar stored procedure** `updateTotalDt01orde` para cálculos automáticos
5. **Actualizar cotización** asociada (si aplica) a estado "CON" (convertida)
6. **Redireccionar** al formulario de edición

### **Tipos de Módulos en Pedidos:**
- **PCL:** Pedidos de Cliente
- **ORC:** Órdenes de Compra

### **Tablas Legacy Importantes:**
```sql
-- Movimientos (Facturas, Órdenes, etc.)
en01move → Encabezado de movimientos
dt01move → Detalles de movimientos

-- Pedidos y Órdenes
en01orde → Encabezado de pedidos/órdenes
dt01orde → Detalles de pedidos/órdenes

-- Artículos e Inventario ✅ NUEVOS
en01arti → Artículos/Productos principales
en01artivari → Variaciones de artículos
dt01ware → Stock por ubicación específica

-- Almacenes y Ubicaciones ✅ NUEVOS
mt01ware → Almacenes
mt01loca → Ubicaciones dentro de almacenes

-- Catálogos Principales
en01cupr → Clientes/Proveedores
mt01empr → Empresas
mt01vend → Vendedores

-- Sistema de Usuarios
en01user → Usuarios del sistema
dt01user → Permisos de usuarios

-- Contabilidad
en01asco → Asientos contables
dt01asco → Detalles asientos contables

-- Órdenes y Cotizaciones
en01coti → Cotizaciones
dt01coti → Detalles cotizaciones
```

## 🚀 **SISTEMA LARAVEL MODERNO**

### **Estructura:**
- **Livewire 2** para UI reactiva
- **Modelos Legacy:** Prefijo `C_` mapean tablas existentes
- **Modelos Nuevos:** Estructura moderna (User, Client, Warehouse)
- **Migraciones:** Evolucionan DB manteniendo compatibilidad

### **Componentes Clave:**
- **Tables:** Datatables con Livewire para listados
- **Auth:** Sistema moderno de autenticación
- **API:** Para conectar con app móvil

### **Modelos Laravel:**
```php
// Modelos Legacy (mapean tablas existentes)
C_En01move      → en01move (movimientos/facturas)
C_Dt01move      → dt01move (detalles movimientos/facturas)
C_En01orde      → en01orde (pedidos/órdenes)
C_Dt01orde      → dt01orde (detalles pedidos/órdenes)
C_En01coti      → en01coti (cotizaciones)
C_Dt01coti      → dt01coti (detalles cotizaciones)
C_En01cupr      → en01cupr (clientes/proveedores)
C_Dt01cupr      → dt01cupr (contactos clientes/proveedores)
C_En01arti      → en01arti (artículos/productos)
C_En01artivari  → en01artivari (variaciones de artículos)
C_Dt01ware      → dt01ware (stock por ubicaciones)
C_Dt01warevari  → dt01warevari (stock variaciones por ubicaciones)
C_Mt01ware      → mt01ware (almacenes)
C_Mt01loca      → mt01loca (ubicaciones dentro de almacenes)
C_En01user      → en01user (usuarios legacy) + HasApiTokens
C_Dt01user      → dt01user (permisos de usuarios)
C_Mt01empr      → mt01empr (empresas)
C_Mt01vend      → mt01vend (vendedores)
C_Mt01movi      → mt01movi (configuración de tipos de movimientos)
C_Mt01stfa      → mt01stfa (estados de facturas)

```

## 💾 **BASE DE DATOS**

### **Características:**
- **Facturación Electrónica:** Integración CAFÉ (Panamá)
- **Contabilidad:** Asientos automáticos
- **Inventario:** Control de stock por ubicación específica ✅ **IMPLEMENTADO**
- **Variaciones:** Sistema de variantes de productos ✅ **IMPLEMENTADO**
- **Triggers:** Para control automático de stock

### **Stored Procedures Importantes:**
- **`updateTotalDt01orde`** - Calcula totales automáticamente en pedidos
- **`updateTotalDt01move`** - Calcula totales automáticamente en movimientos ✅ **USADO EN INVENTARIO**

### **Conexión Legacy:**
```php
// Configuración en baseModel.php
private $host="127.0.0.1";
private $user="praxis";
private $db="praxis";
private $pass="px_2023";
```

## 🎯 **ESTRATEGIA DE MIGRACIÓN**

### **Proceso Gradual:**
1. **Mantener** sistema legacy funcionando
2. **Crear** equivalentes en Laravel
3. **Migrar** módulo por módulo
4. **Desarrollar** API para móvil
5. **Modernizar** UI con Livewire

### **Metodología de Migración:**
1. **Analizar** funcionalidad en sistema legacy (`/old/`)
2. **Crear** modelos Laravel que mapeen tablas existentes
3. **Desarrollar** controllers y vistas con Livewire
4. **Mantener** compatibilidad con datos existentes
5. **Probar** exhaustivamente antes de reemplazar

### **Orden Sugerido de Migración:**
1. **Catálogos Básicos** (clientes, productos, almacenes) ✅ **COMPLETADO API**
2. **Sistema de Usuarios y Permisos**
3. **Inventario y Stock** ✅ **COMPLETADO API**
4. **Pedidos y Órdenes** ✅ **COMPLETADO**
5. **Facturación**
6. **Contabilidad**
7. **Reportes**
8. **API para Móvil** ✅ **PRODUCTOS E INVENTARIO LISTOS**

## 📱 **APP MÓVIL**

### **Tecnologías:**
- **Ionic/Angular** 
- **Capacitor** para funcionalidades nativas
- **API REST** conecta con Laravel

### **Funcionalidades Planeadas:**
- Consulta de inventario ✅ **API DISPONIBLE**
- Toma de pedidos ✅ **API DISPONIBLE**
- Seguimiento de clientes ✅ **API DISPONIBLE**
- Gestión de productos ✅ **API DISPONIBLE**
- Control de stock ✅ **API DISPONIBLE**
- Reportes básicos ✅ **API PARCIAL**

## 🔧 **HERRAMIENTAS Y CONFIGURACIÓN**

### **Laravel:**
- **Livewire 2** para componentes reactivos
- **Livewire Datatables** para listados
- **Laravel Sanctum** para API authentication
- **DOMPDF** para generación PDFs

### **Legacy:**
- **PHPMailer** para envío emails
- **DOMPDF** para PDFs
- **PDO** para conexión base datos

## 📋 **TAREAS COMUNES**

### **Al migrar un módulo:**
1. Analizar controller legacy en `/old/public/controller/`
2. Revisar model legacy en `/old/public/model/`
3. Identificar tablas y relaciones
4. Crear modelo Laravel con prefijo `C_`
5. Crear componente Livewire
6. Crear tabla component para listados
7. Probar funcionalidad CRUD

### **Al crear API para móvil:**
1. Crear routes en `routes/api.php`
2. Crear controllers API
3. Implementar autenticación Sanctum
4. Documentar endpoints
5. Probar con Postman/Insomnia

### **📚 PROTOCOLO DE DOCUMENTACIÓN API:**

#### **Al agregar/modificar endpoints:**
1. **Actualizar** `routes/api.php` con nuevas rutas
2. **Crear/modificar** controladores en `app/Http/Controllers/Api/`
3. **Actualizar** `/public/api-docs.yaml` con:
   - Nuevos paths y métodos
   - Esquemas de request/response
   - Ejemplos actualizados
   - Códigos de error específicos
4. **Incrementar** versión en `info.version` del YAML
5. **Probar** endpoints con Postman/Insomnia
6. **Actualizar** esta memoria del proyecto

#### **Estructura requerida en OpenAPI:**
```yaml
# Para cada endpoint agregar:
paths:
  /nuevo-endpoint:
    post:
      summary: Descripción breve
      description: Descripción detallada
      tags: [Categoría]
      requestBody: # Si aplica
      responses:
        200: # Respuesta exitosa
        401: # No autorizado
        422: # Validación
        500: # Error servidor
```

#### **Esquemas reutilizables:**
- Crear en `components/schemas` para objetos comunes
- Usar `$ref` para referenciar esquemas
- Mantener consistencia en estructura de respuestas

#### **Versionado:**
- Formato: `MAJOR.MINOR.PATCH`
- Incrementar PATCH para correcciones
- Incrementar MINOR para nuevas funcionalidades
- Incrementar MAJOR para cambios incompatibles

## 🆕 **FUNCIONALIDADES IMPLEMENTADAS - COTIZACIONES** ✅ **NUEVO**

### **Gestión de Cotizaciones:**
- **CRUD completo** de cotizaciones con validaciones de negocio
- **Control de estados** (ACT: Activa, A: Anulada, CON: Convertida, VDA: Vendida)
- **Sistema de bloqueo** para evitar modificaciones no autorizadas
- **Gestión por vendedor** con restricciones de acceso según cartera de clientes
- **Búsqueda avanzada** con filtros por cliente, estado, empresa, vendedor, fechas
- **Autocompletado** para selección rápida en otros módulos
- **Conversión automática** a pedidos (cambio de estado a "CON")

### **Características de Cotizaciones:**
- **Fechas de vencimiento** para seguimiento de vigencia
- **Múltiples artículos** con precios, cantidades y descuentos diferenciados
- **Cálculos automáticos** de totales, impuestos y descuentos
- **Notas y observaciones** para información adicional
- **Historial de seguimientos** (preparado para futura implementación)
- **Integración con clientes** y vendedores del sistema

### **Control de Acceso:**
- **Vendedores (salesman):** Solo acceso a cotizaciones de su cartera de clientes
- **Administradores:** Acceso completo a todas las cotizaciones
- **Validaciones de autorización** en todas las operaciones CRUD
- **Bloqueo de cotizaciones** para evitar modificaciones accidentales

### **Características Técnicas de Cotizaciones:**
- **Transacciones seguras** con rollback automático en errores
- **Stored procedures** para cálculos automáticos (`updateTotalDt01coti`)
- **Relaciones Eloquent** con clientes, vendedores, empresas y artículos
- **Validaciones robustas** siguiendo lógica del sistema legacy
- **Paginación y filtrado** eficiente para grandes volúmenes de datos
- **Manejo de errores** detallado con códigos HTTP apropiados

### **Gestión de Productos:**
- **CRUD completo** de artículos/productos y servicios
- **Variaciones de productos** con precios diferenciados
- **Búsqueda avanzada** con filtros por tipo, estado, categoría
- **Autocompletado** para selección rápida en otros módulos
- **Gestión de precios** múltiples (A, B, C) para diferentes tipos de clientes
- **Control de stock mínimo/máximo** para alertas automáticas

### **Control de Inventario:**
- **Movimientos de entrada y salida** con validaciones automáticas
- **Control por ubicaciones específicas** (zona-pasillo-posición-altura)
- **Kardex completo** con historial de movimientos por producto
- **Reportes de stock** por almacén y ubicación
- **Alertas de stock mínimo** para reabastecimiento
- **Validaciones de negocio:** servicios no manejan inventario, stock suficiente para salidas

### **Características Técnicas:**
- **Transacciones seguras** con rollback automático en errores
- **Stored procedures** para cálculos automáticos de totales
- **Relaciones Eloquent** entre modelos para consultas eficientes
- **Validaciones robustas** siguiendo lógica del sistema legacy
- **Manejo de errores** detallado con mensajes descriptivos

---

**Fecha última actualización:** Agosto 12, 2025  
**Autor:** Equipo Desarrollo Praxis  
**Versión de API:** 1.3.0 - Endpoints de Cotizaciones agregados ✅