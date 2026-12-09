# CAPSTONE 002D – Grupo 1 · Connectboard
 
Repositorio del proyecto semestral de la asignatura **Capstone (PTY4614)**, Duoc UC, sede San Andrés. Contiene la documentación de cada fase y el código del producto que desarrollamos: **Connectboard**.
 
## El proyecto
 
**Connectboard** es una aplicación móvil de comunidad universitaria para estudiantes de Duoc UC sede San Andrés. Su misión es generar comunidad y un entorno de interacción moderado dentro de la universidad, y facilitar la participación estudiantil mediante recordatorios de eventos y un tablón de anuncios.
 
**Descarga:** el APK de la versión 1.0.0 está en la sección [Releases](https://github.com/OscarUrraC/CAPSTONE_002D_G1_2026/releases/latest) del repositorio.
 
Funcionalidades de la versión 1.0.0:
 
- Registro e inicio de sesión con correo institucional `@duocuc.cl`, perfil con apodo opcional.
- Grupos de interés (crear, explorar, unirse, roles de moderador y colaborador).
- Feeds "Para Ti" y "Anuncios", publicaciones con fotos, "me gusta" y comentarios en hilos.
- Eventos con recordatorios push (1 día antes, 3 horas antes y al inicio).
- Moderación: reportes, filtro automático de texto e imágenes (OpenAI Moderation) con cola de revisión, sanciones, umbrales configurables e informe PDF.
## Equipo
 
| Integrante | Rol en el proyecto |
|---|---|
| Matías Colomer | Product Owner/Desarrollador |
| Oscar Urra | Scrum Master/Desarrollador |
| Javier Sanhueza | Desarrollador |
 
## Estructura del repositorio
 
```text
.
├── Fase 1/                          Definición del proyecto
│   ├── Evidencias Grupales/         Formativa, guía de la fase, planilla y presentación
│   └── Evidencias Individuales/     Autoevaluaciones y diarios de reflexión
├── Fase 2/                          Desarrollo del proyecto
│   ├── Evidencias Grupales/         Informe final, guía de desarrollo y planillas de evaluación
│   ├── Evidencias Individuales/     Diarios de reflexión
│   └── Evidencias Proyecto/
│       ├── Evidencias de documentación/   Product Vision, Documento de Diseño, backlog, Definition of Done,
│       │                                  plan de pruebas, evidencias de sprints y Manual Técnico
│       ├── Evidencias de Sistema/
│       │   ├── Base de datos/       Scripts SQL: esquema (01) y datos iniciales (02)
│       │   └── MVP/                 Código del producto
│       │       ├── app/             App móvil (React Native + Expo)
│       │       ├── backend/         API REST (Node.js + Express)
│       │       └── docker-compose.yml   Ejecución del backend con Docker
│       └── Presentación Proyecto.pdf
└── Fase 3/                          Cierre: reflexiones y autoevaluaciones individuales
```
 
En adelante, `<MVP>` se refiere a `Fase 2/Evidencias Proyecto/Evidencias de Sistema/MVP` y `<BD>` a `Fase 2/Evidencias Proyecto/Evidencias de Sistema/Base de datos`.
 
## Arquitectura
 
```text
App Android ──HTTPS/JSON──▶ Backend (Express, en Docker) ──▶ Supabase (PostgreSQL, Auth, Storage)
                                   │
                                   ├──▶ OpenAI Moderation API (texto e imágenes)
                                   └──▶ Expo Push API ──▶ Firebase Cloud Messaging ──▶ teléfono
```
 
| Capa | Tecnología |
|---|---|
| App | React Native, Expo SDK 57, React Navigation |
| Backend | Node.js 22, Express, JWT propio |
| Base de datos y archivos | Supabase (PostgreSQL con RLS, Storage) |
| Despliegue | Docker (Docker Compose en local; Railway en la demostración) |
| Compilación de la app | EAS Build (APK de Android) |
| Servicios externos | OpenAI Moderation API, Expo Push, Firebase Cloud Messaging |
 
El detalle (modelo de datos, diagramas UML y componentes) está en el Documento de Diseño.
 
## Cómo levantar el sistema
 
El procedimiento completo, con variables de entorno, configuración de Firebase y solución de problemas, está en el **Manual Técnico y de Despliegue**. Este es el resumen.
 
**Requisitos:** Git, Docker con Compose v2, Node.js 22 o superior, una cuenta de Supabase, una clave de API de OpenAI, una cuenta de Expo y un teléfono Android.
 
1. **Base de datos.** Crear un proyecto vacío en Supabase y ejecutar, en este orden, desde el SQL Editor:
   `<BD>/01_schema.sql` y `<BD>/02_seed.sql`.
2. **Variables del backend.** Desde `<MVP>`:
```bash
cp backend/.env.example backend/.env
```
 
   Completar `backend/.env` con la URL y las claves de Supabase (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`), `OPENAI_API_KEY` y un `JWT_SECRET` aleatorio.
3. **Backend.**
 
```bash
docker compose up -d --build
```
 
   Comprobación: `GET http://localhost:3000/auth/carreras` debe responder con la lista de carreras.
4. **App.** En `<MVP>/app`, crear `.env` a partir de `.env.example` con `EXPO_PUBLIC_API_URL` apuntando al backend, instalar la compilación de desarrollo en el teléfono y ejecutar:
 
```bash
npm install
npx expo start --dev-client -c
```
 
5. **Primer administrador.** Registrar un usuario desde la app y asignarle el rol en Supabase:
```sql
update perfil set rol_plataforma = 'administrador' where correo = 'correo@duocuc.cl';
```
 
> **Claves y secretos.** Los archivos `.env` y las claves de Supabase, OpenAI y Firebase no se suben al repositorio. Cada persona que despliegue el sistema debe usar las suyas. La clave `service_role` de Supabase solo va en el `.env` del backend.
 
### Instalar el APK (sin entorno de desarrollo)
 
1. Descargar `connectboard-1.0.0.apk` desde [Releases](https://github.com/OscarUrraC/CAPSTONE_002D_G1_2026/releases/latest) e instalarlo en un teléfono Android (hay que permitir la instalación de aplicaciones de orígenes desconocidos).
2. El APK apunta a un backend desplegado en Railway durante el periodo de prueba. **Si ese backend ya no está activo, la app no podrá iniciar sesión**: hay que levantar uno propio (pasos 1 a 3), recompilar con `EXPO_PUBLIC_API_URL` en `app/eas.json` (perfil `preview`) y ejecutar `npx eas-cli build --platform android --profile preview`.
 
### Despliegue en un servidor (Railway)
 
El backend incluye `Dockerfile` y puede desplegarse en cualquier servicio que ejecute contenedores. En Railway, las variables (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `OPENAI_API_KEY`, `JWT_SECRET`) se definen en el propio servicio; no hay que fijar `PORT`. El servicio no debe quedar inactivo, porque el planificador de recordatorios corre dentro del proceso del backend.
 
## Documentación
 
| Documento | Ubicación |
|---|---|
| Informe Final del Proyecto APT | `Fase 2/Evidencias Grupales/` |
| Product Vision, Documento de Diseño, plan de pruebas y Definition of Done | `Fase 2/Evidencias Proyecto/Evidencias de documentación/` |
| Product Backlog priorizado y evidencias de sprints | `Fase 2/Evidencias Proyecto/Evidencias de documentación/` |
| Manual Técnico y de Despliegue | `Fase 2/Evidencias Proyecto/Evidencias de documentación/Manual Técnico/` |
| Esquema SQL y datos iniciales | `<BD>/` |
| Presentación final | `Fase 2/Evidencias Proyecto/Presentación Proyecto.pdf` |
 
## Limitaciones conocidas
 
- El registro exige un correo `@duocuc.cl`, pero no verifica que la persona sea la dueña del correo.
- Solo se desarrolló y probó la versión Android.
- El backend debe ejecutarse en una sola instancia (cada instancia corre su propio planificador de recordatorios).
- La compilación independiente (APK) exige que el backend use HTTPS y que la URL no termine en `/`.
- El plan de pruebas está documentado, pero no se ejecutó completo; las pruebas realizadas fueron manuales (API y dispositivo), sin pruebas automatizadas.
- El JWT dura 7 días y no puede revocarse individualmente (solo rotando `JWT_SECRET`).
- La cuenta de demostración y las claves de prueba no forman parte del repositorio: cada instalación debe crear las suyas.
