# 🌍 GeoVisor Pro

Plataforma SIG web — Leaflet + Supabase. Importa Excel, KML, GeoJSON y GPX; dibuja en el mapa, filtra atributos, hace dissolve y spatial join.

---

## 📁 Estructura del proyecto

```
geovisor-pro/
├── index.html              ← HTML principal (solo estructura)
├── vercel.json             ← Config de despliegue
├── .gitignore              ← Excluye config.js de Git
│
├── css/
│   └── main.css            ← Todos los estilos
│
└── js/
    ├── config.js           ← 🔒 CREDENCIALES (en .gitignore, no subir)
    ├── config.example.js   ← Plantilla de credenciales
    ├── state.js            ← Estado global, constantes, helpers
    ├── auth.js             ← Login / registro / logout
    ├── projects.js         ← Gestión de proyectos
    ├── map.js              ← Mapa Leaflet + capas base
    ├── layers.js           ← Carga y renderizado de capas
    ├── import.js           ← Importar Excel/KML/GeoJSON/GPX
    ├── selection.js        ← Seleccionar/unir/eliminar features
    ├── edit.js             ← Agregar puntos, editar atributos
    ├── draw.js             ← Dibujar polígonos y marcadores
    ├── geoprocess.js       ← Dissolve + Spatial Join (QGIS-style)
    ├── filters.js          ← Filtros por atributos + texto libre
    ├── export.js           ← Exportar GeoJSON
    └── ui.js               ← Paneles, acordeón, inicialización
```

---

## 🔑 Configurar credenciales

```bash
# 1. Copia la plantilla
cp js/config.example.js js/config.js

# 2. Edita js/config.js con tus valores de Supabase
```

```js
// js/config.js
const SUPABASE_URL = "https://lxltcvyvaqjzurkhmofy.supabase.co";
const SUPABASE_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imx4bHRjdnl2YXFqenVya2htb2Z5Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzE0MzE5NzMsImV4cCI6MjA4NzAwNzk3M30.kPbL411NRr-AVytTycnKz382eqd62XT-m6bdDfds0lA";

```

> ⚠️ `js/config.js` está en `.gitignore` — nunca se sube a Git.

---

## 🚀 Desplegar en Vercel

### Opción A — CLI

```bash
npm i -g vercel
cd geovisor-pro
vercel --prod
```

### Opción B — GitHub + Vercel Dashboard

1. Sube a GitHub (sin `config.js`, que está en `.gitignore`)
2. Entra a [vercel.com/new](https://vercel.com/new) e importa el repositorio
3. **IMPORTANTE:** En Vercel agrega las variables de entorno:
   - No aplica para sitio estático — copia `config.js` directamente al servidor
   - O usa la Opción C ↓

### Opción C — Variables de entorno en Vercel (avanzado)

Para no tener `config.js` en el servidor, agrega en Vercel → Settings → Environment Variables:
```
SUPABASE_URL = https://tu-proyecto.supabase.co
SUPABASE_KEY = tu-anon-key
```
Y modifica `index.html` para inyectarlas con un build step.

### Opción D — Drag & Drop

Arrastra la carpeta a [vercel.com/new](https://vercel.com/new) (incluye `config.js` manualmente).

---

## 🗄️ Base de datos Supabase

```sql
-- Proyectos
create table projects (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users not null,
  name text not null,
  description text,
  created_at timestamptz default now()
);

-- Capas
create table layers (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects on delete cascade,
  user_id uuid references auth.users not null,
  name text not null,
  geojson jsonb,
  color text default '#f59e0b',
  visible boolean default true,
  source_type text,
  feature_count integer default 0,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Row Level Security
alter table projects enable row level security;
alter table layers   enable row level security;
create policy "own projects" on projects for all using (auth.uid() = user_id);
create policy "own layers"   on layers   for all using (auth.uid() = user_id);
```

---

## ✨ Funcionalidades

| Módulo | Archivo | Descripción |
|---|---|---|
| Auth | `auth.js` | Login, registro, logout con Supabase |
| Proyectos | `projects.js` | CRUD de proyectos multi-capa |
| Mapa | `map.js` | Leaflet + 6 capas base guardadas en localStorage |
| Capas | `layers.js` | Carga, estilo, visibilidad |
| Importar | `import.js` | Excel, CSV, KML, GeoJSON, GPX |
| Selección | `selection.js` | Click para seleccionar, unir, eliminar |
| Edición | `edit.js` | Agregar puntos, editar atributos |
| Dibujo | `draw.js` | Polígonos y marcadores con Leaflet-Draw |
| Geoproceso | `geoprocess.js` | Dissolve y Spatial Join |
| Filtros | `filters.js` | 14 operadores + búsqueda libre de texto |
| Exportar | `export.js` | GeoJSON por capa o proyecto completo |
