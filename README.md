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