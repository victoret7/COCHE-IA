# 📓 03. Cuadernos Explicados (Jupyter Notebooks)

El coche viene con una serie de ficheros interactivos donde vamos probando desde movimiento básico a inteligencia artificial (visión computacional). Aquí desglosamos los más importantes de la carpeta `archivos notebook/`.

## 1. Movimiento Básico (`01_basic_motion.ipynb`)
Ensayo primario. Sirve para calibrar la dirección y los motores.
- **Acción:** Crea la variable del coche `car = NvidiaRacecar()`. 
- **Prueba:** Se cambia el valor de `car.steering` (giro) y `car.throttle` (velocidad). Se usan valores de -1.0 a 1.0.

## 2. Cámara (`02_camera.ipynb`)
Permite visualizar lo que el Jetracer está "viendo" a través de la cámara conectada por CSI o USB.

> [!TIP]
> **Liberar la cámara:** Es importantísimo liberar siempre el objeto `cap` al terminar. Si la cámara se queda pillada, suele requerir reiniciar el servicio o el coche.
```python
# Botón de parada típico que verás en los cuadernos
def on_stop(b):
    global running
    running = False
    cap.release()
```

## 3. Detección de Formas y Colores (Señales de Tráfico)
A menudo encontraremos códigos basados en **Hue/Saturation/Value (HSV)** y filtrado de contornos. 
- **HSV rojo / azul**: Máscaras para diferenciar los bordes primarios de las señales.
- **Formas**: Se usa `cv2.approxPolyDP` para contar vértices. 
  - 3 vértices: Peligro o Ceda.
  - 8 vértices: Stop.
  - 4 vértices: Cuadrada.

## 4. Detección mediante Cascada (Haar/LBP)
Se utilizan archivos `.xml` pre-entrenados para reconocer semáforos, stops, etc. Este proceso incluye:
- Cargar cascades, por ejemplo `stop_cfizette_haar_19.xml`.
- Extraer regiones de color de HSV (Etapa 1).
- Aplicar `detectMultiScale` sobre la región gris para confirmar la señal (Etapa 2).

## 5. Entrenamiento Profundo (Deep Learning) - `05_train.ipynb`
Este cuaderno es muy pesado. Genera y entrena un modelo **MobileNetV2** sobre Pytorch (`.pth`).

> [!WARNING]
> La Jetson Nano tiene memoria unificada (4GB típicamente compartidos entre CPU y GPU). Al entrenar, el `BATCH_SIZE` no debe pasar de **32**, e `IMG_SIZE` ideal es 48 para no causar *Out Of Memory (OOM)*.

El cuaderno usa el dataset **GTSRB** (German Traffic Sign Recognition Benchmark). 
- El `num_workers=2` está optimizado para los 4 cores ARM del Jetson.
- Se hace recorte de "ROI" desde el CSV proporcionado para recortar la imagen antes de dársela a PyTorch.

## 6. Road Follower (`07_road_follower.ipynb`)
Es la culminación. Integra los resultados.
- Funciona como una máquina de estados o con inferencia en tiempo real. 
- Permite que el coche ajuste su giro de forma dinámica para mantenerse en la carretera basándose en las líneas del suelo y usando modelos optimizados como TensorRT.

---
[⬅️ Volver a Uso Básico](02_USO_BASICO.md) | [➡️ Siguiente: Posibles Errores](04_POSIBLES_ERRORES.md)
