# Sprint 3 - Documentación Maestro & Entregables

En este Sprint final nos centramos en concluir y pulir la implementación del producto.

---

## 1. Resumen de Criterios y Pesos de Evaluación
Para asegurar la nota completa, cada sección debe cumplir con el peso asignado en la rúbrica:

| Entregable | Peso en la Nota (%) |
| :--- | :---: |
| **Caso de Negocio** | 10% |
| **Resultados Pruebas de Usabilidad** | 20% | 
| **Manual de Usuario** | 20% | 
| **Despliegue de la Aplicación** | 10% | 
| **Desarrollo Producto Final** | 20% | 
| **Presentación** | 20% |

---

## 2. Repositorio de Ceremonias y Gestión
**Evidencias del Sprint:** 
[Evidencias Ceremonias Sprint 3](https://github.com/COLE-CO/conexia/wiki/Evidencias-de-las-Ceremonias#ceremonias-sprint-3)

**Gestión del Backlog:**
[Backlog al día](https://github.com/orgs/COLE-CO/projects/4/views/1)

---

## 3. Tercera versión (final) del Caso de Negocio
*Ubicación: Actualizar en la Wiki el documento con la estructura que se detalla en el "Esquema del Caso de Negocio" y finalizar todas las secciones.*

### Sección 6. Viabilidad del Proyecto
* **Análisis:** [Insertar análisis que demuestre si el proyecto es viable técnica y operativamente según la información presentada].
* **Conclusión:** [Insertar conclusión del Caso de Negocio, asegurando que sea coherente con el análisis de viabilidad y costo-beneficio del proyecto].

---

## 4. Resultados Pruebas de Usabilidad
*Ubicación: Ejecutar las pruebas con los usuarios finales que van a utilizar el sistema, usando como referencia el "Protocolo Pruebas de Usabilidad" planeado durante el pasado Sprint 2.*

### Ejecución de pruebas de usabilidad
* **Protocolo:**
  * ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?
  * ¿Se reclutaron y utilizaron participantes que representen al público objetivo definido?
  * ¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo?
* **Resultado:**
  * ¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)?
  * ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes?

> **Nota sobre ajustes de UI:** En base a los resultados, determinar si se deben hacer ajustes a la interfaz gráfica. Si los ajustes necesarios son sencillos, deben ser aplicados antes de la entrega final; si su complejidad es muy alta, deben planearse en una o más historias de usuario para un hipotético Sprint 4.

---

## 5. Manual de Usuario
*Documentar la aplicación y su uso para sus respectivos tipos de usuarios finales. Puede ser un documento escrito, un video o estar incorporado en la interfaz gráfica. Debe ser completo e incluir elementos gráficos para guiar al usuario que se le entregará a los clientes.*

* **Enlace o Acceso al Manual:** [Insertar link o descripción de acceso aquí]

### Validación de la Guía
* [ ] ¿El manual explica de forma clara, paso a paso, cómo utilizar las funciones principales de la aplicación, con un lenguaje accesible para el público objetivo?
* [ ] ¿Incluye capturas de pantalla, ejemplos visuales o diagramas que facilitan la comprensión del uso de la app?

---

## 6. Despliegue de la Aplicación
*La aplicación debe estar desplegada en una nube pública ya sea de forma manual o automática, y el proceso debe estar documentado. Adjuntar el link a la aplicación en la Wiki y en el README.*

* **URL de la Aplicación:** [Conexia](https://appconexia.vercel.app/)
* **Documentación:** 
## Despliegue de Conexia

### Arquitectura

```
GitHub (monorepo)
        |
   ┌────┴────────────────────┐
   │                         │
Vercel                    EC2 (AWS Learner Lab)
(React + Vite)            (FastAPI + Nginx + SSL)
                               |
                          NeonDB (PostgreSQL)
```

| Componente | Servicio | URL |
|---|---|---|
| Frontend | Vercel | https://appconexia.vercel.app |
| Backend | AWS EC2 t3.micro | https://conexia.duckdns.org |
| Base de datos | NeonDB | PostgreSQL en la nube |
| SSL | Let's Encrypt + DuckDNS | Certificado gratuito |

---

### 1. Backend — AWS EC2

#### 1.1 Requisitos
- Instancia EC2 `t3.micro` con Ubuntu 22.04
- Elastic IP asociada a la instancia
- Puertos abiertos en el Security Group: `22`, `80`, `443`

#### 1.2 Configuración inicial

```bash
# Instalar uv
curl -Lsf https://astral.sh/uv/install.sh | sh

# Crear el entorno virtual con Python 3.12
uv venv /home/ubuntu/conexia/backend/.venv --python 3.12
source /home/ubuntu/conexia/backend/.venv/bin/activate

# Instalar dependencias
uv pip install -r requirements.txt
```

#### 1.3 Variables de entorno

Crear el archivo `.env` en `conexia/backend/`:

```env
DATABASE_URL=postgresql://...neon.tech/neondb
SECRET_KEY=...
CORS_ORIGINS=http://localhost:5173,https://appconexia.vercel.app
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-2
AWS_BUCKET_NAME=conexia-balances
RESEND_API_KEY=...
OPENAI_API_KEY=...
```

#### 1.4 Servicio systemd

Crear `/etc/systemd/system/conexia.service`:

```ini
[Unit]
Description=FastAPI Conexia Backend Service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/conexia/backend
EnvironmentFile=/home/ubuntu/conexia/backend/.env
ExecStart=/home/ubuntu/conexia/backend/.venv/bin/uvicorn src.main:app --host 127.0.0.1 --port 8000 --workers 2
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable conexia
sudo systemctl start conexia
```

#### 1.5 Nginx como reverse proxy

Crear `/etc/nginx/sites-available/conexia`:

```nginx
server {
    listen 80;
    server_name conexia.duckdns.org;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name conexia.duckdns.org;

    ssl_certificate /etc/letsencrypt/live/conexia.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/conexia.duckdns.org/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/conexia /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### 1.6 Certificado SSL

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d conexia.duckdns.org
```

El certificado se renueva automáticamente.

---

### 2. Frontend — Vercel

#### 2.1 Configuración en Vercel

1. Conectar el repositorio de GitHub en [vercel.com](https://vercel.com)
2. Configurar:
   - **Framework:** Vite
   - **Root Directory:** `frontend`
3. Agregar variable de entorno:
   - `VITE_API_URL` = `https://conexia.duckdns.org`

#### 2.2 Manejo de rutas SPA

Crear `frontend/vercel.json`:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

Esto evita errores 404 al recargar la página en cualquier ruta.

#### 2.3 CI/CD

Vercel despliega automáticamente con cada push a la rama `main`. No requiere configuración adicional.

---

### 3. Actualizar el backend

Cada vez que haya cambios en el backend:

```bash
cd /home/ubuntu/conexia
git pull origin main
source backend/.venv/bin/activate
uv pip install -r backend/requirements.txt
sudo systemctl restart conexia
```

---

### 4. Criterios de evaluación

**¿Está desplegada en una nube pública?**
Sí. El frontend está en Vercel y el backend en AWS EC2, ambos accesibles desde internet con HTTPS.

**¿Es el proceso mantenible y escalable?**
El frontend es completamente automático: cada push a `main` despliega sin intervención gracias a Vercel. El backend es manual por limitaciones del Learner Lab (las credenciales AWS expiran), pero el proceso está documentado y es reproducible. En cuanto a escalabilidad, el `t3.micro` es suficiente para el alcance actual; si se necesitara escalar, AWS permite cambiar el tipo de instancia sin reconfigurar nada más.

**¿Es el proceso seguro y resiliente a errores?**
- Las variables sensibles están en `.env` en el servidor, nunca en el código ni en el repositorio
- Nginx actúa como proxy: el puerto 8000 no está expuesto directamente a internet
- HTTPS con certificado Let's Encrypt en el backend y Vercel en el frontend
- `systemd` reinicia el servicio automáticamente si FastAPI falla (`Restart=always`)
- CORS configurado para aceptar peticiones solo desde el dominio de Vercel

---

## 7. Desarrollo de Código & Pruebas
* **Cumplimiento funcional:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 3 en el repositorio. ¿Las historias de usuario planeadas fueron implementadas correctamente?
* **Gestión técnica del desarrollo:** ¿Se usaron adecuadamente las herramientas de desarrollo como Git? ¿El repositorio contiene todo el código correspondiente al MVP?

### Casos de Prueba
* [ ] Casos de Prueba diseñados y ejecutados para el Sprint 3.
* [ ] Pruebas Automáticas de Software ejecutadas.

---

## 8. Sustentación
*La sustentación es de carácter obligatorio.*

### Para el Cliente
* Una review convencional tipo pitch donde se muestra el sprint goal, los avances y las deudas o elementos prometidos que quedaron pendientes.

### Para el Profesor (Estructura de la Demo)
| Área | Descripción |
| :--- | :--- |
| **Desarrollo de Código** | Demo de las funcionalidades del MVP desarrolladas en el Sprint 3. |
| **Despliegue** | Acceder a la aplicación desplegada. |
| **Caso de Negocio** | Resumen de la actualización del caso de negocio. |
| **Pruebas de Usabilidad** | Resumen de los resultados de las pruebas de usabilidad. |
| **Manual de Usuario** | Demostración interactiva del manual de usuario. |