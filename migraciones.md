# 1. Comprensión Teórica: Migraciones en Django

### • ¿Qué es una migración en Django?
Una migración es un archivo de código Python autogenerado por Django que actúa como un "sistema de control de versiones" para la base de datos. Su función principal es propagar los cambios que realizas en tus modelos (agregar campos, crear tablas, eliminar columnas) hacia el esquema físico de la base de datos, manteniendo ambos elementos sincronizados.

---

### • ¿Qué problema soluciona respecto a los cambios en los modelos?
Soluciona el problema de la **automatización y la consistencia**. Antes de las migraciones, cada vez que un desarrollador modificaba un modelo, tenía que escribir manualmente scripts SQL (`ALTER TABLE`, `CREATE TABLE`) para actualizar la base de datos, lo cual era propenso a errores humanos, tedioso y difícil de replicar en los entornos de producción o en los computadores de otros miembros del equipo. Las migraciones automatizan este proceso de forma segura y estandarizada.

---

### • ¿Por qué no basta con modificar el archivo models.py directamente sin hacer migraciones?
Porque el archivo `models.py` es exclusivo del entorno de **Python**, mientras que la base de datos es un sistema independiente (como PostgreSQL, MySQL o SQLite) que solo entiende lenguaje **SQL**. 

Modificar `models.py` solo cambia la definición lógica del objeto en tu código. Si no ejecutas las migraciones (`makemigrations` y `migrate`), Django no generará ni ejecutará las instrucciones SQL necesarias para crear o modificar las tablas reales. Como resultado, al intentar consultar o guardar datos, el sistema arrojará un error porque la base de datos no tendrá la estructura que el código Python espera encontrar.

---

# Conexión a PostgreSQL con Docker

## docker-compose.yml

Se creó un archivo `docker-compose.yml` en la raíz del proyecto con los siguientes servicios:

### Servicio: PostgreSQL

| Variable | Valor |
|---|---|
| Imagen | `postgres:16` |
| Contenedor | `postgres_m7_l4` |
| Base de datos | `django_db` |
| Usuario | `django_user` |
| Contraseña | `django_pass` |
| Puerto host | `5432` |

### Servicio: pgAdmin

| Variable | Valor |
|---|---|
| Imagen | `dpage/pgadmin4:latest` |
| Contenedor | `pgadmin_m7_l4` |
| Email | `admin@admin.com` |
| Contraseña | `admin` |
| Puerto host | `5050` → puerto 80 del contenedor |

## Iniciar contenedores

```bash
docker compose up -d
```

## Configuración de Django (`config/settings.py`)

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "django_db",
        "USER": "django_user",
        "PASSWORD": "django_pass",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

## Instalación del adaptador PostgreSQL

```bash
pip install psycopg2-binary
```

## Acceso a pgAdmin

1. Abrir en el navegador: `http://localhost:5050`
2. Iniciar sesión con:
   - **Email:** `admin@admin.com`
   - **Contraseña:** `admin`
3. Agregar un nuevo servidor:
   - **Name:** `Django DB`
   - **Host:** `postgres` (nombre del servicio en la red Docker)
   - **Port:** `5432`
   - **Username:** `django_user`
   - **Password:** `django_pass`

## Superusuario admin de Django

| Campo | Valor |
|---|---|
| Username | `admin` |
| Email | `admin@admin.com` |
| Password | `admin123` |

---

# 2. Crear y aplicar migraciones

## a) Modelo inicial

Se creó el modelo `Libro` en `principal/models.py` con los campos `titulo`, `autor` y `fecha_publicacion`. Luego se agregó el campo `isbn`:

```python
class Libro(models.Model):
    titulo = models.CharField(max_length=100)
    autor = models.CharField(max_length=100)
    fecha_publicacion = models.DateField(null=True, blank=True)
    isbn = models.CharField(max_length=13, unique=True, null=True, blank=True)
```

---

## b) Comandos ejecutados

### `python manage.py makemigrations`

**¿Qué hace?** Examina los modelos definidos en `models.py` y los compara con el estado actual de los archivos de migración. Si detecta cambios (nuevos modelos, campos agregados, modificados o eliminados), genera un archivo Python en la carpeta `migrations/` con las operaciones necesarias para sincronizar la base de datos. **No modifica la base de datos**, solo crea el plano de los cambios.

Salida al agregar el modelo `Libro` con el campo `isbn`:

```
Migrations for 'principal':
  principal/migrations/0001_initial.py
    + Create model Libro
```

### `python manage.py migrate`

**¿Qué hace?** Lee los archivos de migración pendientes y ejecuta las sentencias SQL correspondientes (`CREATE TABLE`, `ALTER TABLE`, etc.) sobre la base de datos real. También actualiza la tabla `django_migrations` para llevar un registro de qué migraciones se han aplicado.

Salida al aplicar la migración del modelo `Libro`:

```
Operations to perform:
  Apply all migrations: principal
Running migrations:
  Applying principal.0001_initial... OK
```

---

## c) Verificación desde el shell de Django

```python
from principal.models import Libro
# Ver campos del modelo
[c.name for c in Libro._meta.get_fields()]
# Resultado: ['id', 'titulo', 'autor', 'fecha_publicacion', 'isbn']
```

```bash
python manage.py showmigrations principal
```

Salida:
```
principal
 [X] 0001_initial
```

El `[X]` indica que la migración ya fue aplicada.

---

# 3. Aplicar migraciones existentes

## a) Eliminar el archivo de migración (fines pedagógicos)

```bash
# Primero se marca la migración como no aplicada en la BD (sin borrar la tabla)
python manage.py migrate principal zero --fake

# Se elimina el archivo de migración
rm principal/migrations/0001_initial.py
```

## b) Re-ejecutar makemigrations y migrate

```bash
python manage.py makemigrations principal
```

Salida:
```
Migrations for 'principal':
  principal/migrations/0001_initial.py
    + Create model Libro
```

```bash
python manage.py migrate principal
```

Salida:
```
Operations to perform:
  Apply all migrations: principal
Running migrations:
  Applying principal.0001_initial... OK
```

## c) ¿Qué sucede si no aplicas una migración pendiente?

Después de ejecutar `makemigrations`, el archivo de migración está creado pero **no aplicado** en la base de datos. `showmigrations` lo muestra con `[ ]` (pendiente):

```
principal
 [ ] 0001_initial
```

Si intentas usar el modelo en este estado (sin migrar):

```python
from principal.models import Libro
Libro.objects.count()
```

Obtienes un error porque la tabla no existe en la base de datos:

```
ProgrammingError: relation "principal_libro" does not exist
```

**Conclusión:** La base de datos y el código Python se desincronizan. El modelo existe en Django pero su tabla no existe físicamente en la BD, por lo que cualquier consulta o inserción falla.

---

# 4. Revisión de estado (Opcional)

## Comando `showmigrations`

```bash
python manage.py showmigrations
```

Muestra el estado de **todas** las migraciones de todas las apps del proyecto:

```
admin
 [X] 0001_initial
 [X] 0002_logentry_remove_auto_add
 [X] 0003_logentry_add_action_flag_choices
auth
 [X] 0001_initial
 [X] 0002_alter_permission_name_max_length
 [X] 0003_alter_user_email_max_length
 [X] 0004_alter_user_username_opts
 [X] 0005_alter_user_last_login_null
 [X] 0006_require_contenttypes_0002
 [X] 0007_alter_validators_add_error_messages
 [X] 0008_alter_user_username_max_length
 [X] 0009_alter_user_last_name_max_length
 [X] 0010_alter_group_name_max_length
 [X] 0011_update_proxy_permissions
 [X] 0012_alter_user_first_name_max_length
contenttypes
 [X] 0001_initial
 [X] 0002_remove_content_type_name
principal
 [X] 0001_initial
sessions
 [X] 0001_initial
```

### Interpretación

| Símbolo | Significado |
|---|---|
| `[X]` | Migración ya aplicada en la base de datos |
| `[ ]` | Migración pendiente (no aplicada) |

### Ver una app específica

```bash
python manage.py showmigrations
```

Salida:
```
principal
 [X] 0001_initial
```

### ¿Para qué sirve?

- **Diagnóstico:** Saber si hay migraciones sin aplicar antes de hacer deploy.
- **Solución de problemas:** Identificar migraciones faltantes o conflictos entre entornos.
- **Trazabilidad:** Llevar control de qué cambios de esquema se han ejecutado en cada base de datos (desarrollo, staging, producción).

### ¿Cómo sabe Django qué migraciones ya se aplicaron?

Django mantiene una tabla interna llamada `django_migrations` en la base de datos donde registra:

| campo | ejemplo |
|---|---|
| `app` | `principal` |
| `name` | `0001_initial` |
| `applied` | `2026-07-03 00:52:00` |

Cada vez que ejecutas `migrate`, Django:
1. Consulta la tabla `django_migrations` para ver qué ya está aplicado.
2. Compara con los archivos de migración en disco.
3. Ejecuta solo las migraciones faltantes.
4. Agrega el registro correspondiente en `django_migrations`.



#Enlace git https://github.com/kandylorena/actividad_m7_l4.git
