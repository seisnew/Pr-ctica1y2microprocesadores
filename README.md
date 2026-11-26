# PRÁCTICA 1 HOLA MUNDO A MI MANERA ES EL ARCHIVO BOOT.ASM

```asm
[bits 16]
[org 0x7c00]
```

· [bits 16]: le dice a NASM que genere código de 16 bits, modo real, que es el modo en el que arranca un PC BIOS.
· [org 0x7c00]: indica que el código se va a cargar en la dirección 0x7c00. La BIOS carga el primer sector del disco en esa dirección y salta a ella. org no genera instrucciones; sirve para que las direcciones/labels se calculen correctamente.

```asm
start:
```

· start:: es una etiqueta. Marca una posición en el código. Aquí no se usa para saltar, pero sirve como referencia.

```asm
    mov ah, 0x0e
```

· mov ah, 0x0e: pone AH = 0x0E. La interrupción BIOS int 0x10 con AH=0x0E es la función de salida de carácter en modo teletype: imprime el carácter que esté en AL y avanza el cursor.

```asm
    mov al, 'h'
    int 0x10
```

· mov al, 'h': carga en AL el carácter 'h'.
· int 0x10: llama a la BIOS de vídeo. Como AH=0x0E, imprime 'h'.

```asm
    mov al, 'o'
    int 0x10
```

· Imprime 'o'.

```asm
    mov al, 'l'
    int 0x10
```

· Imprime 'l'.

```asm
    mov al, 'a'
    int 0x10
```

· Imprime 'a'. Hasta aquí se ha impreso hola.

```asm
    mov al, '   '
    int 0x10
```

· mov al, '   ': esta línea es problemática. Estás intentando meter tres espacios en un registro de 8 bits (AL). NASM puede avisar de que el valor no cabe en AL y truncarlo, o tratarlo como una constante multibyte. No equivale a imprimir tres espacios. Como mucho, por truncamiento, podría acabar imprimiendo un solo espacio. Para imprimir tres espacios habría que hacer tres veces:
  ```asm
  mov al, ' '
  int 0x10
  ```
· int 0x10: intenta imprimir lo que haya quedado en AL.

```asm
    mov al, 'b'
    int 0x10
```

· Imprime 'b'.

```asm
    mov al, 'e'
    int 0x10
```

· Imprime 'e'.

```asm
    mov al, 'b'
    int 0x10
```

· Imprime 'b'.

```asm
    mov al, 'e'
    int 0x10
```

· Imprime 'e'. Al final se habría impreso algo como hola bebe o holabebe según cómo trate NASM la línea de los espacios, pero no hola   bebe correctamente.

```asm
jmp $
```

· jmp $: salto infinito a la misma instrucción. $ significa “dirección actual”. Evita que la CPU siga ejecutando bytes de relleno o datos después del código.

```asm
times 510 -( $ - $$ ) db 0
```

· times ... db 0: rellena con ceros hasta completar 510 bytes.
· $: dirección actual.
· $$: dirección de inicio de la sección.
· $ - $$: bytes generados hasta ahora.
· 510 - ($ - $$): cuántos bytes faltan para llegar al byte 510.
· db 0: rellena con bytes cero.

Esto es necesario porque el sector de arranque debe ocupar exactamente 512 bytes y los dos últimos son la firma de arranque.

```asm
dw 0xaa55
```

· dw 0xaa55: escribe una palabra de 16 bits con el valor 0xAA55 en los últimos dos bytes del sector.
· En memoria little-endian se almacena como bytes 55 AA.
· La BIOS comprueba que los últimos dos bytes del primer sector sean 0x55 0xAA; si no, no lo considera arrancable.

Resumen del flujo:

1. La BIOS carga este sector en 0x7c00.
2. Comprueba la firma 0xAA55.
3. Salta a 0x7c00.
4. El código configura AH=0x0E.
5. Imprime h, o, l, a.
6. Intenta imprimir espacios, pero con mov al, '   ' de forma incorrecta.
7. Imprime b, e, b, e.
8. Se queda en un bucle infinito con jmp $.

Corrección para imprimir tres espacios:

```asm
    mov al, ' '
    int 0x10
    mov al, ' '
    int 0x10
    mov al, ' '
    int 0x10
```

# practica 2
analisis de la 2da practica

    mov ax,10  #en ax me tomas el valor 10#
    mov bx,2   #en bx me tomas el valor 2#
    add ax,bx #sumar en el resgistro ax con bx#
    mov cx,ax #movemos el valor de ax a cx#
    sub cx,1 # restramos en el resgistro cx 1#
    mov dx,cx #movemos el valor del resgistro cx a dx#
jmp$
times 510-($-$$) db 0
dw 0xaa55
#el codigo que observamos en ensamblador podemos encontra las funciones de resgistro como ax,bx,cx y dx las sumas y resta con estructura definida linea como del registo ax de valor 10 en la linea 2 el registro bx de valor 2 la suma en linea 3 con la funcion add de ax, bx guardamos el resultado de la suma en el resgistro cx en linea 5 restamos con la funcion sub cx , 1 y lo ultimo es guarda el resultado de la resta en el registro dx _