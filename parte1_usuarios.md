Vamos por partes: primero un mapa y luego la **Parte 1 (usuarios)** completa. Uso **números inventados**, no los del Perú, y no salto álgebra.

## El mapa

| Parte | Pregunta | En el paper |
|---|---|---|
| **1. Usuarios** | ¿Quién usa Yape, Plin o ambas? | Sección 3, lemas 1 y 2 |
| 2. Bienestar | ¿Quién gana y quién pierde al interoperar? | Props. 1 a 3 |
| 3. Comercios | ¿Qué pasa si se abre el P2P y no el QR? | Props. 4 y 5 |
| 4. Inversión | ¿Las billeteras dejan de invertir? | Prop. 6 |

**La idea del paper en tres frases:** quien usa dos billeteras les hace un favor a los demás, porque todos pueden pagarle. La interoperabilidad le quita la razón para tener las dos. Si la conexión es mala, la gente deja una billetera **antes** de que la conexión la reemplace bien, y otros pierden acceso a ella.

---

# Parte 1: los usuarios

## 1.1 Los símbolos

| Símbolo | En palabras | Ejemplo |
|---|---|---|
| **x** | gusto de cada persona: 0 = fan de Yape, 1 = fan de Plin | de 0 a 1 |
| **t** | cuánto molesta usar la billetera que no es la tuya | 10 |
| **s_A, s_B** | valor propio de Yape y de Plin | 4,2 y 3,2 |
| **β** | cuánto vale poder pagarle a *toda* la población | 8 |
| **θ** | fracción de pagos Yape–Plin que se completan | 0 al inicio |
| **κ** | costo extra de manejar dos apps | 0 |
| **D_A, D_B, D_M** | fracción que usa solo Yape, solo Plin y ambas | se calculan |

Hay una masa 1 de personas repartidas uniformemente en x, y el P2P es gratis.

## 1.2 El alcance: ¿a cuánta gente puedo pagarle?

Si solo tengo Yape, llego sin problema a quienes usan solo Yape y a quienes usan ambas. A los de **solo Plin** llego con probabilidad θ:

```
R_A = D_A + D_M + θ·D_B
```

Como D_A + D_M = 1 − D_B:

```
R_A = 1 − D_B + θ·D_B = 1 − (1−θ)·D_B
```

Igual para quien solo tiene Plin: `R_B = 1 − (1−θ)·D_A`. Quien tiene ambas llega a todos: `R_M = 1`.

**Fíjate en esto, porque de aquí sale todo el paper:** al usuario de solo Yape lo perjudican dos cosas multiplicadas: que los pagos fallen **(1−θ)** y que haya mucha gente con solo Plin **(D_B)**. Subir θ reduce lo primero, pero puede **aumentar** lo segundo.

## 1.3 Las tres opciones

```
Solo Yape:   U_A = s_A + β·R_A − t·x
Solo Plin:   U_B = s_B + β·R_B − t·(1−x)
Ambas:       U_M = s_A + s_B − κ + β − t
```

Cada una es *valor propio + valor de la red − molestia*. Quien usa ambas paga las dos molestias: `t·x + t·(1−x) = t`. Por eso **U_M no depende de x ni de θ**.

## 1.4 ¿Cuándo conviene agregar la segunda billetera?

**Alguien con Yape piensa en agregar Plin.** Está indiferente si U_A = U_M:

```
s_A + β·R_A − t·x = s_A + s_B − κ + β − t
```

Cancelo s_A y ordeno:

```
t − t·x = s_B − κ + β − β·R_A
t(1−x) = (s_B − κ) + β(1 − R_A)
```

Como 1 − R_A = (1−θ)D_B:

```
t(1−x) = (s_B − κ) + β(1−θ)·D_B
```

Defino dos abreviaturas: **v_B = s_B − κ** (valor propio de Plin como segunda billetera) y **b = β(1−θ)** (el valor de la red que *no* se comparte). La persona indiferente, x₁, cumple:

```
t(1 − x₁) = v_B + b·D_B          ← frontera 1
```

A la izquierda está la molestia de agregar Plin. A la derecha, lo que gana: el valor propio de Plin más la gente a la que no podía pagarle.

**Alguien con Plin piensa en agregar Yape** (U_B = U_M). Con los mismos pasos:

```
t·x₂ = v_A + b·D_A               ← frontera 2
```

La línea queda dividida así:

```
0 ------------ x₁ ------------ x₂ ------------ 1
   solo Yape        ambas          solo Plin
   D_A = x₁      D_M = x₂−x₁      D_B = 1−x₂
```

**La asimetría clave:** agregar Yape te conecta con D_A (muchos); agregar Plin, con D_B (pocos). Por eso hay más fans de Plin que agregan Yape que al revés.

## 1.5 El equilibrio

Mi decisión depende de D_A y D_B, que dependen de las decisiones de todos. Reemplazo x₁ = D_A y x₂ = 1 − D_B en las fronteras:

```
t(1 − D_A) = v_B + b·D_B    →    t·D_A + b·D_B = t − v_B
t(1 − D_B) = v_A + b·D_A    →    b·D_A + t·D_B = t − v_A
```

**Sumo** las dos, con V = v_A + v_B:

```
(t+b)(D_A + D_B) = 2t − V    →    S ≡ D_A + D_B = (2t − V)/(t + b)
```

**Resto** la segunda de la primera, con Δ = v_A − v_B (la ventaja de Yape):

```
(t−b)(D_A − D_B) = Δ         →    d ≡ D_A − D_B = Δ/(t − b)
```

Y de ahí: `D_A = (S+d)/2`, `D_B = (S−d)/2`, `D_M = 1 − S`.

- **S** es cuánta gente usa *una sola* billetera. Si b cae, S sube: hay menos gente con ambas.
- **d** es la ventaja de Yape en usuarios exclusivos. La red la **amplifica**, porque se divide entre t − b, que es menor que t.

Esto vale mientras haya gente con ambas (V + b > t) y con solo Plin (S > d). Si nadie usa ambas, la frontera es única y `D_A = (1+d)/2`, `D_B = (1−d)/2`.

## 1.6 El ejemplo con θ = 0

Con κ = 0: v_A = 4,2; v_B = 3,2; V = 7,4; Δ = 1; b = 8.

```
S = (20 − 7,4)/18 = 0,70        d = 1/(10 − 8) = 0,50
D_A = 0,60      D_B = 0,10      D_M = 0,30
```

Compruebo que nadie quiera cambiarse, con R_A = 0,9 y R_B = 0,4:

| Persona | Solo Yape | Solo Plin | Ambas | Elige |
|---|---|---|---|---|
| x = 0,30 | **8,4** | −0,6 | 5,4 | Solo Yape ✓ |
| x = 0,70 | 4,4 | 3,4 | **5,4** | Ambas ✓ |
| x = 0,95 | 1,9 | **5,9** | 5,4 | Solo Plin ✓ |

Mira a la persona de x = 0,70: **prefiere Plin** (está más cerca de 1), pero tiene también Yape porque allí está la mayoría.

## 1.7 ¿Por qué se exige β < t?

Si espero que b·D cambie en 1 punto, mi frontera se mueve 1/t puntos. Entonces, si cambian las expectativas sobre los demás, **las decisiones cambian a lo más b/t veces eso**. Con b < t, cada ronda de ajuste es más chica que la anterior y todo converge a **un único equilibrio** (lema 1). Con β > t los efectos se podrían amplificar sin freno, y podría ganar una u otra billetera según lo que la gente crea.

## 1.8 Adelanto: qué pasa cuando sube θ

| θ | b | D_A | D_B | D_M | R_A (solo Yape) | R_B (solo Plin) |
|---|---|---|---|---|---|---|
| 0 | 8 | 0,600 | 0,100 | 0,300 | **0,900** | 0,400 |
| 0,25 | 6 | 0,519 | 0,269 | 0,213 | **0,798** | 0,611 |
| 0,50 | 4 | 0,533 | 0,367 | 0,100 | **0,817** | 0,733 |
| 1 | 0 | 0,550 | 0,450 | 0 | **1,000** | 1,000 |

Con θ = 0,25, los usuarios de **solo Yape** pasan de llegar al 90% a llegar al **80%** de la gente: *la interoperabilidad los empeoró*. Muchos fans de Plin dejaron Yape (D_B casi se triplica), y solo 1 de cada 4 pagos hacia ellos se completa. Con θ = 1 ya todos llegan a todos.

Este ejemplo es exagerado a propósito: las redes son muy desiguales y β es alto.

## 1.9 Qué tan creíbles son los supuestos

| Supuesto | Crítica honesta |
|---|---|
| **P2P gratis** | Creíble: el BCRP lo documenta |
| **Agregar una billetera cuesta su distancia completa** | Discutible: para un cliente de BBVA, Plin viene dentro de su app |
| **La segunda billetera aporta todo su valor propio** | Discutible: quizá las dos hacen casi lo mismo. Nos aparta de Doganoglu y Wright |
| **El efecto de red es lineal** | Fuerte: en la realidad importan *tus* contactos, no toda la población |
| **β igual para todos** | **El más delicado**: con usuarios intensivos, el daño puede desaparecer |
| **Todos usan al menos una** | Deja fuera a quien solo usa efectivo |
| **Gustos uniformes** | Cómodo, pero no esencial para las Props. 1 y 2. La 3 sí lo usa |
| **θ es una fracción de pagos** | Simplifica: junta rechazos, demoras y falta de funciones |

---

**Antes de pasar a la Parte 2, dime si quedó claro:**
1. Por qué `R_A = 1 − (1−θ)·D_B`.
2. De dónde salen las dos fronteras.
3. Por qué en la tabla 1.8 el alcance de los de solo Yape **baja** y luego sube.

El punto 3 es el corazón del paper. Si alguno no quedó, me detengo ahí.
