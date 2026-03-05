# 📁 NLCC · Estructura Google Drive

> Documentación oficial de la arquitectura de carpetas para la gestión integral de **NLCC** — empresa de importación y exportación de productos comerciales.

**🔒 Repositorio de uso interno. No compartir públicamente.**

---

## 🌐 Vista en línea

👉 **[Ver estructura interactiva](https://nlcc-argentina.github.io/drive-structure/)**  
_(Reemplazar con la URL real de GitHub Pages una vez activada)_

---

## 🏢 Sobre NLCC

| Campo | Detalle |
|-------|---------|
| **Empresa** | NLCC |
| **Rubro** | Importación y Exportación de productos comerciales |
| **País** | Argentina |
| **Dominio principal** | [klcc.com.ar](https://klcc.com.ar) |
| **Dominio K-Beauty** | [hello-kbeauty.com](https://hello-kbeauty.com) |
| **Hosting** | Hostinger (activado 05/03/2026) |

---

## 📂 Estructura de carpetas

El sistema está organizado en **8 módulos principales**, numerados para mantener el orden en Google Drive:

```
📁 NLCC Google Drive
│
├── 📁 01 · ADMINISTRACIÓN
│   ├── 01.1 Finanzas
│   ├── 01.2 Recursos Humanos
│   ├── 01.3 Documentación societaria
│   └── 01.4 Reuniones y actas
│
├── 📁 02 · LOGÍSTICA & OPERACIONES
│   ├── 02.1 Importaciones
│   ├── 02.2 Exportaciones
│   ├── 02.3 Proveedores
│   ├── 02.4 Almacén & Stock
│   └── 02.5 Aranceles y normativa
│
├── 📁 03 · CLIENTES & COMERCIAL
│   ├── 03.1 Cartera de clientes
│   ├── 03.2 Propuestas y cotizaciones
│   └── 03.3 Posventa
│
├── 📁 04 · BASES DE DATOS
│   ├── 04.1 Productos
│   ├── 04.2 Contactos
│   └── 04.3 Precios y tarifas
│
├── 📁 05 · LEGAL & CONTRATOS
│   ├── 05.1 Contratos comerciales
│   ├── 05.2 Propiedad intelectual
│   └── 05.3 Compliance & Normativa
│
├── 📁 06 · DIGITAL · hello-kbeauty.com
│   ├── 06.1 Hosting & Infraestructura
│   ├── 06.2 Diseño UX/UI
│   ├── 06.3 Contenido & Copywriting
│   ├── 06.4 Assets gráficos
│   ├── 06.5 SEO & Analytics
│   └── 06.6 Email Marketing
│
├── 📁 07 · DIGITAL · klcc.com.ar
│   ├── 07.1 Hosting & Infraestructura
│   ├── 07.2 Diseño UX/UI
│   ├── 07.3 Contenido institucional
│   └── 07.4 Assets gráficos
│
└── 📁 08 · MARCA & BRANDING
    ├── 08.1 Identidad visual NLCC
    ├── 08.2 Identidad visual K-Beauty
    ├── 08.3 Redes sociales
    ├── 08.4 Fotografía y multimedia
    └── 08.5 Material de ventas
```

---

## 🛠️ Cómo usar este repositorio

### Opción A — Ver en GitHub Pages (recomendado para el equipo)

1. Ir a **Settings → Pages** en este repositorio
2. Source: `Deploy from a branch`
3. Branch: `main` / `/ (root)`
4. Guardar y esperar 1–2 minutos
5. Compartir la URL generada con el equipo

### Opción B — Ver localmente

```bash
# Clonar el repositorio
git clone https://github.com/nlcc-argentina/drive-structure.git

# Abrir el archivo directamente en el navegador
open index.html
# o en Windows:
start index.html
```

---

## 📋 Convenciones de nomenclatura

Para mantener el orden en Google Drive, **todas las carpetas deben seguir este formato**:

```
NN.N Nombre de la carpeta
```

**Ejemplos:**
- `01 · ADMINISTRACIÓN` ← carpeta raíz
- `01.1 Finanzas`       ← subcarpeta nivel 1
- `01.1.1 Facturas`     ← subcarpeta nivel 2 (si fuera necesario)

> El prefijo numérico garantiza que Google Drive ordene las carpetas por jerarquía en lugar de orden alfabético.

---

## 🔐 Seguridad y accesos

| Módulo | Acceso recomendado |
|--------|--------------------|
| 01 Administración | Solo dirección / contabilidad |
| 02 Logística | Equipo operativo + dirección |
| 03 Clientes | Equipo comercial + dirección |
| 04 Bases de datos | Todos (solo lectura para operativos) |
| 05 Legal | Solo dirección + asesor legal |
| 06 & 07 Digital | Equipo web + marketing |
| 08 Marca | Todos (edición solo para diseño) |

> **Importante:** Las credenciales de hosting, FTP, cPanel y bases de datos deben almacenarse **siempre en documentos con acceso restringido**, nunca en archivos compartidos de manera abierta.

---

## 📅 Historial de versiones

| Versión | Fecha | Descripción |
|---------|-------|-------------|
| v1.0 | 05/03/2026 | Estructura inicial · Activación dominios y hosting |

---

## 👥 Equipo

Repositorio creado y mantenido por el equipo digital de **NLCC**.  
Para modificaciones a esta estructura, coordinar con el responsable de sistemas.

---

*NLCC · Importación & Exportación · Argentina · 2026*
