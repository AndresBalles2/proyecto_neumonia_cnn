# Resumen de resultados (generado automáticamente)

**Datos:** 5856 imágenes · entrenamiento 3815 · validación 938 · prueba 624
· limpieza {'desarrollo_inicial': 5232, 'tras_quitar_duplicados': 5206, 'tras_quitar_solapamiento_con_test': 4753}

## Ajuste de hiperparámetros (cabeza sobre características de ResNet50)
| neuronas | dropout | lr | epocas | val_auc | val_loss |
|---|---|---|---|---|---|
| 256 | 0.3000 | 0.0003 | 30 | 0.9989 | 0.0686 |
| 128 | 0.3000 | 0.0003 | 30 | 0.9988 | 0.0603 |
| 256 | 0.3000 | 0.0010 | 23 | 0.9986 | 0.0734 |
| 64 | 0.3000 | 0.0003 | 27 | 0.9986 | 0.0572 |
| 64 | 0.3000 | 0.0010 | 26 | 0.9986 | 0.0642 |
| 128 | 0.3000 | 0.0010 | 16 | 0.9983 | 0.0763 |

Elegido: neuronas=256, dropout=0.3, lr=0.0003

## Modelos profundos
| modelo | backbone | minutos | epocas | parametros | val_auc | fase2_mejoro |
|---|---|---|---|---|---|---|
| resnet50_conv5 | resnet50 | 17.8000 | 17 | 24112513 | 0.9968 | True |
| resnet50_conv4_conv5 | resnet50 | 19.6000 | 17 | 24112513 | 0.9972 | True |
| densenet121_conv5 | densenet121 | 33.3000 | 25 | 7300161 | 0.9952 | True |

## Comparación en prueba (624 imágenes, umbral elegido en validación)
| modelo | umbral | exactitud | sensibilidad | especificidad | f1 | roc_auc | FP | FN |
|---|---|---|---|---|---|---|---|---|
| Clase mayoritaria | 0.500 | 0.625 | 1.000 | 0.000 | 0.769 | nan | 234 | 0 |
| Regresión logística | 0.572 | 0.785 | 0.982 | 0.457 | 0.851 | 0.912 | 127 | 7 |
| MLP (píxeles) | 0.812 | 0.814 | 0.951 | 0.585 | 0.865 | 0.911 | 97 | 19 |
| resnet50_conv5 | 0.492 | 0.907 | 0.979 | 0.786 | 0.929 | 0.971 | 50 | 8 |
| resnet50_conv4_conv5 | 0.561 | 0.917 | 0.977 | 0.816 | 0.936 | 0.972 | 43 | 9 |
| densenet121_conv5 | 0.121 | 0.840 | 0.990 | 0.590 | 0.885 | 0.968 | 96 | 4 |

**Mejor modelo (por AUC de validación):** resnet50_conv4_conv5 · umbral 0.561
IC 95 %: sensibilidad [0.961, 0.990] · especificidad [0.767, 0.862] · F1 [0.918, 0.953] · AUC [0.958, 0.983]

## Sobreajuste (mejor época de cada modelo)
| modelo | mejor_epoca | loss_train | loss_val | auc_train | auc_val | auc_test |
|---|---|---|---|---|---|---|
| resnet50_conv5 | 13 | 0.1179 | 0.1162 | 0.9945 | 0.9968 | 0.9706 |
| resnet50_conv4_conv5 | 13 | 0.0968 | 0.1179 | 0.9971 | 0.9972 | 0.9721 |
| densenet121_conv5 | 25 | 0.1224 | 0.1265 | 0.9928 | 0.9952 | 0.9682 |

## Grad-CAM: fracción del calor en el centro por grupo
| grupo | n | calor_centro_medio | prob_media |
|---|---|---|---|
| VP | 381 | 0.496 | 0.986 |
| VN | 191 | 0.551 | 0.093 |
| FP | 43 | 0.533 | 0.856 |
| FN | 9 | 0.464 | 0.285 |

## Prueba de bordes tapados
| prueba | exactitud | sensibilidad | especificidad | f1 | roc_auc | FP | FN |
|---|---|---|---|---|---|---|---|
| original | 0.917 | 0.977 | 0.816 | 0.936 | 0.972 | 43 | 9 |
| borde tapado (12%) | 0.780 | 0.997 | 0.419 | 0.850 | 0.952 | 136 | 1 |

Predicciones que cambian: 103 de 624 · Brier (prueba): 0.070
