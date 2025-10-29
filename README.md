# Directorio Empresarial

Este repositorio es para el desarrollo de la plataforma **Directorio Empresarial**, donde empresas y proveedores pueden registrarse, publicar requisiciones y consultar el directorio.

## Estructura de carpetas

Directorio/
├── backend/ # Código Flask (API, endpoints, modelos)
├── frontend/ # Código Vue (componentes, vistas, assets)
└── docs/ # Documentación y guías

## Flujo de trabajo con Git

### Ramas principales
- **main** → Rama estable, solo código probado
- **dev** → Rama de integración, donde se fusionan los cambios de todos
- **feature/nombre-tarea** → Ramas individuales para cada desarrollador

### Crear rama feature (para trabajar en tu tarea)
```bash
git checkout dev
git pull origin dev
git checkout -b feature/mi-tarea
