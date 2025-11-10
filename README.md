# Proyecto Guía de LLM - AREP 2025-2

**Autor:** David Espinosa  
**Institución:** Escuela Colombiana de Ingeniería Julio Garavito

Este repositorio contiene el código y la configuración para un proyecto de guía sobre cómo configurar y ejecutar un agente simple usando LangChain y la API de OpenAI.

---

## 1. Configuración del Entorno

Sigue estos pasos para configurar el entorno de desarrollo local.

### Prerrequisitos

* Python 3.10 o superior
* Una clave de API de OpenAI

### Pasos de Instalación

1.  **Clonar el Repositorio (si es necesario)**
    ```bash
    git clone https://github.com/daviespr1406/LLM_guide_arep.git
    cd LLM_guide_arep
    ```

2.  **Navegar a la Carpeta del Proyecto**
    ```powershell
    # Asegúrate de estar en la carpeta correcta
    ```

3.  **Crear un Entorno Virtual**
    Se recomienda usar un entorno virtual (`.venv`) para aislar las dependencias.
    ```powershell
    python -m venv .venv
    ```

4.  **Activar el Entorno Virtual**
    Debes activar el entorno cada vez que abras una nueva terminal para trabajar en el proyecto.
    ```powershell
    .venv\Scripts\Activate.ps1
    ```
    Tu terminal ahora debería mostrar `(.venv)` al principio.

5.  **Instalar las Dependencias**
    Instala todos los paquetes necesarios con este comando:
    ```powershell
    pip install langchain langchain-openai langchain-text-splitters langchain-community bs4
    
    # Es MUY importante también mantener el paquete 'openai' actualizado
    pip install -U openai
    ```

---

## 2. Ejecución

### Configuración de la Clave API

El script `main.py` está diseñado para pedirte tu clave de API de OpenAI de forma segura si no la detecta como una variable de entorno.

Alternativamente, puedes establecerla en tu terminal antes de ejecutar el script:
```powershell
$env:OPENAI_API_KEY = "sk-..."
```

### Ejecutar el Script Principal

Una vez que el entorno esté activo (`.venv`) y las dependencias estén instaladas, ejecuta el script de prueba:

```powershell
python main.py
```

El script:
1.  Verificará tu clave API (o te la pedirá).
2.  Inicializará un modelo de chat (ej. `gpt-3.5-turbo`).
3.  Inicializará un modelo de embeddings (ej. `text-embedding-3-large`).
4.  Ejecutará una prueba de chat y una prueba de embedding.

---

##  3. Guía de Solución de Errores (Troubleshooting)

Esta sección documenta los errores comunes encontrados durante la configuración y cómo solucionarlos.

### Error 1: `AttributeError: module 'openai.types.model' has no attribute 'bind_tools'`

* **Causa:** Tu biblioteca `openai` está desactualizada y no es compatible con la versión de `langchain-openai` que estás usando.
* **Solución:** Forza la actualización del paquete `openai` y reinicia el kernel de tu notebook/editor.
    ```powershell
    pip install -U openai
    ```

### Error 2: `RateLimitError: Error code: 429 - ...'You exceeded your current quota'`

* **Causa:** Tu clave de API de OpenAI no tiene fondos o has superado el límite de tu plan. Esto es común cuando expiran los créditos de prueba gratuitos.
* **Solución:** Inicia sesión en tu cuenta de OpenAI y añade un método de pago o revisa tus detalles de facturación (`billing details`).

### Error 3: `Error code: 404 - ...'model_not_found' (ej. para gpt-4)`

* **Causa:** Tu clave de API (o el plan de facturación asociado) no tiene permiso para usar el modelo específico que solicitaste (como `gpt-4`).
* **Solución:** Cambia el modelo por uno más accesible al que sí tengas permiso, como `gpt-3.5-turbo` o `gpt-4o`.
    ```python
    # En lugar de:
    # model = ChatOpenAI(model="gpt-4")
    
    # Usa:
    model = ChatOpenAI(model="gpt-3.5-turbo")
    ```

### Error 4: `ImportError: Unable to import langchain_openai`

* **Causa:** El paquete de integración específico de LangChain para OpenAI no está instalado.
* **Solución:** Instala el paquete que falta.
    ```powershell
    pip install langchain-openai
    ```

### Error 5: `Unresolved reference 'model'` (En VS Code / Notebooks)

* **Causa:** Estás intentando usar la variable `model` (ej. en `create_agent(model, ...)` ) en una celda sin haber ejecutado primero la celda donde se define.
* **Solución:** Asegúrate de ejecutar las celdas en orden. Reinicia el kernel (el botón 🔄 en VS Code) y ejecuta todas las celdas desde el principio.