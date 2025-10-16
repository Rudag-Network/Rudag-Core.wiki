# ¡Bienvenido a la Wiki de Rudag Core!

Esta wiki proporciona documentación completa para el proyecto Rudag Core. Si eres un desarrollador, un investigador o simplemente tienes curiosidad por la tecnología blockchain, aquí encontrarás toda la información necesaria.

## ¿Qué es Rudag Core?

Rudag Core es un proyecto de blockchain funcional construido desde cero en Python. Está diseñado para ser una herramienta educativa y demostrativa que implementa los conceptos fundamentales de una criptomoneda. El proyecto incluye una cadena de bloques, transacciones, un mecanismo de consenso de Prueba de Trabajo (PoW), una red P2P para la sincronización entre nodos y un sistema de gestión de carteras.

El objetivo principal de Rudag Core es desmitificar la tecnología blockchain proporcionando una implementación de referencia clara, modular y comprensible.

## Características Principales

- **Blockchain Funcional:** Una cadena de bloques inmutable y enlazada criptográficamente.
- **Prueba de Trabajo (PoW):** Un algoritmo de consenso para la creación de nuevos bloques.
- **Transacciones:** Soporte para transacciones entre carteras, incluyendo el cálculo de comisiones.
- **Red P2P:** Sincronización automática de la cadena de bloques y descubrimiento de pares en la red.
- **Gestión de Carteras:** Crear, listar, exportar, importar y respaldar carteras.
- **Recompensas de Minería:** Los mineros son recompensados con nuevas monedas y las comisiones de las transacciones.
- **API RESTful:** Endpoints para interactuar con el nodo y la blockchain de forma programática.
- **CLI Interactiva:** Una interfaz de línea de comandos fácil de usar para gestionar todas las funcionalidades del nodo.

## Cómo Empezar

Sigue estos pasos para poner en marcha tu propio nodo de Rudag Core.

### Prerrequisitos

- Python 3.7+
- `pip` y `venv` (normalmente incluidos con Python)

### Instalación

1.  **Clona el repositorio:**
    ```bash
    git clone https://github.com/Rudag-Network/Rudag-Core.git
    cd Rudag-Core
    ```

2.  **Crea y activa un entorno virtual:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    *En Windows, usa `venv\Scripts\activate`.*

3.  **Instala las dependencias:**
    ```bash
    pip install -r requirements.txt
    ```

### Cómo Ejecutar el Nodo

Para operar el nodo, necesitarás dos terminales.

1.  **Terminal 1: Inicia el Nodo de la Blockchain**
    Este comando inicia el servidor web y los servicios de red. Mantenlo en ejecución.
    ```bash
    python3 blockchain.py
    ```

2.  **Terminal 2: Lanza la CLI Interactiva**
    Usa esta terminal para interactuar con tu nodo.
    ```bash
    python3 RudagCoreV2.py
    ```
    Aparecerá un menú que te permitirá gestionar el nodo, las carteras, minar bloques y mucho más.

## Estructura del Proyecto

El proyecto está organizado en varios archivos clave:

-   `core.py`: Contiene la lógica central de la blockchain, incluyendo las clases `Blockchain` y `Block`, el algoritmo de Prueba de Trabajo y la gestión de transacciones.
-   `blockchain.py`: Implementa la API RESTful usando FastAPI para exponer las funcionalidades de la blockchain.
-   `network_manager.py`: Gestiona la red P2P, incluyendo el descubrimiento de nodos, la sincronización y la transmisión de mensajes.
-   `wallet_manager.py`: Se encarga de la creación, almacenamiento y gestión de las carteras.
-   `RudagCoreV2.py`: Proporciona la interfaz de línea de comandos (CLI) interactiva para que los usuarios interactúen con el nodo.
-   `config.json`: El archivo de configuración principal para la blockchain.
-   `requirements.txt`: Una lista de las dependencias de Python requeridas para el proyecto.
-   `addnode.sh`: Un script de utilidad para conectarse rápidamente a otros nodos de la red.

## Configuración

El archivo `config.json` te permite personalizar el comportamiento de la blockchain. Aquí están los parámetros principales:

```json
{
    "blockchain_name": "Rudag Network",
    "ticker": "RGD",
    "symbol": "⚡",
    "version": "1.0.0",
    "max_supply": 21000000,
    "initial_reward": 50,
    "genesis_reward": 500,
    "halving_interval": 210000,
    "block_time": 60,
    "initial_difficulty": "0000",
    "transaction_fee": 0.001,
    "max_transactions_per_block": 1000,
    "address_version_byte": "0x00",
    "blockchain_file": "blockchain.json",
    "wallet_dir": "wallets",
    "genesis_address": "RGD:1A77LFiAzzVnDdpMRjKqwB3ZjiVnuNqQjk",
    "automatic_peer_discovery": true,
    "share_peers_interval": 300
}
```

## Hoja de Ruta (Roadmap)

Esta sección describe la hoja de ruta de desarrollo para el proyecto Rudag Core.

### ✔️ **Q4 2025: Lanzamiento y Fundación (Versión 1.0)**

- [x] **Implementación del Núcleo:** Desarrollo de la estructura de bloques y la cadena principal.
- [x] **Consenso PoW:** Implementación del algoritmo de Prueba de Trabajo.
- [x] **Red P2P Básica:** Creación de la red de nodos con capacidad de transmisión y sincronización.
- [x] **Gestión de Carteras:** Funcionalidades para crear, importar y exportar carteras.
- [x] **CLI Interactiva:** Lanzamiento de la primera versión de la interfaz de línea de comandos.
- [x] **Publicación en GitHub:** Liberación del código fuente a la comunidad.

### ⏳ **Q1 2026: Mejoras en la Red y Seguridad**

- [ ] **Ajuste Dinámico de Dificultad:** Implementar un algoritmo que ajuste automáticamente la dificultad de minado para mantener un tiempo de bloque constante (aprox. 60 segundos).
- [ ] **Cifrado de Carteras:** Añadir cifrado basado en contraseña para las claves privadas en el archivo `wallets.json` para mejorar la seguridad.
- [ ] **Sistema de Reputación de Nodos:** Desarrollar un sistema de puntuación para priorizar las conexiones con nodos fiables y penalizar a los maliciosos.
- [ ] **Validación de Transacciones Mejorada:** Introducir comprobaciones más estrictas para las transacciones, incluyendo la verificación de firmas digitales.

### ⏳ **Q2 2026: Experiencia de Usuario y Herramientas**

- [ ] **Cartera GUI de Escritorio:** Desarrollar una cartera con una interfaz gráfica de usuario para una gestión más intuitiva de los fondos y las transacciones.
- [ ] **Explorador de Bloques Web:** Crear una aplicación web para visualizar la blockchain y buscar transacciones, bloques y direcciones.
- [ ] **Documentación Avanzada:** Publicar guías detalladas, tutoriales y una documentación completa de la API.
- [ ] **Pruebas Unitarias y de Integración:** Aumentar la cobertura de las pruebas para garantizar la estabilidad y fiabilidad del código base.

### ⏳ **Q3 2026: Funcionalidades Avanzadas**

- [ ] **Investigación de Consenso Alternativo:** Estudiar la viabilidad de implementar un mecanismo de consenso híbrido o migrar a Prueba de Participación (Proof of Stake - PoS).
- [ ] **Capacidades de Scripting en Transacciones:** Introducir un lenguaje de script simple (similar a Bitcoin Script) para permitir transacciones más complejas como las de multifirma.
- [ ] **Implementación de Cliente Ligero (SPV):** Desarrollar un modo de cliente que no necesite descargar toda la blockchain para operar.

### ⏳ **Q4 2026 y Más Allá: Crecimiento del Ecosistema**

- [ ] **Construcción de la Comunidad:** Crear canales de comunicación (Discord, Telegram) para desarrolladores y usuarios.
- [ ] **Programa de Recompensas (Bounties):** Establecer un programa para recompensar a quienes encuentren errores o desarrollen nuevas características.
- [ ] **APIs e Integraciones para Desarrolladores:** Facilitar la creación de aplicaciones y servicios sobre la blockchain de Rudag Core.
- [ ] **Gobernanza Descentralizada:** Investigar un modelo de gobernanza que permita a la comunidad participar en las decisiones futuras del protocolo.

## Cómo Contribuir

¡Las contribuciones son bienvenidas! Si deseas mejorar Rudag Core, siéntete libre de abrir un Pull Request o reportar un Issue.

1.  Haz un fork del proyecto.
2.  Crea tu propia rama (`git checkout -b feature/NuevaCaracteristica`).
3.  Realiza tus cambios (`git commit -m 'Añadir nueva característica'`).
4.  Haz push a tu rama (`git push origin feature/NuevaCaracteristica`).
5.  Abre un Pull Request.

## Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.