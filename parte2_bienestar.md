# Parte 2: bienestar de los usuarios (Props. 1 a 3)

Sigue el **mismo ejemplo inventado** de la Parte 1: t = 10, β = 8, κ = 0, v_A = 4,2, v_B = 3,2.

## 2.1 Las preguntas

| Pregunta | Resultado |
|---|---|
| ¿Alguien pierde si la conexión es **perfecta** (θ = 1)? | Prop. 1: nadie |
| ¿Alguien pierde si la conexión es **parcial**? | Prop. 2: puede pasar, y decimos cuándo |
| ¿Desde qué calidad vale la pena? | Prop. 3: hay una calidad mínima única |

En toda esta parte el valor propio de cada billetera (s_A y s_B) **no cambia** con θ. Eso se relaja en la Parte 4.

---

## 2.2 Proposición 1: con θ = 1 nadie pierde

Son tres pasos:

1. Con θ = 1, quien tiene solo Yape llega a todos: `R_A = 1 − (1−1)·D_B = 1`. Igual para Plin. Y quien tiene ambas ya llegaba a todos.
2. Toma a una persona cualquiera y supón que **no cambia lo que hacía**. Su valor propio y su molestia son los mismos, y su alcance es igual o mayor. No puede estar peor.
3. Si además cambia de opción, es porque le conviene más todavía.

Comprobación con tres personas (utilidad de su mejor opción):

| Persona | θ = 0 | θ = 1 |
|---|---|---|
| x = 0,30 | 8,4 (solo Yape) | **9,2** (solo Yape) |
| x = 0,70 | 5,4 (ambas) | **8,2** (solo Plin) |
| x = 0,95 | 5,9 (solo Plin) | **10,7** (solo Plin) |

**Lo valioso:** no usa que los gustos sean uniformes ni que β sea igual para todos. Entonces, con calidades y precios dados, **todo daño a los usuarios viene de una conexión imperfecta**.

**Crítica honesta:** la prueba es de una línea. Es una proposición útil para ordenar, no un hallazgo difícil. Depende por completo de que θ = 1 sea alcanzable y de que s_A, s_B no cambien.

---

## 2.3 ¿Cómo cambia el alcance si θ sube un poquito?

El alcance de los de solo Yape es `R_A = 1 − (1−θ)·D_B`. Derivo respecto de θ (producto de dos cosas que cambian):

```
dR_A/dθ =      D_B        −   (1−θ)·dD_B/dθ
            efecto directo      efecto multihoming
              (bueno)                (malo)
```

- **Directo:** de los D_B a quienes no llegaba, ahora fallan menos pagos.
- **Multihoming:** D_B *crece*, porque gente que tenía ambas deja Yape y pasa a ser menos alcanzable.

En el ejemplo, con θ = 0:

```
dD_B/dθ = 1,156
dR_A/dθ = 0,10 − 1,156 = −1,056
```

El efecto directo es chico (solo hay 10% con solo Plin) y el otro es enorme.

## 2.4 De dónde sale esa derivada

Parto de las dos ecuaciones del equilibrio (Parte 1):

```
t·D_A + b·D_B = t − v_B
b·D_A + t·D_B = t − v_A
```

Las derivo respecto de **b** (la prima significa "derivada respecto de b"). El lado derecho no depende de b:

```
t·D_A' + (D_B + b·D_B') = 0
(D_A + b·D_A') + t·D_B' = 0
```

Pongo nombre a los dos paréntesis, que son las derivadas de b·D_B y de b·D_A:

```
X ≡ D_B + b·D_B'          Y ≡ D_A + b·D_A'
```

Entonces `D_A' = −X/t` y `D_B' = −Y/t`. Reemplazo D_B' en X, y D_A' en Y:

```
X = D_B − (b/t)·Y
Y = D_A − (b/t)·X
```

Meto la segunda en la primera:

```
X = D_B − (b/t)·D_A + (b²/t²)·X
X·(1 − b²/t²) = D_B − (b/t)·D_A
```

Con `K ≡ 1 − b²/t²`, que es **positivo porque b < t**:

```
X = [D_B − (b/t)·D_A] / K          Y = [D_A − (b/t)·D_B] / K
```

Compruebo el número de 2.3, con θ = 0 (D_A = 0,6, D_B = 0,1, b/t = 0,8, K = 1 − 0,64 = 0,36):

```
Y = (0,6 − 0,8·0,1)/0,36 = 0,52/0,36 = 1,444
D_B' = −Y/t = −0,1444                  (derivada respecto de b)
dD_B/dθ = D_B' · (db/dθ) = −0,1444 · (−8) = 1,156   ✓
```

## 2.5 Proposición 2: quién pierde

La utilidad de los de solo Yape depende de θ solo por β·R_A:

```
β·R_A = β − β(1−θ)·D_B = β − b·D_B
```

Su derivada respecto de θ es la derivada respecto de b multiplicada por db/dθ. Como `b = β(1−θ)`, `db/dθ = −β`:

```
d(β·R_A)/dθ = (−X)·(−β) = β·X
```

Entonces **los de solo Yape pierden si y solo si X < 0**:

```
D_B − (b/t)·D_A < 0      ⟺      b/t > D_B/D_A ≡ r
```

- **b/t**: qué tan fuerte reacciona la gente a la red no compartida.
- **r**: qué tan parejas son las redes exclusivas (1 = iguales; cerca de 0 = muy desiguales).

En palabras: *pierden si la reacción es fuerte y las redes son muy desiguales.*

Los de **solo Plin** perderían si Y < 0, es decir `b/t > D_A/D_B`. Como D_A ≥ D_B, la derecha es al menos 1, y b/t < 1: **nunca pierden**. Los de **ambas** tampoco, porque U_M no depende de θ.

En el ejemplo con θ = 0: r = 0,10/0,60 = 0,167 y b/t = 0,8. Como 0,8 > 0,167, **los de solo Yape pierden**.

## 2.6 ¿Y la suma de todos?

Llamo **CS** a la utilidad total. Quien está justo en una frontera es indiferente: cambiarse no le suma ni le quita. Por eso basta sumar lo que les pasa a los que **no** se mueven:

```
dCS/dθ = D_A·(β·X) + D_B·(β·Y) + D_M·0
```

Reemplazo X y Y:

```
dCS/dθ = (β/K)·[ D_A·D_B − (b/t)·D_A² + D_A·D_B − (b/t)·D_B² ]
       = (β/K)·[ 2·D_A·D_B − (b/t)·(D_A² + D_B²) ]
```

Es negativa cuando `(b/t)(D_A² + D_B²) > 2·D_A·D_B`. Divido todo entre D_A²:

```
(b/t)·(1 + r²) > 2r      ⟺      b/t > 2r/(1 + r²)
```

En el ejemplo, con θ = 0:

```
2r/(1+r²) = 0,3333/1,0278 = 0,324     y     0,8 > 0,324   → la suma también cae
Pierden los de solo Yape:  0,60 × (−8,444) = −5,067
Ganan los de solo Plin:    0,10 × (11,556) = +1,156
Suma:                                         −3,911
```

Fíjate que `2r/(1+r²) ≥ r`: es **más difícil** que caiga la suma que perjudicar a los de solo Yape.

| Con θ = 0 | Condición en el ejemplo | ¿Se cumple? |
|---|---|---|
| Pierden los de solo Yape | 0,8 > 0,167 | Sí |
| Cae la suma | 0,8 > 0,324 | Sí |
| Pierden los de solo Plin | 0,8 > 6 | No |

## 2.7 Por qué esto es una externalidad

Quien deja Yape es casi indiferente: pierde casi nada. Pero **los de solo Yape dejan de poder pagarle siempre**, y eso no entra en su cuenta. Es como quien deja de contestar uno de sus dos teléfonos: a esa persona le da igual; a quienes solo tenían ese número, no.

---

## 2.8 Proposición 3: la curva es convexa

Reescribo dCS/dθ con S y d. Como `D_A = (S+d)/2` y `D_B = (S−d)/2`:

```
D_A·D_B     = (S+d)(S−d)/4 = (S² − d²)/4
D_A² + D_B² = [(S+d)² + (S−d)²]/4 = (S² + d²)/2
```

Reemplazo en el corchete:

```
2·(S² − d²)/4 − (b/t)(S² + d²)/2
  = [ t(S² − d²) − b(S² + d²) ] / (2t)
  = [ S²(t − b) − d²(t + b) ] / (2t)
```

Y como `K = (t² − b²)/t² = (t−b)(t+b)/t²`, es decir `1/K = t²/[(t−b)(t+b)]`:

```
dCS/dθ = β · t²/[(t−b)(t+b)] · [ S²(t − b) − d²(t + b) ] / (2t)

dCS/dθ = (βt/2) · [ S²/(t+b)  −  d²/(t−b) ]
```

Cuando θ sube, **b baja**. Miro cada término:

- `S = (2t−V)/(t+b)` sube y `1/(t+b)` sube → **el término bueno crece**.
- `d = Δ/(t−b)` baja y `1/(t−b)` baja → **el término malo se achica** (o queda en 0 si Δ = 0).

Entonces la pendiente **siempre va subiendo**. Eso es ser *convexa*: si baja al inicio, luego se endereza.

Cuando ya nadie usa ambas (`D_A = (1+d)/2`), la pendiente es:

```
dCS/dθ = (β/2)·[ 1 − t·d²/(t − b) ]
```

Sale de lo mismo: `β[2·D_A·D_B + b·(D_A·D_B' + D_B·D_A')]`, con `D_A·D_B = (1−d²)/4`, `D_B' = −d/[2(t−b)]` y `D_A' = −D_B'`. El segundo término queda `D_B'·(D_A − D_B) = D_B'·d`:

```
β·[ (1−d²)/2 − b·d²/(2(t−b)) ] = (β/2)·[ 1 − d²·(t−b+b)/(t−b) ] = (β/2)·[ 1 − t·d²/(t−b) ]
```

También crece con θ, y en el punto donde desaparece el multihoming la pendiente salta **hacia arriba**. Así que la curva es convexa en todo el tramo.

## 2.9 La calidad mínima

Junto las piezas:

1. La curva es convexa.
2. Termina más arriba de donde empezó: CS(1) > CS(0), por la Prop. 1.
3. Si empieza bajando, tiene que volver a cruzar el nivel inicial **una sola vez**.

Ese cruce es la **calidad mínima θ̂**. Por debajo, interoperar perjudica en suma; por encima, beneficia.

| θ | D_M | R_A (solo Yape) | CS | CS − CS(0) |
|---|---|---|---|---|
| 0 | 0,300 | 0,900 | 7,250 | 0 |
| 0,10 | 0,267 | 0,831 | 7,061 | −0,190 |
| 0,14 | 0,254 | 0,817 | **7,050** (mínimo) | −0,200 |
| 0,25 | 0,213 | 0,798 | 7,107 | −0,143 |
| **0,366** | | | **7,250** | **0 ← θ̂** |
| 0,50 | 0,100 | 0,817 | 7,494 | +0,244 |
| 0,675 | 0 | 0,860 | 7,946 | +0,696 |
| **0,772** | 0 | **0,900 ← θ̂_A** | | |
| 0,90 | 0 | 0,955 | 8,830 | +1,580 |
| 1 | 0 | 1,000 | 9,225 | +1,975 |

**Dos calidades mínimas distintas:**
- En **suma**, basta θ = 0,366.
- Para que los de **solo Yape** recuperen su alcance, hace falta θ = 0,772.

Entre 0,366 y 0,772 la sociedad gana, pero los usuarios del líder todavía tienen menos alcance que al inicio.

Compruebo CS en los extremos. Cada grupo aporta su valor menos el promedio de la molestia:

```
θ = 0:  solo Yape: 0,6·(4,2 + 8·0,9) − 10·0,6²/2 = 6,84 − 1,80 = 5,04
        solo Plin: 0,1·(3,2 + 8·0,4) − 10·0,1²/2 = 0,64 − 0,05 = 0,59
        ambas:     0,3·(7,4 + 8 − 10)            = 1,62
        CS = 7,25 ✓

θ = 1:  solo Yape: 0,55·(4,2 + 8) − 10·0,55²/2 = 6,710 − 1,5125 = 5,1975
        solo Plin: 0,45·(3,2 + 8) − 10·0,45²/2 = 5,040 − 1,0125 = 4,0275
        CS = 9,225 ✓
```

## 2.10 Corolario: el mercado inclinado

¿Qué pasa si al inicio **nadie** usa solo Plin? Otro ejemplo inventado: v_A = 4,25, v_B = 2,75, con los mismos t y β.

| θ | D_A | D_B | D_M | CS |
|---|---|---|---|---|
| 0 | 0,725 | **0** | 0,275 | 7,628 |
| 0,20 | 0,605 | 0,188 | 0,207 | 7,005 |
| 1 | 0,575 | 0,425 | 0 | 9,056 |

Al inicio **todos tienen Yape** y todos son alcanzables desde allí. Una conexión mala hace que algunos dejen Yape y **parte en dos una red que estaba unida**. Aquí la calidad mínima sube a θ̂ = 0,63.

## 2.11 Qué tan creíble es todo esto

| Punto | Crítica honesta |
|---|---|
| **La Prop. 1** | Simple, pero muy robusta |
| **La Prop. 2** | Sus condiciones generales valen para cualquier distribución continua de gustos; `b/t > r` y `2r/(1+r²)`, solo con gustos uniformes |
| **La Prop. 3** | Probada **solo con gustos uniformes** |
| **Usuarios intensivos** | Si quienes están por dejar Yape la usan poco, el daño se achica. Con dos tipos de usuarios (6 casos) **no apareció daño**. Es la mayor debilidad |
| **¿Es grande en la realidad?** | Este ejemplo es exagerado a propósito. No hay que sacar de aquí que el caso peruano sea así |
| **Novedad** | La asimetría del multihoming ya está en Crémer, Rey y Tirole (2000). Lo nuestro es la condición de bienestar y la calidad mínima |

---

**Antes de pasar a la Parte 3, dime si quedó claro:**
1. Los dos efectos de `dR_A/dθ` (directo y multihoming).
2. Por qué los de solo Yape pierden si `b/t > r`, y por qué los de solo Plin nunca.
3. Por qué la curva convexa implica **una sola** calidad mínima.
