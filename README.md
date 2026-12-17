# Actividad de Evaluación: Comunicación entre componentes en Blazor

Proyecto en Blazor WebAssembly (.NET 8) que implementa la comunicación bidireccional entre el componente padre (`Mascota.razor`, ruta `/mascota`) y el componente hijo (`MascotaPanel.razor`) usando `[Parameter]` y `EventCallback<int>`.

## Ejecución

```bash
dotnet run
```

Abrir en el navegador la ruta `/mascota`.

## Preguntas de cierre

1. **¿Qué componente administra la variable `energia`? ¿Por qué el hijo no la modifica directamente?**
   El componente padre (`Mascota.razor`) administra la variable `energia`. El componente hijo (`MascotaPanel.razor`) no la modifica directamente porque no es dueño del estado; su responsabilidad es únicamente mostrar el valor recibido por `[Parameter]` y notificar al padre cuando el usuario pulsa el botón **Jugar**, para que sea el padre quien valide y actualice el estado de forma centralizada.

2. **¿Por qué en el padre se escribe `AlJugar="RestarEnergia"` y no `AlJugar="RestarEnergia()"`?**
   Porque `AlJugar="RestarEnergia"` pasa la referencia del método receptor para conectarlo con el `EventCallback<int>`, sin ejecutarlo al momento de renderizar la vista. Si se escribiera `RestarEnergia()`, se intentaría invocar el método inmediatamente en lugar de asignarlo como manejador del evento (y además provocaría un error de compilación porque falta el argumento `int`).

3. **¿Qué tipo de dato viaja del hijo al padre en este ejercicio? ¿Dónde se declara ese tipo?**
   Viaja un valor entero (`int`), correspondiente a la cantidad de energía a restar (`1`). Ese tipo se declara en el componente hijo (`Pages/MascotaPanel.razor`) al definir la propiedad `[Parameter] public EventCallback<int> AlJugar { get; set; }`, y el método receptor `RestarEnergia(int cantidad)` en el padre (`Pages/Mascota.razor`) recibe ese mismo tipo `int`.

4. **Si quisieras que el botón Jugar restara 2 de energía en lugar de 1, ¿qué cambiarías y en qué archivo?**
   En el archivo `Pages/MascotaPanel.razor`, dentro del método `NotificarJuego()`, cambiaría la línea `await AlJugar.InvokeAsync(1);` por `await AlJugar.InvokeAsync(2);`. Como el padre ya usa el parámetro `cantidad` en `RestarEnergia(int cantidad)`, no hace falta modificar `Mascota.razor`.
