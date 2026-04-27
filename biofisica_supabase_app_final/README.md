# Cuestionario seguro de Biofísica

Aplicativo web en Streamlit para aplicar un cuestionario de Biofísica a estudiantes de ciencias de la rehabilitación.

## Funciones

- 30 preguntas aleatorias por intento.
- Banco inicial de 40 preguntas.
- Opciones de respuesta aleatorizadas.
- Una pregunta por pantalla.
- Temporizador.
- Puntaje automático de 0 a 5.
- Guardado de resultados en Supabase/PostgreSQL.
- Fallback local con SQLite si no se configura Supabase.
- Panel docente con descarga CSV.
- Marca de agua dinámica.
- Bloqueo disuasivo de copiar, pegar, clic derecho e impresión por atajos comunes.

## Archivos

```text
app.py
requirements.txt
README.md
.gitignore
.streamlit/secrets.example.toml
```

## Ejecutar localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Configurar Supabase en Streamlit Cloud

En Streamlit Cloud:

```text
App -> Settings -> Secrets
```

Pegar:

```toml
SUPABASE_DB_URL = "postgresql://usuario:contraseña@host:puerto/postgres"
```

No subas tu contraseña real a GitHub.

## Clave docente inicial

```text
biofisica2026
```

Cámbiala dentro de `app.py` antes de usar el aplicativo con estudiantes reales.

## Nota de seguridad

La app bloquea acciones comunes de copia, pegado, clic derecho e impresión desde el navegador. Estas medidas son disuasivas, no absolutas. Ninguna app web puede impedir por completo que alguien tome una foto externa con otro dispositivo. Para mejorar la integridad académica se recomienda usar banco amplio, aleatorización, tiempo limitado, aplicación supervisada y marca de agua personalizada.
