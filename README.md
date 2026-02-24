# Proyecto de Infraestructura Declarativa: Kubernetes 🚀

Este proyecto consiste en el despliegue de una aplicación web utilizando **Kubernetes** bajo un modelo declarativo, aplicando mejores prácticas de escalabilidad, seguridad y gestión de configuración.

## ✍️ Justificación Técnica

Se ha seleccionado **Kubernetes** como tecnología de despliegue por su robustez en la orquestación de contenedores y su capacidad de auto-curación (self-healing). 

**Puntos clave de la arquitectura:**
- **Aislamiento**: Uso de un `Namespace` dedicado (`ta35-demo`) para organizar y proteger los recursos.
- **Alta Disponibilidad**: Configuración de un `Deployment` con **3 réplicas** distribuidas.
- **Seguridad**: Gestión de credenciales sensibles mediante `Secrets` y variables públicas mediante `ConfigMaps`.
- **Actualización Continua**: Estrategia de `RollingUpdate` para actualizaciones sin tiempo de inactividad.
- **Gestión de Salud**: Implementación de `Liveness` y `Readiness` probes para garantizar que el tráfico solo llegue a instancias saludables.

---

## 🛠️ Manifiestos Utilizados

Los archivos de configuración YAML se encuentran en este directorio:
1.  `namespace.yaml`: Definición del entorno lógico.
2.  `configmap.yaml`: Variables de entorno para la aplicación.
3.  `secret.yaml`: Credenciales de base de datos cifradas.
4.  `deployment.yaml`: Configuración de los pods, réplicas y health checks.
5.  `service.yaml`: Exposición del servicio mediante puerto `30007` (NodePort).

---

## 📸 Evidencias de Validación

### 1. Despliegue Exitoso (Pods en Running)
Se verifica que las 3 réplicas se encuentran en estado `Running` y listas para recibir tráfico.

![Pods en ejecución](evidencias/pods.png)

### 2. Exposición del Servicio (NodePort)
Validación del acceso externo a través del puerto definido.

![Servicio NodePort](evidencias/getsvc.png)

### 3. Configuración de Salud (Describe Deployment)
Evidencia de los Health Checks (Liveness/Readiness) y la inyección de secretos.

![Detalle del Deployment 1](evidencias/deployment1.png)
![Detalle del Deployment 2](evidencias/deployment2.png)

---

## 🚀 Instrucciones de Ejecución

Para replicar este entorno, ejecute los comandos en el siguiente orden:

```powershell
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

**Verificación Final:**
```powershell
kubectl get all -n ta35-demo
```
![Verificación de todos los recursos](evidencias/getAll2.png)
