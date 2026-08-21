# BAR-HEURISTICS

Este repositorio está pensado para re-estudiar métodos heurísticos aplicables al MILP realizado en mi proyecto de grado "Proyecto 053-20 Biasioli Keh" de la FCEIA-UNR.

## 5.3.1 Definición de la red (Conjuntos y subconjuntos)

* **$N$**: Conjunto de las empresas donantes.
* **$S$**: Conjunto de las empresas donantes y el BAR ($S = \{0\} \cup N \cup \{n+1\}$).
* **$M_i$**: Conjunto de cargas que deben ser retiradas de la empresa $i$.
* **$V$**: Conjunto de vehículos propios del BAR.
* **$K$**: Conjunto de viajes que puede realizar cada vehículo ($k = 1, 2, ..., \kappa$).
* **$\delta^+(i)$**: Conjunto de nodos que son vértices de todo arco tal que $i$ es el nodo inicial.
* **$\delta^-(i)$**: Conjunto de nodos que son vértices de todo arco tal que $i$ es el nodo final.

## 5.3.2 Definición de variables

* **$X_{vkij}$**: Variable binaria que define si el vehículo $v$, en el viaje $k$, viaja del nodo $i$ al nodo $j$.
* **$Y_{im}$**: Variable binaria que define si el vehículo tercerizado debe ir al nodo $i$, a buscar la carga $m$.
* **$X_{vk}^A$**: Variable binaria que define si el vehículo $v$ realiza el almuerzo luego del viaje $k$.
* **$X_v^{A'}$**: Variable binaria que define si el vehículo $v$ realiza el almuerzo antes de comenzar el primer viaje.
* **$H_{vkim}$**: Variable binaria que define si el vehículo $v$, en el viaje $k$, viaja al nodo $i$ a buscar la carga $m$.
* **$T_{vki}^{start}$**: Tiempo en el que el vehículo $v$, en el viaje $k$, empieza el servicio en el nodo $i$.
* **$T_v^{tot}$**: Tiempo total en el que el vehículo $v$ se encuentra fuera del BAR realizando las búsquedas de cargas.

## 5.3.3 Parámetros del modelo

* **$W_{im}$**: Peso de la carga $m$, perteneciente al nodo $i$.
* **$R_{im}$**: Volumen de la carga $m$, perteneciente al nodo $i$.
* **$Q_v^{carga}$**: Tiempo para realizar la carga del vehículo $v$ por unidad de volumen.
* **$Q_v^{descarga}$**: Tiempo para realizar la descarga del vehículo $v$ por unidad de volumen.
* **$Q_v^{vol}$**: Capacidad en volumen del vehículo $v$.
* **$Q_v^{peso}$**: Capacidad en peso del vehículo $v$.
* **$T_{ij}$**: Tiempo asociado al viaje desde el nodo $i$ al $j$.
* **$T_i^{cola}$**: Tiempo de espera en cola asociado al nodo $i$.
* **$T^{alm}$**: Tiempo dedicado para realizar el almuerzo.
* **$T^j$**: Duración de la jornada laboral de los choferes.
* **$A_i, B_i$**: Límite inferior y superior de la ventana de tiempo del nodo $i$.
* **$A^{chofer}, B^{chofer}$**: Límite inferior y superior de la jornada laboral de los choferes.
* **$A^{alm}, B^{alm}$**: Límite inferior y superior de la ventana de tiempo de almuerzo.
* **$C_{im}$**: Costo asociado a la búsqueda de la carga $m$ en el nodo $i$ por parte de un transporte tercerizado.
* **$C^{std}$**: Costo por unidad de tiempo asociado al transporte del BAR (vehículo y chofer).
* **$G, \mathcal{B}, C$**: Parámetros auxiliares numéricos ("Big M") suficientemente grandes para relajar restricciones.

## 5.3.4 Formulación matemática

### Función Objetivo
Minimizar el costo de disposición de la flota de vehículos del BAR y del servicio de fletes tercerizados.

$$
\min \sum_{i \in N} \sum_{m \in M_i} Y_{im} C_{im} + \sum_{v \in V} T_v^{tot} C^{std} \quad (5.1)
$$

### Restricciones de Ruteo y Conservación de Flujo
Garantizan que no se visite más de una vez cada donante por viaje, el equilibrio de flujo, y que cada viaje inicie y termine en el BAR.

$$
\sum_{j \in \delta^+(i)} X_{vkij} \le 1 \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.2)
$$

$$
\sum_{i \in \delta^-(j)} X_{vkij} \le 1 \quad \forall j \in N, \forall k \in K, \forall v \in V \quad (5.3)
$$

$$
\sum_{j \in \delta^-(i)} X_{vkji} - \sum_{j \in \delta^+(i)} X_{vkij} = 0 \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.4)
$$

$$
\sum_{j \in \delta^+(0)} X_{vk0j} = 1 \quad \forall k \in K, \forall v \in V \quad (5.5)
$$

$$
\sum_{i \in \delta^-(n+1)} X_{vki,n+1} = 1 \quad \forall k \in K, \forall v \in V \quad (5.6)
$$

### Restricciones de Recolección (Pick-Up) y Capacidad
Indican que se puede recoger una carga solo si se visita el nodo, evita visitas sin recolección, asegura la búsqueda de todas las cargas y respeta los límites de peso y volumen.

$$
\sum_{m \in M_i} H_{vkim} \le G \sum_{j \in \delta^-(i)} X_{vkji} \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.7)
$$

$$
\sum_{m \in M_i} H_{vkim} \ge \sum_{j \in \delta^+(i)} X_{vkij} \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.8)
$$

$$
\left( \sum_{v \in V} \sum_{k \in K} H_{vkim} \right) + Y_{im} = 1 \quad \forall i \in N, \forall m \in M_i \quad (5.9)
$$

$$
\sum_{i \in N} \sum_{m \in M_i} H_{vkim} W_{im} \le Q_v^{peso} \quad \forall k \in K, \forall v \in V \quad (5.10)
$$

$$
\sum_{i \in N} \sum_{m \in M_i} H_{vkim} R_{im} \le Q_v^{vol} \quad \forall k \in K, \forall v \in V \quad (5.11)
$$

### Restricciones de Tiempos y Ventanas Horarias
Definen los tiempos de inicio de servicio en nodos (cumpliendo como eliminación de subtours MTZ) y ajustan la operación a las ventanas de tiempo del donante.

$$
T_{vki}^{start} + \sum_{m \in M_i} H_{vkim} R_{im} Q_v^{carga} + T_{ij} + T_j^{cola} - T_{vkj}^{start} \le (1 - X_{vkij}) \mathcal{B} \quad \forall i, j \in S, \forall k \in K, \forall v \in V \quad (5.12)
$$

$$
T_{vki}^{start} \ge A_i \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.13)
$$

$$
T_{vki}^{start} \le B_i + T_i^{cola} \quad \forall i \in N, \forall k \in K, \forall v \in V \quad (5.14)
$$

### Restricciones de Jornada Laboral del Chofer
Limita el tiempo total de trabajo respetando el inicio y fin del turno.

$$
T_{v,k=1,i=0}^{start} \ge A^{chofer} \quad \forall v \in V \quad (5.15)
$$

$$
T_{v,k=\kappa,i=n+1}^{start} + \left( \sum_{i \in N} \sum_{m \in M_i} R_{im} H_{v,k=\kappa,im} \right) Q_v^{descarga} \le B^{chofer} \quad \forall v \in V \quad (5.16)
$$

$$
T_{v,k=\kappa,i=n+1}^{start} - T_{v,k=1,i=0}^{start} + \left( \sum_{i \in N} \sum_{m \in M_i} R_{im} H_{v,k=\kappa,im} \right) Q_v^{descarga} \le T^j \quad \forall v \in V \quad (5.17)
$$

### Restricciones de Almuerzo y Continuidad entre Viajes
Garantiza y ubica temporalmente el tiempo de almuerzo, así como la secuencia temporal continua entre viajes consecutivos.

$$
\sum_{k \in K} X_{vk}^A + X_v^{A'} = 1 \quad \forall v \in V \quad (5.18)
$$

$$
(A^{alm} + T^{alm}) X_{vk}^A \le T_{v,k+1,i=0}^{start} \quad k=1,2,...,\kappa-1, \forall v \in V \quad (5.19)
$$

$$
(A^{alm} + T^{alm}) X_v^{A'} \le T_{v,k=1,i=0}^{start} \quad \forall v \in V \quad (5.20)
$$

$$
B^{alm} + T^{alm} + (1 - X_{vk}^A) C \ge T_{v,k+1,i=0}^{start} \quad k=1,2,...,\kappa-1, \forall v \in V \quad (5.21)
$$

$$
T_{v,k,i=n+1}^{start} + \left( \sum_{i \in N} \sum_{m \in M_i} R_{im} H_{vkim} \right) Q_v^{descarga} - (1 - X_{vk}^A) C \le B^{alm} + T^{alm} \quad \forall v \in V, \forall k \in K \quad (5.22)
$$

$$
T_{v,k,i=n+1}^{start} + \left( \sum_{i \in N} \sum_{m \in M_i} R_{im} H_{vkim} \right) Q_v^{descarga} + T^{alm} X_{vk}^A \le T_{v,k+1,i=0}^{start} \quad k=1,2,...,\kappa-1, \forall v \in V \quad (5.23)
$$

$$
\sum_{k \in K} \left( T_{v,k,i=n+1}^{start} - T_{v,k,i=0}^{start} \right) = T_v^{tot} \quad \forall v \in V \quad (5.24)
$$

### Dominio y Naturaleza de las Variables

$$
X_{vkij} \in \{0, 1\} \quad \forall v \in V, \forall k \in K, \forall i \in S, \forall j \in S \quad (5.25)
$$

$$
Y_{im} \in \{0, 1\} \quad \forall i \in N, \forall m \in M_i \quad (5.26)
$$

$$
X_{vk}^A \in \{0, 1\} \quad \forall v \in V, \forall k \in K \quad (5.27)
$$

$$
X_v^{A'} \in \{0, 1\} \quad \forall v \in V \quad (5.28)
$$

$$
H_{vkim} \in \{0, 1\} \quad \forall v \in V, \forall k \in K, \forall i \in N, \forall m \in M_i \quad (5.29)
$$

$$
T_{vki}^{start} \ge 0 \quad \forall v \in V, \forall k \in K, \forall i \in S \quad (5.30)
$$

$$
T_v^{tot} \ge 0 \quad \forall v \in V \quad (5.31)
$$