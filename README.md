# 🌩️ Clasificador de Modelos de Nube (IaaS, PaaS, SaaS, FaaS)

Un clasificador inteligente que identifica automáticamente el tipo de servicio de nube basado en descripciones en lenguaje natural. Incluye tanto un clasificador basado en reglas como uno avanzado con NLP usando OpenRouter y GPT-OSS-20B.

## ✨ Características

- **Procesamiento de lenguaje natural**: Entiende frases como "me permite definir el procesador de una máquina virtual"
- **Clasificador híbrido**: Combina reglas tradicionales con análisis NLP avanzado
- **Métodos individuales**: Funciones separadas para cada método de clasificación
- **Interfaz interactiva**: Modo terminal interactivo para clasificar servicios
- **Clasificación múltiple**: Identifica IaaS, PaaS, SaaS y FaaS con niveles de confianza
- **Palabras clave inteligentes**: Sistema de puntuación basado en coincidencias exactas y parciales
- **Interfaz amigable**: Resultados con emojis y recomendaciones claras
- **Análisis NLP**: Usando OpenRouter con GPT-OSS-20B para análisis avanzado
- **Línea de comandos**: Soporte completo con argparse para automatización

## 🚀 Instalación y Uso

### Requisitos
- Python 3.6 o superior
- Conexión a internet (para NLP)

### Instalación de Dependencias

```bash
pip install -r requirements.txt
```

### Uso del Clasificador Básico (Solo Reglas)

```bash
python cloud_classifier.py
```

### Uso del Clasificador Avanzado (Con NLP)

```bash
python nlp_classifier.py
```

El programa te pedirá que escribas una descripción de lo que necesitas. Puedes usar lenguaje natural:

```
💬 Escribe tu descripción (o 'salir' para terminar):
> me permite definir el procesador, memoria y disco duro de una maquina virtual
```

## 💻 Uso desde Línea de Comandos (argparse)

### Comandos Básicos

```bash
# Clasificación básica (método híbrido por defecto)
python nlp_classifier.py "me permite definir el procesador de una maquina virtual"

# Clasificación con método específico
python nlp_classifier.py -m rules "quiero una maquina virtual"
python nlp_classifier.py -m nlp "busco ejecutar codigo sin servidor"
python nlp_classifier.py -m hybrid "necesito una aplicacion completa"

# Modo interactivo
python nlp_classifier.py --interactive

# Mostrar métodos disponibles
python nlp_classifier.py --methods

# Mostrar versión
python nlp_classifier.py --version
```

### Opciones de Salida

```bash
# Salida simple (solo recomendación final)
python nlp_classifier.py --simple "quiero desarrollar aplicaciones"

# Salida en formato JSON
python nlp_classifier.py --json "necesito almacenamiento en la nube"

# Combinar opciones
python nlp_classifier.py -m nlp --json "busco funciones serverless"
```

### Configuración

```bash
# Usar API key personalizada
python nlp_classifier.py --api-key "tu-api-key" "texto a clasificar"

# Ver ayuda completa
python nlp_classifier.py -h
```

### Uso desde Línea de Comandos (Método Anterior)

```bash
# Clasificador básico
python cloud_classifier.py "quiero desarrollar aplicaciones sin gestionar servidores"

# Clasificador con NLP
python nlp_classifier.py "quiero desarrollar aplicaciones sin gestionar servidores"
```

### Uso Programático

```python
# Clasificador básico
from cloud_classifier import CloudModelClassifier

classifier = CloudModelClassifier()
texto = "me permite definir el procesador, memoria y disco duro de una maquina virtual"
resultados = classifier.classify_text(texto)

# Clasificador con NLP - Métodos individuales
from nlp_classifier import OpenRouterNLPClassifier

API_KEY = "tu-api-key-de-openrouter"
nlp_classifier = OpenRouterNLPClassifier(API_KEY)

# 1. Solo reglas
rule_results = nlp_classifier.classify_with_rules_only(texto)

# 2. Solo NLP
nlp_result = nlp_classifier.classify_with_nlp_only(texto)

# 3. Híbrido completo
resultados_hibridos = nlp_classifier.hybrid_classify(texto)
```

## 📊 Tipos de Servicios Clasificados

### 🖥️ IaaS (Infraestructura como Servicio)
- **Descripción**: Proporciona recursos de computación, almacenamiento y redes
- **Ejemplos**: Máquinas virtuales, servidores, almacenamiento, redes
- **Palabras clave**: infraestructura, servidores, vm, procesador, memoria, disco duro

### ⚙️ PaaS (Plataforma como Servicio)
- **Descripción**: Ofrece entorno de desarrollo y herramientas para aplicaciones
- **Ejemplos**: Entornos de desarrollo, contenedores, bases de datos gestionadas
- **Palabras clave**: plataforma, desarrollo, contenedores, docker, kubernetes

### 💻 SaaS (Software como Servicio)
- **Descripción**: Aplicaciones completas accesibles vía web
- **Ejemplos**: CRM, ERP, herramientas de productividad, aplicaciones web
- **Palabras clave**: software, aplicación, servicio, interfaz web, dashboard

### ⚡ FaaS (Función como Servicio)
- **Descripción**: Ejecución de código sin gestión de servidores
- **Ejemplos**: Funciones serverless, procesamiento de eventos
- **Palabras clave**: función, serverless, eventos, lambda, código sin servidor

## 🧠 Clasificador con NLP

### Características del NLP
- **Modelo**: GPT-OSS-20B a través de OpenRouter
- **Análisis avanzado**: Comprensión profunda del contexto
- **Razonamiento**: Explicaciones detalladas de la clasificación
- **Sugerencias**: Mejoras para optimizar la descripción
- **Clasificación híbrida**: Combina reglas y NLP para mayor precisión

### Ventajas del NLP
- **Mejor comprensión**: Entiende frases complejas y ambiguas
- **Contexto**: Considera el contexto completo de la descripción
- **Flexibilidad**: Maneja variaciones en el lenguaje natural
- **Explicaciones**: Proporciona razonamiento detallado
- **Sugerencias**: Ofrece mejoras para la descripción

## 🔧 Métodos de Clasificación Individuales

### 1. `classify_with_rules_only(text: str)`
- **Descripción**: Clasificación usando solo el método basado en reglas
- **Retorna**: Lista de `CloudModel` con resultados de reglas
- **Uso**: Para análisis rápido sin conexión a internet

### 2. `classify_with_nlp_only(text: str)`
- **Descripción**: Clasificación usando solo el método NLP
- **Retorna**: `NLPClassification` con análisis de lenguaje natural
- **Uso**: Para análisis semántico avanzado

### 3. `classify_with_hybrid_agreement(text, rule_results, nlp_result)`
- **Descripción**: Cuando NLP y reglas coinciden (máxima confianza)
- **Retorna**: Dict con recomendación final y boost de confianza
- **Uso**: Para casos de alta certeza

### 4. `classify_with_nlp_preferred(text, rule_results, nlp_result)`
- **Descripción**: Cuando NLP sugiere mejor clasificación
- **Retorna**: Dict con recomendación basada en NLP
- **Uso**: Para casos donde NLP es más preciso

### 5. `classify_with_rules_preferred(text, rule_results, nlp_result)`
- **Descripción**: Cuando las reglas sugieren mejor clasificación
- **Retorna**: Dict con recomendación basada en reglas
- **Uso**: Para casos donde las reglas son más confiables

### 6. `hybrid_classify(text: str)`
- **Descripción**: Clasificación híbrida completa que combina todos los métodos
- **Retorna**: Dict con análisis completo y recomendación final
- **Uso**: Método principal recomendado

## 🎯 Ejemplos de Uso

### Entrada en Lenguaje Natural
```
"me permite definir el procesador, memoria y disco duro de una maquina virtual"
```
**Resultado**: IaaS (85.2% confianza)

```
"quiero desarrollar y desplegar aplicaciones sin gestionar servidores"
```
**Resultado**: PaaS (78.9% confianza)

```
"necesito una aplicacion completa para gestionar clientes"
```
**Resultado**: SaaS (82.1% confianza)

```
"busco ejecutar codigo sin servidor basado en eventos"
```
**Resultado**: FaaS (91.3% confianza)

## 🔧 Funcionalidades Técnicas

### Procesamiento de Lenguaje Natural
- Extracción automática del contexto del servicio
- Reconocimiento de patrones como "me permite", "quiero", "necesito"
- Normalización de texto y manejo de caracteres especiales
- Análisis semántico con GPT-OSS-20B

### Sistema de Puntuación
- **Coincidencias exactas**: 100% del puntaje
- **Coincidencias parciales**: 70% del puntaje
- **Palabras individuales**: 50% del puntaje
- **Normalización**: Puntaje final basado en el total de palabras clave
- **Boost de confianza**: +10% cuando NLP y reglas coinciden

### Niveles de Confianza
- 🟢 **Alta confianza** (≥70%): Recomendación principal
- 🟡 **Confianza media** (40-69%): Posible opción
- 🔴 **Baja confianza** (<40%): Considerar más detalles

### Métodos de Clasificación
- **hybrid_agreement**: Coincidencia entre NLP y reglas (máxima confianza)
- **nlp_preferred**: NLP sugiere mejor clasificación
- **rules_preferred**: Reglas sugieren mejor clasificación
- **nlp_only**: Solo análisis NLP disponible
- **rules_only**: Solo reglas disponibles

## 📁 Estructura del Proyecto

```
cloud_models_clasifier/
├── cloud_classifier.py      # Clasificador basado en reglas
├── nlp_classifier.py        # Clasificador con NLP (con argparse)
├── ejemplo_uso.py          # Ejemplos del clasificador básico
├── ejemplo_nlp.py          # Ejemplos del clasificador con NLP
├── ejemplo_metodos.py      # Ejemplos de métodos individuales
├── ejemplo_argparse.py     # Ejemplos de uso con argparse
├── requirements.txt        # Dependencias
├── setup.py               # Script de configuración
└── README.md              # Documentación
```

## 🧪 Ejecutar Ejemplos

```bash
# Ejemplos del clasificador básico
python ejemplo_uso.py

# Ejemplos del clasificador con NLP
python ejemplo_nlp.py

# Ejemplos de métodos individuales
python ejemplo_metodos.py

# Ejemplos de uso con argparse
python ejemplo_argparse.py
```

## 🔌 Configuración de OpenRouter

Para usar el clasificador con NLP, necesitas:

1. **Cuenta en OpenRouter**: Regístrate en [openrouter.ai](https://openrouter.ai)
2. **API Key**: Obtén tu API key desde el dashboard
3. **Configuración**: Reemplaza la API key en `nlp_classifier.py` o usa `--api-key`

```python
API_KEY = "tu-api-key-de-openrouter"
```

## 🤝 Contribuir

Para mejorar el clasificador:

1. Agregar nuevas palabras clave a los arrays correspondientes
2. Mejorar los patrones de lenguaje natural
3. Ajustar el sistema de puntuación
4. Agregar nuevos tipos de servicios
5. Optimizar los prompts para el modelo NLP
6. Agregar más ejemplos de entrenamiento
7. Crear nuevos métodos de clasificación
8. Agregar nuevas opciones de línea de comandos

## 📝 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT. 