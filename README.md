# Cajero Automático en Python

## Descripción

Este proyecto consiste en la simulación del funcionamiento básico de un cajero automático utilizando Python. El programa permite que diferentes usuarios accedan mediante un PIN y realicen operaciones bancarias básicas desde un menú interactivo.

El objetivo principal es practicar estructuras de control, manejo de variables, listas y entrada de datos en Python.

## Características

- Inicio de sesión mediante PIN.
- Soporte para múltiples usuarios.
- Consulta de saldo.
- Depósito de dinero.
- Retiro de dinero con validación de fondos.
- Registro de movimientos realizados.
- Consulta del historial de transacciones.
- Menú interactivo que permanece activo hasta que el usuario decide salir.

## Tecnologías utilizadas

- Python 3

## Conceptos aplicados

- Variables
- Condicionales (`if`, `elif`, `else`)
- Bucles (`while`)
- Listas
- Entrada y salida de datos (`input()` y `print()`)
- Validación de datos

## Estructura del programa

El programa sigue el siguiente flujo:

1. Solicita el PIN del usuario.
2. Verifica si el PIN es válido.
3. Muestra el menú principal.
4. Permite realizar operaciones:
   - Consultar saldo
   - Depositar dinero
   - Retirar dinero
   - Ver historial de movimientos
   - Salir
5. Guarda cada depósito y retiro en un historial.
6. Finaliza cuando el usuario selecciona la opción de salir.
