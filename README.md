# 🛡️ Mini-SOC Educativo Modular en Python

Simulador ligero de operaciones defensivas (**Blue Team**) diseñado con un doble propósito: demostrar capacidades prácticas de **ingeniería de detección, triaje de alertas y automatización** para roles de **SOC Analyst Tier 1**, y servir como entorno de laboratorio seguro para enseñar los cinco dominios de la certificación **Cisco CCST Cybersecurity (100-160)**.

---

## 🎯 El problema que resuelve

Quienes comienzan en ciberseguridad suelen enfrentarse a dos brechas:
1. **En el aprendizaje:** Los conceptos teóricos (tríada CIA, análisis de paquetes, logs de sistema, SIEM y respuesta ante incidentes) suelen enseñarse de forma aislada, y capturar tráfico real en redes escolares o corporativas requiere permisos de administrador y conlleva riesgos legales.
2. **En el portfolio profesional:** Los scripts aislados (como un escáner de puertos básico) no reflejan cómo trabaja un equipo de defensa real.

Este proyecto integra el ciclo completo de un **Centro de Operaciones de Seguridad (SOC)** en una arquitectura modular de Python que funciona **100% offline sobre datos sintéticos**, compatible tanto con entornos locales como con **Google Colab**.

---

## 🏗️ Arquitectura y Flujo de Detección

El sistema separa la recolección de evidencia (sensores) de la lógica de decisión (motor de correlación) y la documentación operativa:

```text
[ Datos Sintéticos ]        [ Sensores ]              [ Correlación ]          [ Salida SOC ]
firewall_rules.conf ──► integrity_guard.py  ──┐
captura_red.pcap    ──► pcap_inspector.py   ──┼──► correlation_engine.py ──► incident_reporter.py
auth.log            ──► log_parser.py       ──┘      (Umbrales + MITRE)        (Consola + NIST MD)
```

### Módulos principales

| Módulo | Función Técnica | Dominio CCST (100-160) | Estándar Aplicado |
| :--- | :--- | :--- | :--- |
| `generate_lab_data.py` | Genera evidencia sintética (configuración, logs SSH y captura `.pcap`). | Transversal (Laboratorio) | Sanitización de datos |
| `src/integrity_guard.py` | Calcula y compara hashes **SHA-256** contra una línea base (`baseline.json`). | **Dominio 1:** Principios de Seguridad | Integridad / Hashing |
| `src/pcap_inspector.py` | Inspecciona capturas `.pcap` en modo pasivo detectando sondeos de puertos TCP SYN. | **Dominio 2:** Seguridad de Red | Análisis de protocolos |
| `src/log_parser.py` | Extrae intentos fallidos de autenticación mediante expresiones regulares (`regex`). | **Dominio 3:** Seguridad de Endpoints | Auditoría de logs |
| `src/correlation_engine.py` | Aplica umbrales configurables y listas de exclusión (*allowlist*) para filtrar falsos positivos. | **Dominio 4 y 5:** Riesgos e Incidentes | **MITRE ATT&CK** |
| `src/incident_reporter.py` | Renderiza un tablero en terminal (`rich`) y exporta un reporte auditable en Markdown. | **Dominio 5:** Manejo de Incidentes | **NIST SP 800-61** |

---

## 📂 Estructura del Repositorio

```text
mini_soc/
├── generate_lab_data.py          # Generador del escenario de prueba controlado
├── main.py                       # Orquestador principal y configuración de umbrales
├── src/
│   ├── integrity_guard.py        # Verificación criptográfica SHA-256
│   ├── pcap_inspector.py         # Análisis offline de paquetes con Scapy
│   ├── log_parser.py             # Parseo de logs de autenticación
│   ├── correlation_engine.py     # Reglas de detección y mapeo MITRE ATT&CK
│   └── incident_reporter.py      # Panel visual y exportación de informes NIST
├── sample_data/                  # Archivos generados para laboratorio (no subir datos reales)
└── reports/                      # Informes de incidentes exportados automáticamente
```

---

## 🚀 Instalación y Uso Rápido

### Opción A: Ejecución local (Linux / macOS / Windows)

```bash
# 1. Clonar el repositorio
git clone [https://github.com/tu-usuario/mini-soc-educativo.git](https://github.com/tu-usuario/mini-soc-educativo.git)
cd mini-soc-educativo

# 2. Instalar dependencias
pip install scapy rich pyyaml

# 3. Generar escenario de laboratorio y ejecutar el análisis
python3 mini_soc/generate_lab_data.py
python3 mini_soc/main.py
```

### Opción B: Ejecución en Google Colab
No requiere instalación local ni privilegios de administrador. Solo ejecutá en celdas sucesivas:

```python
!pip install -q scapy rich pyyaml
!git clone [https://github.com/tu-usuario/mini-soc-educativo.git](https://github.com/tu-usuario/mini-soc-educativo.git)
!python3 mini-soc-educativo/mini_soc/generate_lab_data.py
!python3 mini-soc-educativo/mini_soc/main.py
```

---

## 📊 Ejemplo de Detección y Triaje

Durante la ejecución del escenario de laboratorio, el motor evalúa tres fuentes simultáneas y aplica reglas de contexto:
* **Evento filtrado (Falso Positivo controlado):** `10.0.0.22` registra 1 intento fallido de acceso SSH. Al estar por debajo del umbral (`failed_login_threshold = 4`), el sistema evita generar ruido operativo.
* **Alerta MEDIA (`Discovery`):** `172.16.0.50` envía paquetes TCP con flag `SYN` hacia 15 puertos distintos.
* **Alerta ALTA (`Credential Access`):** `192.168.1.99` acumula 5 intentos fallidos consecutivos contra el usuario `root`.
* **Alerta ALTA (`Impact`):** Se detecta una modificación no autorizada en `firewall_rules.conf` al comparar su hash SHA-256 actual contra la línea base.

Cada ejecución genera automáticamente el informe técnico en `mini_soc/reports/incident_report.md` con severidad, origen, táctica asociada y acciones recomendadas de contención.

---

## ⚖️ Aviso Ético y Legal

Este proyecto fue desarrollado exclusivamente con fines educativos y defensivos. Todas las capturas de red y registros incluidos son **sintéticos** y se procesan de forma local (*offline*) sin interactuar con redes ni sistemas de terceros, en cumplimiento con las buenas prácticas profesionales y las normativas vigentes sobre seguridad informática y acceso no autorizado (como la Ley 26.388 en Argentina).
