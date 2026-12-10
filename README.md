<div align="center">

# master-cybersecurity

**Materiales y prácticas del Máster en Ciberseguridad · Python 3.14 · uv**

Este repo **es** el conjunto de apuntes, scripts de Python y dependencias comunes que acompañan al programa del Máster en Ciberseguridad. **No es** un paquete instalable, una herramienta mantenida ni el temario completo: solo hay contenido de los módulos 0, 2, 3 y 5.

[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)](requirements.txt)
[![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)](#build-y-desarrollo-local)
<br/>
[![Data](https://img.shields.io/badge/data-muestra_de_malware-critical)](#seguridad-y-tratamiento-de-datos)

</div>

---

## Índice

- [Visión general](#visión-general)
- [Arquitectura](#arquitectura)
- [Integraciones externas](#integraciones-externas)
- [Build y desarrollo local](#build-y-desarrollo-local)
- [Pruebas](#pruebas)
- [Calidad de código](#calidad-de-código)
- [CI/CD](#cicd)
- [Configuración](#configuración)
- [Seguridad y tratamiento de datos](#seguridad-y-tratamiento-de-datos)
- [Operación y runbooks](#operación-y-runbooks)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Contribuir y convenciones](#contribuir-y-convenciones)
- [Responsables y soporte](#responsables-y-soporte)

---

## Visión general

Este repositorio contiene materiales y prácticas para el programa del Máster en Ciberseguridad.

Cada carpeta `Modulo N - <tema>/` agrupa los apuntes y scripts de un módulo. Todo se ejecuta en la máquina de quien estudia, dentro de un entorno virtual de Python.

| Módulo | Función |
|---|---|
| [`Modulo 0 - Prework/`](Modulo%200%20-%20Prework/) | Apuntes de introducción a Python: uso de `pycheck` para comprobar ejercicios |
| [`Modulo 2 - Malware/`](Modulo%202%20-%20Malware/caso/) | Caso de análisis de un `.docm` con macros: analizador estático, informe JSON y consulta de reputación de IP |
| [`Modulo 3 - Hacking ético/`](Modulo%203%20-%20Hacking%20%C3%A9tico/) | Prueba de carga con Locust y su guía de uso |
| [`Modulo 5 - Criptografia y auditoria de seguridad/`](Modulo%205%20-%20Criptografia%20y%20auditoria%20de%20seguridad/) | Generador de un diccionario de contraseñas con su hash SHA-256 y validador de hashes |
| [`requirements.txt`](requirements.txt) | Dependencias de todo el máster, agrupadas por área y comentadas una a una |

| | |
|---|---|
| **Lenguaje / build** | Python 3.14; dependencias en `requirements.txt` instaladas con uv; sin paso de build |
| **Almacenamiento** | Archivos locales que generan los scripts (`passwords.csv`, `reports/`, `logs/`), ignorados por git |
| **Entorno de ejecución** | Máquina local, entorno virtual `.venv` |
| **Responsable** | [`notolac`](https://github.com/notolac) |

---

## Arquitectura

No hay servicios ni despliegue: son scripts independientes que comparten un único entorno virtual.

```mermaid
flowchart LR
    Est(["Estudiante<br/>máquina local"])
    Venv["Entorno virtual .venv<br/>Python 3.14 + requirements.txt"]
    Notes["Apuntes de Python<br/>Módulo 0"]
    Docm["docm_malware_analyzer.py<br/>Módulo 2"]
    Ip["ip-reportadas.py<br/>Módulo 2"]
    Loc["locust.py<br/>Módulo 3"]
    Gen["password-generator.py<br/>Módulo 5"]
    Val["validador.py<br/>Módulo 5"]
    Sample[("Aumento de sueldo.docm<br/>muestra")]
    Json[("Informe JSON")]
    Rep[("reports/ y logs/")]
    Csv[("passwords.csv")]
    Intel["VirusTotal · AbuseIPDB · ipwhois.app"]
    Target["Objetivo autorizado"]

    Est --> Notes
    Est --> Venv
    Venv --> Docm
    Venv --> Ip
    Venv --> Loc
    Venv --> Gen
    Venv --> Val
    Sample -->|"lectura estática"| Docm
    Docm -->|"escribe"| Json
    Ip -->|"HTTPS, claves de API"| Intel
    Ip -->|"escribe"| Rep
    Loc -->|"HTTP GET"| Target
    Gen -->|"escribe"| Csv
    Val -->|"lee y añade"| Csv
```

Quien estudia lee los apuntes del Módulo 0 y crea el entorno virtual con las dependencias. Desde él lanza cada script. El analizador descomprime la muestra `.docm` en un directorio temporal, busca macros VBA y archivos incrustados y escribe un informe JSON. `ip-reportadas.py` pide una IPv4 pública, consulta tres fuentes externas y deja un informe en Markdown y PDF en `reports/` y un log en `logs/`. `locust.py` envía peticiones a un objetivo autorizado. El generador escribe `passwords.csv` y el validador busca en él un hash o añade una entrada nueva.

---

## Integraciones externas

Solo dos scripts salen a la red. El resto trabaja con archivos locales.

| Integración | Sistema | Dirección | Para qué | Autenticación |
|---|---|---|---|---|
| [`ip-reportadas.py`](Modulo%202%20-%20Malware/caso/ip-reportadas.py) | API v3 de VirusTotal | → out | Reputación de una IPv4 pública | `VIRUSTOTAL_API_KEY` en la cabecera `x-apikey` |
| [`ip-reportadas.py`](Modulo%202%20-%20Malware/caso/ip-reportadas.py) | API v2 de AbuseIPDB | → out | Reportes de abuso de los últimos 90 días | `ABUSEIPDB_API_KEY` en la cabecera `Key` |
| [`ip-reportadas.py`](Modulo%202%20-%20Malware/caso/ip-reportadas.py) | `ipwhois.app` | → out | Datos WHOIS de la IP | — |
| [`locust.py`](Modulo%203%20-%20Hacking%20%C3%A9tico/locust.py) | Objetivo indicado con `--host` | → out | `GET /` y `GET /search?q=test` en proporción 5 a 1 | — |

- **Sin clave:** si falta una clave de API, `ip-reportadas.py` omite esa fuente y lo anota en el informe y en el log.
- **Sin reintentos:** las peticiones no definen reintentos ni tiempo de espera máximo.
- **pycheck:** los apuntes del Módulo 0 usan `pycheck`, que se instala aparte según explican los propios apuntes. No está en `requirements.txt`.

---

## Build y desarrollo local

> [!NOTE]
> No hay nada que compilar ni que empaquetar: son scripts sueltos y apuntes. Basta con preparar el entorno de Python.

Para asegurar la correcta ejecución del código, se recomienda configurar el entorno de desarrollo usando **Python 3.14** y gestionar las dependencias con **uv**.
Las dependencias de `requirements.txt` han sido actualizadas y son compatibles con Python 3.14.

### 1. Instalación de UV

Para gestionar paquetes y versiones de Python, utilizaremos **uv**.

> [!IMPORTANT]
> Las instrucciones de instalación varían según el sistema operativo y arquitectura. Por favor, consulta la documentación oficial para obtener instrucciones específicas para tu sistema.

- **Documentación oficial**: https://docs.astral.sh/uv/
- **Repositorio oficial**: https://github.com/astral-sh/uv

**Instalación según tu sistema** (elige una opción):

```bash
brew install uv                                   # macOS (usando Homebrew)
curl -LsSf https://astral.sh/uv/install.sh | sh   # Linux
pipx install uv                                   # Si ya tienes pipx instalado (cualquier sistema operativo)
```

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"   # Windows
```

Después de la instalación, reinicia tu terminal para que los cambios en el PATH surtan efecto.

### 2. Creación del Entorno Virtual

Crea un entorno virtual con Python 3.14:

```bash
uv venv --python 3.14   # crea .venv con Python 3.14
```

> [!NOTE]
> Si no tienes Python 3.14 instalado, uv lo descargará e instalará automáticamente.

### 3. Activación del Entorno Virtual

> [!IMPORTANT]
> Después de crear el entorno virtual, necesitas activarlo.

```bash
source .venv/bin/activate  # En Linux/macOS
.venv\Scripts\activate     # En Windows
```

### 4. Instalación de Dependencias

Instala las dependencias del proyecto:

```bash
uv pip install -r requirements.txt   # instala todo lo que usan las prácticas
```

### 5. Verificación de la Instalación

Para asegurar que todo está correctamente configurado, ejecuta:

```bash
python --version  # Debería mostrar Python 3.14.x
uv --version      # Debería mostrar la versión instalada de uv
```

### 6. Uso de UV

```bash
uv pip install nombre-paquete     # Añadir nuevos paquetes al entorno
uv pip list                       # Listar paquetes instalados
uv pip uninstall nombre-paquete   # Eliminar un paquete
```

### 7. Actualización del Entorno

Si deseas actualizar las dependencias a sus últimas versiones:

```bash
uv pip freeze > requirements.txt        # Guardar versiones actuales
uv pip install -U -r requirements.txt   # Instalar las últimas versiones
```

### 8. Eliminación del Entorno Virtual

Si deseas reiniciar el entorno desde cero:

```bash
rm -rf .venv    # En Linux/macOS
rmdir /s .venv  # En Windows
```

Luego vuelve a crear el entorno con el paso 2.

### 9. Desactivar el Entorno

Cuando termines de trabajar, puedes desactivar el entorno virtual:

```bash
deactivate   # sale del entorno virtual
```

### Ejecutar las prácticas

Los scripts usan rutas relativas. Lánzalos desde su carpeta, con el entorno activado.

> [!WARNING]
> Lee antes [Seguridad y tratamiento de datos](#seguridad-y-tratamiento-de-datos): el Módulo 2 incluye una muestra de malware y el Módulo 3 genera tráfico contra un tercero.

```bash
cd "Modulo 2 - Malware/caso"
python docm_malware_analyzer.py "Aumento de sueldo.docm"   # análisis estático; escribe malware_analysis_report_<fecha>.json
python ip-reportadas.py                                    # pide una IPv4 pública; informes en reports/ y log en logs/

cd "Modulo 3 - Hacking ético"
locust -f "locust.py" --host https://objetivo-autorizado.com   # prueba de carga con interfaz web

cd "Modulo 5 - Criptografia y auditoria de seguridad"
python password-generator.py   # crea passwords.csv con hasta 100000 contraseñas y su hash SHA-256
python validador.py            # menú: buscar un hash en passwords.csv o generar el de una contraseña y guardarla
```

El resto de opciones de Locust (modo sin interfaz, exportes, escenarios) está en [`README_LOCUS.md`](Modulo%203%20-%20Hacking%20%C3%A9tico/README_LOCUS.md).

---

## Pruebas

No hay pruebas automatizadas. El `.gitignore` prevé `.pytest_cache/` y `.coverage`, pero el repo no contiene tests ni configuración de pytest.

La única comprobación es manual: el paso 5 de [Build y desarrollo local](#build-y-desarrollo-local) y la ejecución de cada script.

---

## Calidad de código

No hay linter, formateador ni hooks de git configurados. Tampoco hay `pyproject.toml` ni lockfile: las versiones se fijan solo en [`requirements.txt`](requirements.txt), que mezcla versiones exactas (`==`) y mínimas (`>=`).

---

## CI/CD

No hay CI. El repo no tiene carpeta `.github/` y, según [`docs/github-hardening.md`](docs/github-hardening.md), no utiliza actualmente GitHub Actions.

Los cambios de automatización se revisan mediante pull request.

---

## Configuración

La mayoría de las prácticas no necesita configuración. Solo `ip-reportadas.py` lee dos claves de API de las variables de entorno del proceso. No carga archivos `.env` y el repo no incluye `.env.example`.

| Variable | Ejemplo / valor por defecto | Notas |
|---|---|---|
| `VIRUSTOTAL_API_KEY` | `<clave-api>`; vacía por defecto | Sin ella no se consulta VirusTotal |
| `ABUSEIPDB_API_KEY` | `<clave-api>`; vacía por defecto | Sin ella no se consulta AbuseIPDB |

El resto de ajustes está en el código o en la línea de comandos: la constante `TARGET_COUNT` de `password-generator.py` (100000) y los parámetros de Locust (`--host`, `-u`, `-r`, `-t`). No hay secretos ni variables de CI.

---

## Seguridad y tratamiento de datos

> [!WARNING]
> [`Aumento de sueldo.docm`](Modulo%202%20-%20Malware/caso/) es la muestra que se analiza en la práctica de malware: el informe JSON que la acompaña registra macros VBA con patrones sospechosos y archivos incrustados. No la abras con una suite ofimática ni habilites sus macros. `im_just_another_mal.py` copia la carpeta de vídeos del perfil de usuario, la comprime y la oculta con comandos de Windows: no lo ejecutes fuera de un entorno aislado.

- **Seguridad de GitHub:** [Controles, motivo, verificación y reversión](docs/github-hardening.md).
- **Uso autorizado:** `requirements.txt` instala herramientas ofensivas y `locust.py` genera carga real. Úsalas solo contra objetivos con permiso explícito; los límites éticos de la prueba de carga están en [`README_LOCUS.md`](Modulo%203%20-%20Hacking%20%C3%A9tico/README_LOCUS.md).
- **Claves de API:** solo llegan por variables de entorno. No hay claves en el código y `.env` está en `.gitignore`.
- **Contraseñas del Módulo 5 (falso positivo):** las contraseñas de `password-generator.py` y del `passwords.csv` que genera son material del ejercicio, no credenciales. Salen de una lista de contraseñas débiles conocidas (`123456`, `password`, `qwerty`…) con variantes de mayúsculas, números y símbolos, para practicar hashes y diccionarios. Un escáner de secretos o una auditoría que las señale da un falso positivo.
- **Cómo se guardan:** `passwords.csv` guarda cada contraseña en claro junto a su hash SHA-256 sin sal, como parte del ejercicio, y `validador.py` añade al archivo la que se le introduce. No escribas contraseñas reales en el validador. Git ignora `*.csv`, así que el archivo generado no se versiona.
- **Salidas locales:** `reports/` y `logs/` están en `.gitignore`. Los informes `malware_analysis_report_*.json` y la carpeta `extracted_python_files/` que puede crear el analizador no lo están: revisa qué añades antes de hacer commit.
- **Avisar de una vulnerabilidad:** no hay `SECURITY.md` ni un canal de aviso documentado.

---

## Operación y runbooks

No hay nada desplegado que operar. Estos son los documentos del repo:

| Documento | Qué cubre |
|---|---|
| [`docs/github-hardening.md`](docs/github-hardening.md) | Automatización del repositorio: sin GitHub Actions y cambios por pull request |
| [`README_LOCUS.md`](Modulo%203%20-%20Hacking%20%C3%A9tico/README_LOCUS.md) | Guía de `locust.py`: interfaz web, modo sin interfaz, exportes CSV y HTML, escenarios y límites éticos |
| [`clases-python-2024.md`](Modulo%200%20-%20Prework/Introduccion%20a%20Python/clases-python-2024.md) | Apuntes de `pycheck`: instalación, enunciado, plantilla, comprobación y ejecución de ejercicios |
| [`AGENTS.md`](AGENTS.md) | Reglas para agentes y para la documentación pública |

---

## Estructura del repositorio

```text
master-cybersecurity/
├── Modulo 0 - Prework/
│   └── Introduccion a Python/
│       └── clases-python-2024.md                      # Apuntes: comprobador de ejercicios pycheck
├── Modulo 2 - Malware/
│   └── caso/
│       ├── Aumento de sueldo.docm                     # Muestra con macros que se analiza en la práctica
│       ├── docm_malware_analyzer.py                   # Analizador estático de archivos .docm
│       ├── im_just_another_mal.py                     # Copia y oculta la carpeta de vídeos (Windows)
│       ├── ip-reportadas.py                           # Reputación de una IPv4 en fuentes de inteligencia
│       └── malware_analysis_report_20250608_154920.json  # Informe generado por el analizador
├── Modulo 3 - Hacking ético/
│   ├── README_LOCUS.md                                # Guía de uso de locust.py
│   └── locust.py                                      # Usuario virtual de Locust con dos tareas
├── Modulo 5 - Criptografia y auditoria de seguridad/
│   ├── password-generator.py                          # Genera passwords.csv (contraseña y hash)
│   └── validador.py                                   # Busca o añade hashes en passwords.csv
├── docs/
│   └── github-hardening.md                            # Automatización del repositorio
├── .gitignore                                         # Entornos, cachés, logs, informes, *.csv y *.txt
├── AGENTS.md                                          # Reglas para agentes y documentación pública
├── LICENSE                                            # GNU GPL v3
├── README.md                                          # Este documento
└── requirements.txt                                   # Dependencias comunes, comentadas por área
```

No hay carpetas para los módulos 1 y 4. El `.gitignore` excluye `.venv`, `.env`, cachés de Python, `logs/`, `reports/`, `*.csv` y `*.txt` (salvo `requirements.txt`). También conserva entradas de carpetas que no existen en el repo (`frontend/`, `data/`, `practicas-malware/`).

---

## Contribuir y convenciones

La guía canónica es [`AGENTS.md`](AGENTS.md). No hay `CONTRIBUTING.md`, plantilla de pull request ni `CODEOWNERS`.

1. **Documentación autónoma:** la documentación pública se limita a este repositorio.
2. **Sin referencias privadas:** no se nombran ni enlazan repositorios privados, hosts internos, rutas personales, revisiones de acceso ni carencias operativas.
3. **Auditorías fuera:** los registros de auditoría administrativa no se guardan aquí.
4. **Solo lo verificado:** se documentan únicamente los controles y el comportamiento comprobados en el repositorio y en su configuración.
5. **Automatización con revisión:** se conserva el trabajo existente y se revisan los permisos de los workflows y las referencias a acciones antes de cambiar la automatización.

<details><summary><b>Convenciones que ya sigue el contenido</b></summary>

- Una carpeta por módulo, con el patrón `Modulo N - <tema>/`.
- Las dependencias están en `requirements.txt`, por grupos y con un comentario por paquete.
- La guía de un script vive junto a él, como `README_LOCUS.md`.

</details>

---

## Responsables y soporte

- **Responsable:** [`notolac`](https://github.com/notolac), propietario del repositorio.
- **Soporte:** no hay canal de soporte documentado.
- **Licencia:** GNU General Public License v3. Texto completo en [`LICENSE`](LICENSE).
- **Créditos:** los apuntes del Módulo 0 son de Sergio Delgado Quintero, publicados en [pycheck.es](https://pycheck.es/) dentro del curso [aprendepython.es](https://aprendepython.es/).
