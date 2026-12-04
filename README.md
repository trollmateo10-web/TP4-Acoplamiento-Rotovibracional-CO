# TP4: Acoplamiento rotovibracional en moléculas diatómicas heteronucleares (CO)

Repositorio con los datos experimentales y códigos en Python utilizados para el análisis del espectro de absorción infrarrojo (FTIR) del monóxido de carbono ($\text{CO}$), correspondiente a la práctica 4 de **Experimentos Cuánticos I** (Facultad de Ciencias Exactas, UNLP).

## Autores
* Agustín Arias Duval
* Mateo David Yánez Peña
* Juan Uribarri Bonafe
* Martina Vargas

---

## Descripción del experimento
Se analizaron las ramas $P$ y $R$ del tono fundamental ($v = 0 \rightarrow 1$) y del primer sobretono ($v = 0 \rightarrow 2$) del $\text{CO}$ mediante tres modelos rotovibracionales:
1. **Rotor rígido (lineal):** $\tilde{\nu}(m) = \tilde{\nu}_0 + 2Bm$
2. **Acoplamiento rotación-vibración (cuadrático):** $\tilde{\nu}(m) = \tilde{\nu}_0 + (B_{v'} + B_{v''})m + (B_{v'} - B_{v''})m^2$
3. **Rotor no rígido con distorsión centrífuga (cúbico):** $\tilde{\nu}(m) = \tilde{\nu}_0 + (B_{v'} + B_{v''})m + (B_{v'} - B_{v''})m^2 - 4Dm^3$

Combinando los centros de banda de ambas regiones mediante el **potencial de Morse**, se determinaron las constantes vibracionales anarmónicas y parámetros estructurales de la molécula.

---

## Principales resultados obtenidos

### Parámetros rotacionales y estructurales (Modelo cuadrático - Tono fundamental)
| Parámetro | Valor experimental | Referencia (Irikura / NIST) |
| :--- | :---: | :---: |
| $\tilde{\nu}_{0\rightarrow 1}\ (\text{cm}^{-1})$ | $2143,23(3)$ | $2143,18$ |
| $B_e\ (\text{cm}^{-1})$ | $1,9254(7)$ | $1,9316023(7)$ |
| $\alpha_e\ (\text{cm}^{-1})$ | $0,0175(8)$ | — |
| $I_e\ (10^{-46}\ \text{kg}\cdot\text{m}^2)$ | $1,4539(5)$ | $1,4492$ |
| $R_e\ (\text{\AA})$ | $1,1300(2)$ | $1,12823$ |

### Parámetros anarmónicos y del potencial de Morse
| Parámetro | Valor experimental | Referencia (Irikura / NIST) |
| :--- | :---: | :---: |
| $\omega_e\ (\text{cm}^{-1})$ | $2169,68(8)$ | $2169,75589$ |
| $\omega_e x_e\ (\text{cm}^{-1})$ | $13,22(3)$ | $13,28803$ |
| $D_e\ (\text{eV})$ | $11,02(2)$ | $10,982$ |
| $k\ (\text{N/m})$ | $1901,7(1)$ | $1901,76$ |
| $a\ (\text{\AA}^{-1})$ | $2,321(2)$ | $2,3247$ |

---

## Estructura del repositorio
* `datos/`: Espectro de absorbancia FTIR del CO.
* `src/`: Scripts en Python para la detección de picos, asignación del índice $m$ y ajustes por cuadrados mínimos.
* `requirements.txt`: Dependencias necesarias para ejecutar los scripts.

## Cómo ejecutar el código
1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/trollmateo10-web/TP4-Acoplamiento-Rotovibracional-CO.git](https://github.com/trollmateo10-web/TP4-Acoplamiento-Rotovibracional-CO.git)
   cd TP4-Acoplamiento-Rotovibracional-CO
