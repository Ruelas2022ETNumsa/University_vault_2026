# Subnetting: ejercicios resueltos

**Método (formato pizarra)**

- **n IPs** = hosts por subred: $2^h-2\ge n$, máscara $=/(32-h)$
- **n subredes** = cantidad mínima: $2^s\ge n$, máscara $=/(\text{original}+s)$
- **#k** = número de subred a ubicar. Se cuenta desde 0, así que se usa $k-1$ en binario, con $s$ bits, colocado justo después de los bits de red.

---

## Ejercicio 1: 10.205.43.22/11

**Enunciado.** Dada la dirección $10.205.43.22/11$, se necesitan $100$ IPs por subred. Determinar la máscara y la subred número $10000$ (red, rango y broadcast).

**1. Red base**

$$205_{10}=11001101_2 \Rightarrow \text{con 3 bits de red: } 11000000_2=192$$

$$\text{Red base: } 10.192.0.0/11$$

**2. Bits de host y máscara**

$$2^h-2\ge 100 \Rightarrow 2^7-2=126 \Rightarrow h=7$$

$$32-7=\boxed{/25}=255.255.255.128$$

**3. Bits de subred**

$$25-11=14 \text{ bits} \quad (2^{14}=16384\ge 10000\ \checkmark)$$

**4. Subred #10000**

$$10000-1=9999=10011100001111_2 \quad (14\text{ bits})$$

$$10.\underbrace{110}_{\text{red}}\underbrace{10011}_{\text{subred}}.\underbrace{10000111}_{\text{subred}}.\underbrace{1}_{\text{subred}}\underbrace{0000000}_{\text{host}}$$

- 2.º octeto: $11010011_2=211$
- 3.er octeto: $10000111_2=135$
- 4.º octeto: $1\,0000000_2=128$

**5. Resultado**

| Red | Hosts | Broadcast |
| --- | --- | --- |
| 10.211.135.128/25 | 10.211.135.129 – 10.211.135.254 | 10.211.135.255 |

**Comprobación**

$$9999\cdot128=1279872=19\cdot65536+135\cdot256+128 \Rightarrow 10.192.0.0+19.135.128=10.211.135.128\ \checkmark$$

---

## Ejercicio 2: 15.199.22.5/14

**Enunciado.** Dada la dirección $15.199.22.5/14$, se necesitan al menos $5000$ subredes. Determinar la máscara, los hosts por subred y la subred número $3333$ (red, rango y broadcast).

**1. Red base**

$$199_{10}=11000111_2 \Rightarrow \text{con 6 bits de red: } 11000100_2=196$$

$$\text{Red base: } 15.196.0.0/14$$

**2. Bits de subred**

$$2^s\ge 5000 \Rightarrow 2^{13}=8192 \Rightarrow s=13$$

**3. Nueva máscara**

$$/14+13=\boxed{/27}=255.255.255.224$$

**4. Hosts por subred**

$$32-27=5 \text{ bits} \Rightarrow 2^5-2=\boxed{30}$$

**5. Subred #3333**

$$3333-1=3332=0110100000100_2 \quad (13\text{ bits})$$

$$15.\underbrace{110001}_{\text{red}}\underbrace{01}_{\text{subred}}.\underbrace{10100000}_{\text{subred}}.\underbrace{100}_{\text{subred}}\underbrace{00000}_{\text{host}}$$

- 2.º octeto: $11000101_2=197$
- 3.er octeto: $10100000_2=160$
- 4.º octeto: $100\,00000_2=128$

**6. Resultado**

| Red | Hosts | Broadcast |
| --- | --- | --- |
| 15.197.160.128/27 | 15.197.160.129 – 15.197.160.158 | 15.197.160.159 |

**Comprobación**

$$3332\cdot 32=106624=1\cdot 65536+160\cdot 256+128 \Rightarrow 15.196.0.0+1.160.128=15.197.160.128\ \checkmark$$

---

## Ejercicio 3: 100.200.129.222/23

**Enunciado.** Dada la dirección $100.200.129.222/23$, se necesitan al menos $20$ subredes. Determinar la máscara, los hosts por subred y la subred número $14$ (red, rango y broadcast).

**1. Red base**

$$129_{10}=10000001_2 \Rightarrow \text{con 7 bits de red en el 3.er octeto: } 10000000_2=128$$

$$\text{Red base: } 100.200.128.0/23$$

**2. Bits de subred**

$$2^s\ge 20 \Rightarrow 2^{5}=32 \Rightarrow s=5$$

**3. Nueva máscara**

$$/23+5=\boxed{/28}=255.255.255.240$$

**4. Hosts por subred**

$$32-28=4 \text{ bits} \Rightarrow 2^4-2=\boxed{14}$$

**5. Subred #14**

$$14-1=13=01101_2 \quad (5\text{ bits})$$

$$100.200.\underbrace{1000000}_{\text{red}}\underbrace{0}_{\text{subred}}.\underbrace{1101}_{\text{subred}}\underbrace{0000}_{\text{host}}$$

- 3.er octeto: $10000000_2=128$
- 4.º octeto: $1101\,0000_2=208$

**6. Resultado**

| Red | Hosts | Broadcast |
| --- | --- | --- |
| 100.200.128.208/28 | 100.200.128.209 – 100.200.128.222 | 100.200.128.223 |

**Comprobación**

$$13\cdot16=208 \Rightarrow 100.200.128.0+208=100.200.128.208\ \checkmark$$

---

## Ejercicio 4: 200.43.222.101/19

**Enunciado.** Dada la dirección $200.43.222.101/19$, se necesitan $50$ IPs por subred. Determinar la máscara y la subred número $80$ (red, rango y broadcast).

**1. Red base**

$$222_{10}=11011110_2 \Rightarrow \text{con 3 bits de red en el 3.er octeto: } 11000000_2=192$$

$$\text{Red base: } 200.43.192.0/19$$

**2. Bits de host y máscara**

$$2^h-2\ge 50 \Rightarrow 2^6-2=62 \Rightarrow h=6$$

$$32-6=\boxed{/26}=255.255.255.192$$

**3. Bits de subred**

$$26-19=7 \text{ bits} \quad (2^7=128\ge 80\ \checkmark)$$

**4. Subred #80**

$$80-1=79=1001111_2 \quad (7\text{ bits})$$

$$200.43.\underbrace{110}_{\text{red}}\underbrace{10011}_{\text{subred}}.\underbrace{11}_{\text{subred}}\underbrace{000000}_{\text{host}}$$

- 3.er octeto: $11010011_2=211$
- 4.º octeto: $11\,000000_2=192$

**5. Resultado**

| Red | Hosts | Broadcast |
| --- | --- | --- |
| 200.43.211.192/26 | 200.43.211.193 – 200.43.211.254 | 200.43.211.255 |

**Comprobación**

$$79\cdot 64=5056=19\cdot256+192 \Rightarrow 200.43.192.0+19.192=200.43.211.192\ \checkmark$$
