# 🚀 Guía de Despliegue - Sistema de Votaciones

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:
- **Docker Desktop** (incluye Docker y Docker Compose)
- **Git** (para clonar el repositorio si es necesario)

### Verificar instalación
```powershell
docker --version
docker-compose --version
```

---

## 🔧 Pasos de Despliegue

### 1️⃣ Configurar Variables de Entorno

Desde la carpeta raíz del proyecto (`Votaciones/`):

```powershell
# Copiar el archivo de ejemplo
Copy-Item .env.example .env
```

Abrir el archivo `.env` y cambiar los valores:

```env
# Variables de Base de Datos
DB_PASSWORD=TuPasswordSeguro123!
DB_NAME=votaciones
DB_USER=postgres

# Variables de Backend
JWT_SECRET=tu-clave-secreta-muy-larga-y-segura-aqui
```

> ⚠️ **IMPORTANTE**: Cambia `DB_PASSWORD` y `JWT_SECRET` por valores seguros.

---

### 2️⃣ Construir y Levantar los Contenedores

Desde la carpeta raíz del proyecto:

```powershell
docker-compose up -d --build
```

Este comando:
- 📦 Construye las imágenes del backend y frontend
- 🚀 Inicia los 3 contenedores (Base de datos, Backend, Frontend)
- ⏱️ Tarda aproximadamente 3-5 minutos la primera vez

---

### 3️⃣ Verificar que Todo Esté Funcionando

```powershell
# Ver el estado de los contenedores
docker-compose ps
```

Deberías ver algo como:
```
NAME                  STATUS
VotacionesDB          Up (healthy)
VotacionesBackend     Up
VotacionesFrontend    Up
```

```powershell
# Ver los logs en tiempo real
docker-compose logs -f
```

Presiona `Ctrl + C` para salir de los logs.

---

### 4️⃣ Acceder a la Aplicación

Una vez que los contenedores estén corriendo:

| Servicio | URL | Descripción |
|----------|-----|-------------|
| **Frontend** | http://localhost | Aplicación web principal |
| **Backend API** | http://localhost:4200 | API REST |
| **Swagger Docs** | http://localhost:4200/docs | Documentación de la API |

> 💡 **Nota**: El frontend está en el puerto 80, así que solo necesitas poner `localhost` en el navegador.

---

## 📊 Comandos Útiles

### Ver logs de un servicio específico
```powershell
# Logs del backend
docker-compose logs -f backend

# Logs del frontend
docker-compose logs -f frontend

# Logs de la base de datos
docker-compose logs -f db
```

### Detener la aplicación
```powershell
docker-compose down
```

### Reiniciar un servicio
```powershell
# Reiniciar solo el backend
docker-compose restart backend

# Reiniciar todo
docker-compose restart
```

### Ver estado de los contenedores
```powershell
docker-compose ps
```

### Acceder a la base de datos
```powershell
docker-compose exec db psql -U postgres -d votaciones
```

### Ejecutar comandos en el backend
```powershell
# Ejemplo: ejecutar migraciones
docker-compose exec backend npm run migration:run

# Ejemplo: ejecutar seeds
docker-compose exec backend npm run seed
```

---

## 🔄 Actualizar la Aplicación

Si haces cambios en el código:

```powershell
# Reconstruir y reiniciar
docker-compose up -d --build

# O si solo cambiaste un servicio
docker-compose up -d --build backend
```

---

## 🗑️ Eliminar Todo (Incluyendo Datos)

> ⚠️ **CUIDADO**: Esto eliminará todos los datos de la base de datos.

```powershell
# Detener y eliminar contenedores, redes y volúmenes
docker-compose down -v
```

---

## 🐛 Solución de Problemas

### ❌ Error: "Puerto 80 ya está en uso"

**Solución**: Detén otros servicios que usen el puerto 80 o cambia el puerto en `docker-compose.yaml`:

```yaml
frontend:
  ports:
    - '8080:80'  # Cambia 80 por 8080
```

Luego accede en: http://localhost:8080

---

### ❌ Error: "Puerto 4200 ya está en uso"

**Solución**: Detén otros servicios o cambia el puerto del backend:

```yaml
backend:
  ports:
    - '4300:4200'  # Cambia el primer número
```

---

### ❌ Backend no se conecta a la base de datos

**Verificar**:
1. Que el contenedor de la DB esté corriendo: `docker-compose ps`
2. Ver los logs: `docker-compose logs db`
3. Verificar credenciales en el archivo `.env`

**Solución**:
```powershell
# Reiniciar todo
docker-compose down
docker-compose up -d
```

---

### ❌ Frontend muestra página en blanco

**Verificar**:
1. Ver logs del frontend: `docker-compose logs frontend`
2. Ver logs del backend: `docker-compose logs backend`
3. Verificar que el backend esté respondiendo: http://localhost:4200/docs

**Solución**:
```powershell
# Reconstruir el frontend
docker-compose up -d --build frontend
```

---

### 🔄 Empezar desde cero

Si algo está muy roto:

```powershell
# Eliminar todo
docker-compose down -v

# Limpiar imágenes (opcional)
docker system prune -a

# Volver a construir
docker-compose up -d --build
```

---

## 📦 Estructura de Contenedores

```
┌─────────────────────────────────────────────┐
│        Red: votaciones-network              │
│                                             │
│  ┌──────────────┐  ┌──────────────┐        │
│  │   Frontend   │  │   Backend    │        │
│  │   (Nginx)    │──│   (NestJS)   │        │
│  │   Port: 80   │  │   Port: 4200 │        │
│  └──────────────┘  └──────┬───────┘        │
│                            │                │
│                     ┌──────┴───────┐        │
│                     │   Database   │        │
│                     │  (PostgreSQL)│        │
│                     │  Port: 5432  │        │
│                     └──────────────┘        │
└─────────────────────────────────────────────┘
```

---

## ✅ Checklist de Despliegue

- [ ] Docker Desktop instalado y corriendo
- [ ] Archivo `.env` creado y configurado
- [ ] Ejecutado `docker-compose up -d --build`
- [ ] Verificado estado con `docker-compose ps`
- [ ] Frontend accesible en http://localhost
- [ ] Backend accesible en http://localhost:4200
- [ ] Swagger Docs accesible en http://localhost:4200/docs

---

## 📞 Soporte

Si tienes problemas:
1. Revisa los logs: `docker-compose logs -f`
2. Verifica el estado: `docker-compose ps`
3. Consulta la sección de **Solución de Problemas** arriba

---

¡Tu aplicación está lista! 🎉
