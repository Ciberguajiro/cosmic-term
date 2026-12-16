# cosmic-term en COSMIC

Categoría: Aplicaciones

## Rol en COSMIC
Emulador de terminal de COSMIC (el que la lista inicial llama `cosmic-terminal`).

## Relación con otros componentes
App libcosmic con integración de terminal, configuración y pestañas.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/` y `justfile`.

Dificultad orientativa: ★★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-term` · Upstream: `pop-os/cosmic-term`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
