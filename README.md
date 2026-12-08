# Eliminador de Zumbido de 60 Hz

**Universidad de El Salvador**  
**Facultad de Ingeniería y Arquitectura**  
**Asignatura:** Tratamiento Digital de la Señal - TDS115

### Integrantes

* Melvin Antonio Hernández Patriz
* Brian Alexander Mártir Fraile
* Donato Isaac Surio Guevara

\---

## Descripción del Proyecto

La red eléctrica en El Salvador opera a una frecuencia de 60 Hz, lo que frecuentemente induce un "zumbido" (*hum*) electromagnético en equipos de grabación de audio e instrumentos sin aislamiento o puesta a tierra adecuados\[cite: 1, 3]. Este proyecto consiste en el diseño e implementación de un filtro digital de rechazo de banda (*notch* IIR) en Python para eliminar esta interferencia específica en grabaciones de voz y música sin alterar significativamente el espectro útil del audio\[cite: 1].

## Objetivos

### Objetivo General

Eliminar la interferencia electromagnética de 60 Hz en señales de audio mediante el diseño e implementación de un filtro digital *notch* IIR en Python\[cite: 1].

### Objetivos Específicos

1. Diseñar y simular un filtro *notch* IIR centrado en 60 Hz, logrando una atenuación teórica mínima de 40 dB\[cite: 1, 3].
2. Procesar al menos 2 señales de audio (una sintética y una real) validando el comportamiento del algoritmo en Python\[cite: 1].
3. Medir la efectividad del filtrado comprobando una reducción de al menos 95% de la amplitud del pico de 60 Hz en el análisis espectral (FFT)\[cite: 1, 3].

## Alcance

* **Nivel Mínimo:** Contaminación de un audio limpio con un tono sintético de 60 Hz generado en Python, diseño del filtro *notch* y verificación de su espectro y atenuación\[cite: 1, 4].
* **Nivel Esperado:** Aplicación del algoritmo a una grabación real con zumbido inducido, mostrando el contraste del antes y después\[cite: 1, 4].
* **Extra:** Análisis del factor de calidad ($Q$)\[cite: 4].
* **Fuera de alcance:** Procesamiento en tiempo real con hardware dedicado; todo el procesamiento se realizará en diferido y 100% por software\[cite: 1, 4, 5].

## Especificaciones Técnicas y Herramientas

* **Rango de frecuencias:** Señal de audio estándar, banda vocal (20 Hz a 20 kHz)\[cite: 1].
* **Parámetros de muestreo:** Frecuencia de muestreo ($f\_s$) de 44.1 kHz y resolución de 16 bits en formato `.wav`\[cite: 1, 4].
* **Algoritmo DSP:** Filtro IIR *Notch* (biquad)\[cite: 1].
* **Software y librerías:** Python 3, `numpy`, `scipy` (`scipy.signal`) y `matplotlib`\[cite: 1, 2].

## Cronograma de Trabajo

|Fase / Semana|Actividades Principales|Estado|
|-|-|-|
|**Semana 1**|Propuesta, alcance, implicaciones, creación de repositorio y recolección de señales\[cite: 2, 5].|Completado|
|**Semana 2**|Teoría, estado del arte, métodos y simulación inicial en Python\[cite: 2, 5].|Completado|
|**Semana 3**|Pruebas con grabaciones reales, mediciones finales, redacción de resultados y video\[cite: 2, 5].|Completado|

## Cómo reproducir los resultados (Fase Final)

### En Google Colab (recomendado)
1. Abra `Eliminador_de_zumbido_60_Hz.ipynb` en Colab.
2. Suba `voz_limpia.wav` y `zumbido_real.wav` a la carpeta Colab Notebooks en su Google Drive personal, o ponga `SUBIR_ARCHIVOS = True` en la primera celda.
3. Menú **Entorno de ejecución → Ejecutar todas**.
4. La última celda descarga `resultados_fase3.zip` con todas las figuras, tablas y audios.

### En una computadora
```bash
pip install numpy scipy matplotlib pandas ipywidgets jupyter
jupyter notebook proyecto_fase3.ipynb
```
Para leer audios que no sean WAV (`.m4a`, `.mp3`, `.ogg`) hace falta tener `ffmpeg` instalado.

## Parámetros principales (primera celda del notebook)

| Parámetro | Valor | Significado |
| --- | --- | --- |
| `F0` | 60.0 Hz | Frecuencia de la red en El Salvador |
| `Q` | 30 | Factor de calidad; ancho de banda a −3 dB = F0/Q = 2 Hz |
| `FS_OBJETIVO` | 44100 Hz | fs de la propuesta; las grabaciones a otra fs se remuestrean |
| `SNR_ENTRADA_DB` | 0 dB | Nivel del tono que se suma a la grabación A |
| `T_TRANSITORIO` | 1.0 s | Tiempo que se descarta al inicio (el notch se asienta en 0.73 s) |
| `ARMONICOS` | 3 | Notches de la cascada: 60, 120 y 180 Hz |

## Las dos mediciones

| Medición | Referencia | Archivo de resultados |
| --- | --- | --- |
| M1: magnitud del pico de 60 Hz en la FFT (ventana de Hann), en dB y en % de reducción | Teoría: −20·log10\|H(f)\| y objetivo 3 (≥ 95 %) | `tabla_m1_minimo.csv`, `tabla_m1_esperado.csv` |
| M2: comparación del RMS (contaminada, filtrada y limpia) | Grabación limpia / Parseval con \|H\|² | `tabla_resultados.csv`, `tabla_m2_esperado.csv` |

**Plan B (propuesta):** si en la grabación B el pico de 60 Hz no sobresale al menos 10 dB del ruido, el notebook le suma un tono sintético de 60 Hz y lo avisa. Si falta alguna grabación, usa una señal sintética de respaldo; esos resultados no son de señal real.

## Cómo grabar las señales
- **Grabación A:** 6–15 s de voz, con el celular desconectado y lejos de cargadores.
- **Grabación B:** 6–15 s con zumbido real. La propuesta prevé la grabadora cerca de un transformador casero; también sirve la laptop conectada a su cargador con un micrófono de cable, o un parlante con el cable de entrada suelto.
- Si la app lo permite, grabe en WAV y desactive la reducción de ruido, porque también quita el zumbido.


