# Cómo usar RISC-V Studio

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

1. Abre los ejemplos de **Help** y elige un programa en C con un bucle. Los nombres aquí corresponden a la interfaz en inglés.
2. Pulsa **Build & load** (Ctrl+Enter). Abre **Flowchart** y localiza el salto que vuelve a una instrucción anterior. El diagrama corresponde al programa cargado. Vuelve a compilar si editas el código.
3. Pulsa F6 para avanzar una instrucción. Observa la dirección y los registros. Ejecuta con F5. La pestaña Terminal muestra la salida y recibe datos del teclado.
4. En una copia, quita el punto y coma de una llamada. Compila y abre **Build log**. Lee el primer diagnóstico. Si indica la línea siguiente, comprueba el final de la anterior. Corrige el error y vuelve a compilar antes de ejecutar.
5. Pulsa Alt+F para dar formato al código C editable. Puedes deshacer con Ctrl+Z. **Focus on code** amplía el editor y **Show panels** recupera los paneles. En **View → Identity colors** puedes probar los colores clásicos durante la sesión.

**Help → Processor and programming guide** explica el ciclo de instrucción. Compara el diagrama del procesador con el del programa. Ninguno mide los tiempos de una placa física.

[English](HOW_TO_USE.md) · [Português](HOW_TO_USE.pt-BR.md) · [Español](HOW_TO_USE.es.md)
