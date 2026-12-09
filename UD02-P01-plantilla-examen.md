# UD02 - Criptografía
## Prueba práctica evaluable

- **Nombre y apellidos:**
- **Grupo:** 2SMR
- **Fecha:**
- **Sistema usado:** Kali / Windows

## Tarea 1 · César
- **Clave:**17
- **Mensaje en claro:** LA CRIPTOGRAFIA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACION
- **Cómo la he encontrado:** He buscado el ROT13 bruce forte, que hacía todos los intentos posibles (25) a la vez

![tarea1](tarea1.png)

## Tarea 2 · Vigenère
- **Mensaje en claro:** EL CIFRADO SIMETRICO USA UNA SOLA CLAVE
- **Operación usada:** He usado el Vigenère decode
- **¿Por qué es más difícil de romper que César?:** Por que utiliza más bits, y a mayor número de bits, es más dificil de romper con fuerza bruta

![tarea2](tarea2.png)

## Tarea 3 · Cifrado simétrico
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-5.png)
![alt text](image.png)
```
(comandos usados)
gpg -c --cipher-algo AES256 confidencial_IMR.txt
gpgconf --kill gpg-agent
gpg -o confidencial_IMR.txt -d confidencial_IMR.txt.gpg
cat confidencial_IMR.txt

```
![alt text](image-1.png)
- **¿Qué algoritmo indica el archivo cifrado?:** gpg
- **Problema al enviarlo a otra persona:**
confidencial_IMR.txt
2SMR-UD02-IMR
![tarea3](tarea3.png)

## Tarea 4 · Integridad
| Archivo | SHA-256 | ¿Coincide? |
|---|---|---|
| presupuesto_1.txt | | |
| presupuesto_2.txt | | |
| presupuesto_3.txt | | |

- **Presupuesto auténtico:**
- **Qué se ha modificado en los otros:**
- **Propiedad del hash y por qué otro canal:**

![tarea4](tarea4.png)

## Tarea 5 · Mensaje cifrado y firmado
```
(comandos usados)
```
- **Huella de la clave del profesor/a:**  ¿Coincide con la de la pizarra? Sí / No
- **Clave usada para cifrar:**
- **Clave usada para firmar:**
- **Clave con la que el profesor/a descifra:**
- **Clave con la que el profesor/a verifica la firma:**

![tarea5](tarea5.png)
