Estimado colega del ecosistema JavaScript,

He observado con detenimiento el intercambio de mensajes en el canal y, si bien la solución propuesta `setCounter(prev => prev + 1)` es funcional para un prototipo o una aplicación monolítica simple, carece de la robustez, escalabilidad y separación de conceptos que una arquitectura empresarial moderna demanda.

En nuestro dominio, el acto de "incrementar un contador" no es una mera operación de estado. Es un **caso de uso de negocio** que debe ser tratado con el debido respeto y desacoplamiento. Permíteme ilustrarte la implementación correcta siguiendo los principios de la **Arquitectura Hexagonal** para gestionar nuestro estado en el frontend con Zustand.

### La Anatomía de un Incremento de Contador Hexagonal

Primero, debemos definir las distintas capas de nuestra arquitectura:

1. **Dominio (El Núcleo Inmutable):** Aquí reside la lógica de negocio pura, agnóstica a cualquier framework o estado.
2. **Aplicación (Los Casos de Uso):** Orquesta la lógica del dominio. Es el corazón de las acciones del usuario.
3. **Infraestructura (Adaptadores y Puertos):** La capa más externa, donde residen los detalles de implementación como Zustand, React, y las llamadas a APIs.

#### Paso 1: Definir el Puerto de Salida en el Dominio

Nuestra lógica de negocio no debe saber "dónde" se guarda el estado, solo que "existe un lugar". Para ello, definimos una interfaz, un **puerto secundario (driven port)**.

```typescript
// src/counter/domain/ports/out/CounterStatePort.ts

export interface CounterStatePort {
  increment(): void;
}
```

#### Paso 2: Implementar el Caso de Uso en la Capa de Aplicación

El caso de uso invoca la lógica a través del puerto. Fíjate cómo depende de una abstracción (`CounterStatePort`), no de una implementación concreta. Esto sigue el Principio de Inversión de Dependencias.

```typescript
// src/counter/application/use-cases/IncrementCounterUseCase.ts

import { CounterStatePort } from "../../domain/ports/out/CounterStatePort";

export class IncrementCounterUseCase {
  constructor(private readonly counterStatePort: CounterStatePort) {}

  execute(): void {
    // Aquí podríamos tener lógica de negocio compleja en el futuro,
    // como validaciones o interacciones con otros casos de uso.
    this.counterStatePort.increment();
  }
}
```

#### Paso 3: Crear el Adaptador de Infraestructura para Zustand

Ahora sí, en la capa de infraestructura, creamos un **adaptador secundario (driven adapter)** que implementa nuestro puerto y se comunica con el mundo exterior, en este caso, la store de Zustand.

```typescript
// src/counter/infrastructure/adapters/out/ZustandCounterStateAdapter.ts

import { create } from "zustand";
import { CounterStatePort } from "../../../domain/ports/out/CounterStatePort";

// Definimos el estado y las acciones de Zustand
interface CounterStore {
  count: number;
  increment: () => void;
}

const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));

// El adaptador que implementa nuestro puerto
export class ZustandCounterStateAdapter implements CounterStatePort {
  public increment(): void {
    // El adaptador traduce la llamada del dominio a una acción específica de la librería
    useCounterStore.getState().increment();
  }
}
```

#### Paso 4: Exponer el Caso de Uso a través de un Puerto y Adaptador Primario (La UI)

La interacción del usuario (el clic en el botón) es un **actor primario**. Necesita un **adaptador primario (driving adapter)**, que en nuestro caso es el componente de React, y este se comunicará a través de un **puerto primario (driving port)**, que es nuestro caso de uso.

```typescript
// src/counter/infrastructure/adapters/in/view/CounterComponent.tsx

import React from 'react';

import { IncrementCounterUseCase } from '../../../../application/use-cases/IncrementCounterUseCase';
import { ZustandCounterStateAdapter } from '../../out/ZustandCounterStateAdapter';
import { useCounterStore } from '../../out/ZustandCounterStateAdapter'; // Importamos el hook para leer el estado


// Inyección de dependencias (en un escenario real, esto lo haría un contenedor de inyección)
const counterStateAdapter = new ZustandCounterStateAdapter();
const incrementCounterUseCase = new IncrementCounterUseCase(counterStateAdapter);

export const CounterComponent = () => {
  // El componente solo lee el estado. La modificación se delega al caso de uso.
  const count = useCounterStore((state) => state.count);

  const handleIncrement = () => {

    // El adaptador primario (el componente) invoca el caso de uso
    incrementCounterUseCase.execute();
  };

  return (
    <div>
      <p>Contador Hexagonal: {count}</p>
      <button onClick={handleIncrement}>Incrementar Caso de Uso</button>
    </div>
  );
};
```

### Conclusión

Como puedes ver, la expresión `setCounter(prev => prev + 1)` es simplemente el detalle de implementación final de un **adaptador de estado secundario**. La verdadera arquitectura reside en cómo hemos aislado nuestra lógica de negocio (`IncrementCounterUseCase`) de los detalles de la infraestructura (Zustand, React), asegurando que nuestro sistema sea testable, mantenible y, sobre todo, profesionalmente robusto.

Espero que esta explicación aclare por qué, para subir un contador, no solo debemos pensar en la función `set`, sino en todo el flujo de dependencias y la pureza de nuestro dominio.

Saludos cordiales.
