# Sistema de Asistencia ARCUMBRAL

Sistema web del **I.E.S. N° 11 – Jujuy** para administrar cursos, materias, profesores y alumnos, registrar presentes e inasistencias y descargar informes de asistencia.

Hecho con **PHP + MySQL** (backend en `api/`) y **HTML + JavaScript** (pantallas), sin frameworks. Los PDF se generan con la librería FPDF incluida en `lib/`.

---

## 1. Funciones principales

- Gestión de **cursos, profesores, materias (con horarios) y alumnos**.
- Tres roles con permisos distintos: **administrador**, **profesor** y **alumno**.
- **Asistencia por WiFi del instituto**: el alumno marca presente desde su celular si está conectado a la red del instituto y hay clase de su curso en ese horario.
- **Asistencia manual** por parte del profesor (presente o inasistencia), solo en sus propias materias.
- **Un alumno = un celular**: evita que alguien marque presente por otro compañero.
- Historial con filtros (materia, fechas, alumno), exportación a **CSV** y a **PDF**.
- El alumno ve su propia asistencia y descarga su informe en PDF.

## 2. Qué puede hacer cada rol

| Rol | Puede |
|---|---|
| **Administrador** | Gestionar cursos, profesores, materias y alumnos; configurar la red WiFi en Ajustes; liberar celulares; ver Historial y PDF. **No toma asistencia.** |
| **Profesor** | Tomar asistencia de sus materias (presente / inasistencia), repetirla, ver Historial y PDF de sus materias. |
| **Alumno** | Marcar presente por WiFi, ver sus asistencias y descargar su PDF. |

## 3. Requisitos

- PHP 7.4 o superior (el hosting actual usa PHP con MariaDB).
- MySQL o MariaDB.
- Apache (o un hosting PHP como InfinityFree).
- Para probar en la computadora: **XAMPP**.

## 4. Instalación nueva con XAMPP

1. Copiar la carpeta del proyecto en `C:\xampp\htdocs\`.
2. Iniciar **Apache** y **MySQL** desde el panel de XAMPP.
3. Entrar en `http://localhost/phpmyadmin` y crear una base llamada `sia` (cotejamiento `utf8mb4_general_ci`).
4. Seleccionar `sia` → pestaña **Importar** → elegir `sql/sia.sql`.
5. Revisar `api/config.php`. En XAMPP normalmente es:

   ```php
   const DB_HOST = 'localhost';
   const DB_NAME = 'sia';
   const DB_USER = 'root';
   const DB_PASS = '';
   ```
6. Abrir `http://localhost/Sistema-de-Asistencia-2026-Arcumbral/login.html`.

Usuario administrador inicial: `admin`. Su contraseña inicial figura en la base de instalación y **hay que cambiarla en el primer ingreso**.

> ⚠️ `sql/sia.sql` es solo para instalación nueva: contiene `DROP TABLE` y **borra los datos** si se importa sobre una base en uso.

## 5. Subir o actualizar en el hosting (InfinityFree)

**Antes de empezar:** exportar la base desde phpMyAdmin (base → **Exportar** → **Continuar**).

1. Subir los archivos del proyecto a la carpeta `htdocs` con el File Manager o FileZilla, reemplazando los existentes.
2. **No subir ni pisar `api/config.php`**: el del hosting tiene los datos reales de la base.
3. Subir también `.htaccess` (archivo oculto que protege carpetas sensibles).
4. No hace falta subir `.git`, `.gitignore`, `README.md` ni la carpeta `sql/`.
5. Si se actualiza una instalación existente, ejecutar **una sola vez** `sql/actualizar_dispositivos.sql` en phpMyAdmin (pestaña **SQL**). No borra datos.
6. Probar con **Ctrl + F5** para no ver archivos viejos guardados por el navegador.

Si aparece *"Error interno del servidor"* al iniciar sesión, casi siempre falta ejecutar `actualizar_dispositivos.sql` o hay un archivo viejo de `api/`.

## 6. Uso del sistema

### Administrador (carga inicial)

1. **Cursos**: año, división y carrera.
2. **Profesores**: se crea su usuario con su DNI.
3. **Materias**: curso, profesor y horarios (el sistema avisa si se pisan).
4. **Alumnos**: código (DNI o legajo), nombre y curso. Se crea su usuario; la contraseña inicial es su código y el sistema le pide cambiarla.
5. **Ajustes**: conectado al WiFi del instituto, presionar **Agregar mi IP actual** y **Guardar**.

Las listas de alumnos, materias, profesores y cursos se muestran ordenadas alfabéticamente.

### Alumno: marcar presente

1. Conectarse al WiFi del instituto.
2. Iniciar sesión y abrir **Mi asistencia**. Se registra el presente si hay una clase de su curso en ese momento (se acepta hasta 10 minutos antes del inicio y hasta el final de la clase).
3. Si hay dos clases seguidas, tiene prioridad la que ya empezó.

### Profesor: tomar asistencia

1. Entrar en **Tomar asistencia**, elegir **carrera** y **materia**.
2. Por cada alumno: **Marcar presente** o **Marcar inasistencia** (pide confirmación).
3. **Quitar**: borra el registro de ese alumno de hoy para poder marcarlo de nuevo.
4. **Volver a tomar asistencia de hoy**: borra todos los registros de hoy de esa materia (pide confirmación). Si el alumno tiene la página abierta con WiFi, puede volver a marcarse solo.

Hay un registro por alumno, materia y día; por eso se necesita *Quitar* o *Volver a tomar* para repetirlo.

### Historial y PDF

1. Abrir **Historial**, elegir materia, fechas y opcionalmente un alumno, y presionar **Filtrar**.
2. **CSV** descarga la tabla; **PDF** descarga `informe-asistencia.pdf` con presentes, inasistencias y porcentaje por alumno.
3. El alumno descarga su propio PDF desde su pantalla.

## 7. Un alumno = un celular

- La primera vez que un alumno marca presente por WiFi, su celular queda **vinculado** a su cuenta.
- Un celular vinculado **no puede iniciar sesión con la cuenta de otro alumno**.
- Un mismo celular no puede entrar con **dos cuentas de alumno distintas en 24 horas**.
- Una cuenta vinculada **no puede marcar presente desde otro celular** (sí puede ver su panel y bajar su PDF).
- Si el alumno cambia de celular o el vínculo es erróneo: el administrador va a **Alumnos → Liberar celular**.

**Limitaciones:** el sistema identifica el celular con una cookie del navegador, **no con la MAC** (una página web no puede leer la MAC). Usar modo incógnito o borrar los datos del navegador cuenta como celular nuevo. Detiene la trampa común entre compañeros, no a alguien con conocimientos técnicos. Se recomienda que cada alumno cambie su contraseña en el primer ingreso.

**Reiniciar vínculos (por ejemplo, después de pruebas):** en phpMyAdmin → SQL:

```sql
DELETE FROM dispositivos;
DELETE FROM dispositivo_logins;
```

No borra alumnos ni contraseñas.

## 8. Copias de seguridad y seguridad

- Exportar la base desde phpMyAdmin periódicamente.
- Guardar una copia de los archivos antes de actualizar.
- Cambiar las contraseñas iniciales (incluida la del administrador).
- **No subir `api/config.php` al repositorio** (está en `.gitignore`) ni compartir credenciales.
- No subir a repositorios públicos copias de la base con datos personales de alumnos.
- Probar los cambios con datos de prueba antes de usarlos en clase.

## 9. Estructura

```text
Sistema-de-Asistencia-2026-Arcumbral/
├── api/            Backend PHP (login, asistencia, CRUD, PDF, ajustes)
├── css/            Estilos
├── js/             Lógica de cada pantalla
├── lib/fpdf19/     Librería para generar PDF
├── sql/
│   ├── sia.sql                      Instalación nueva (borra datos)
│   └── actualizar_dispositivos.sql  Actualización sin borrar datos
├── index.html, login.html, alumno.html, asistencia.html,
│   historial.html, registro.html, cursos.html, materias.html,
│   profesores.html, ajustes.html
├── .htaccess
└── README.md
```

## Repositorio

https://github.com/Franyur95/Sistema-de-Asistencia-2026-Arcumbral

**Sistema de Asistencia ARCUMBRAL – I.E.S. N° 11, Jujuy**