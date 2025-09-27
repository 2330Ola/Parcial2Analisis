# Panadería API

API REST para gestión de productos de una panadería desarrollada con FastAPI y PostgreSQL.

## Características

- ✅ CRUD completo para productos
- ✅ Validaciones robustas de datos
- ✅ Manejo de errores mejorado
- ✅ Tests comprehensivos
- ✅ Dockerizado con PostgreSQL
- ✅ Documentación automática con Swagger

## Estructura del Proyecto

```
panaderia-api/
├── app/
│   ├── __init__.py
│   ├── main.py          # Aplicación principal
│   ├── models.py        # Modelos de SQLAlchemy
│   ├── schemas.py       # Esquemas de Pydantic
│   ├── crud.py          # Operaciones de base de datos
│   ├── routes.py        # Endpoints de la API
│   └── database.py      # Configuración de base de datos
├── tests/
│   └── test_productos.py # Tests unitarios
├── docker-compose.yml   # Configuración de Docker
├── Dockerfile          # Imagen de la aplicación
└── requirements.txt    # Dependencias
```

## Modelo de Datos

### Producto
- `id`: Identificador único (autoincremental)
- `nombre`: Nombre del producto (máx. 150 caracteres)
- `sku`: Código único del producto (3-20 caracteres, solo mayúsculas y números)
- `categoria`: Categoría del producto (máx. 50 caracteres)
- `precio_unitario`: Precio en decimales (máx. 999,999.99)
- `stock`: Cantidad en inventario (no negativo)
- `disponible`: Estado de disponibilidad (booleano)
- `fecha_registro`: Timestamp de creación
- `fecha_actualizacion`: Timestamp de última actualización

## Endpoints

### Productos
- `GET /api/v1/productos/` - Listar productos (con filtros opcionales)
- `POST /api/v1/productos/` - Crear producto
- `GET /api/v1/productos/{id}` - Obtener producto por ID
- `PUT /api/v1/productos/{id}` - Actualizar producto
- `DELETE /api/v1/productos/{id}` - Eliminar producto

### Parámetros de consulta para listar productos:
- `skip`: Número de registros a omitir (default: 0)
- `limit`: Número máximo de registros (default: 100)
- `categoria`: Filtrar por categoría (búsqueda parcial)

## Instalación y Uso

### Con Docker (Recomendado)

1. Clonar el repositorio
2. Ejecutar con Docker Compose:
```bash
docker-compose up --build
```

La API estará disponible en `http://localhost:8000`

### Desarrollo Local

1. Instalar dependencias:
```bash
pip install -r requirements.txt
```

2. Configurar base de datos PostgreSQL

3. Ejecutar la aplicación:
```bash
uvicorn app.main:app --reload
```

## Documentación

Una vez ejecutada la aplicación, la documentación interactiva estará disponible en:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Tests

Ejecutar tests:
```bash
pytest tests/
```

## Validaciones Implementadas

- SKU único y formato válido (solo mayúsculas y números)
- Nombre no vacío
- Precio positivo y dentro del rango permitido
- Stock no negativo
- Manejo de errores para operaciones CRUD
- Validaciones de campos opcionales en actualizaciones

## Tecnologías Utilizadas

- **FastAPI**: Framework web moderno y rápido
- **SQLAlchemy**: ORM para Python
- **PostgreSQL**: Base de datos relacional
- **Pydantic**: Validación de datos
- **Docker**: Containerización
- **pytest**: Framework de testing

