# Sistema de Seguimiento con Cámaras

## Descripción
Este proyecto implementa un sistema de registro y seguimiento de personas mediante visión por computadora. El MVP detecta personas en un video o cámara en vivo, registra eventos y los almacena. Es ideal para oficinas o entornos controlados.

## Funcionalidades
- Detección de personas en tiempo real o en video.
- Registro de eventos (timestamp, confianza, tipo de evento).
- Almacenamiento en archivo (CSV inicialmente).
- Diseño modular y escalable.

## Requisitos
- Python 3.10 o superior
- OpenCV
- Ultralytics (YOLO)
- Pandas

## Instalación
1. Clona este repositorio:  
   `git clone https://github.com/tuusuario/camera-tracking-system.git`

2. Entra en el directorio:  
   `cd camera-tracking-system`

3. Crea y activa un entorno virtual:  
   `python -m venv venv`  
   `venv\Scripts\activate` (en Windows)

4. Instala las dependencias:  
   `pip install -r requirements.txt`

## Uso
- Ejecutá `main.py` para iniciar detección en un video de prueba.
- Los eventos se guardarán en `outputs/events.csv`.

## Futuras Mejores
- Integración de detección de actividades.
- Dashboard de monitoreo.
- API para consultar eventos.

## Contribuciones
Todo aporte es bienvenido. Por favor, abre un issue o pull request si querés colaborar.

## Licencia
MIT License