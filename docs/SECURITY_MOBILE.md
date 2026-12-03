# Seguridad — App móvil Piiyaak

Checklist de hardening de la app móvil (Fase D del plan de cierre).

## Almacenamiento de credenciales
- [x] Sesión (cookie NextAuth + user) en `expo-secure-store` (`src/auth.tsx`), nunca en AsyncStorage.
- [x] Logout borra la entrada de SecureStore.
- [x] Al arrancar, la sesión se valida contra `/api/auth/session`; si es inválida se descarta.

## Transporte
- [x] `API_BASE_URL` debe usar `https://` en producción (`src/api.ts` lanza error si no).
- [x] `apiFetch` con timeout de 15 s (`AbortController`).
- [ ] Verificar en EAS que `EXPO_PUBLIC_API_URL` de prod sea `https://`.

## Datos locales
- [x] SQLite en `documentDirectory/SQLite/` (sandbox de la app).
- [x] Audios e ilustraciones en `documentDirectory/audios/` e `illustrations/` (sandbox).
- [x] Sin `console.log` con cookies, tokens o datos de usuario (auditado: solo `bench-search.ts` loguea métricas).
- [ ] SQLite sin cifrado: aceptable (diccionario público; favoritas/historial no son datos sensibles).

## Permisos
- [x] Sin permisos de cámara, ubicación, contactos, micrófono declarados.
- [x] Solo red + almacenamiento local.

## Logs
- [x] `src/api.ts`, `src/auth.tsx`, `src/db-context.tsx` no loguean datos de usuario.
- [x] Errores genéricos ("login failed") sin detalles.

## Pendiente (fuera de este repo, en EAS)
- [ ] Configurar `EXPO_PUBLIC_API_URL` de prod con HTTPS.
- [ ] Revisar que no haya `http://` en ningún env de EAS.
## Dependencias — npm audit (2026-12-03)

Se ejecutó `npm audit fix` (sin `--force`). Resultado: 11 vulnerabilidades restantes, todas
transitivas del tooling de Expo SDK 55 / dev tooling. Ninguna afecta el runtime de la app en
producción; no se parchean porque la única solución disponible rompe el SDK (downgrade a Expo 52).

| Paquete | Gravedad | Alcance | Motivo de no-parcheo |
|---|---|---|---|
| `zod` (<4.6.6) | high | `@expo/cli` (transitiva) | `npm audit fix --force` instalaría `expo@52.0.49` (downgrade SDK 55→52, breaking). Tooling de CLI, no runtime. Revisar al actualizar SDK. |
| `minimatch` (7.0.0–11.0.7) | moderate | `@expo/cli`, `@expo/config-plugins`, `@expo/config`, `@expo/fingerprint`, `@expo/metro-config`, `@typescript-eslint/*` | Mismo motivo: solo se resuelve con downgrade a Expo 52. |
| `glob` (9.0.0–14.0.5) | moderate | `@expo/cli`, `@expo/config-plugins`, `@expo/config`, `@expo/fingerprint`, `@expo/metro-config` | Depende de `minimatch` vulnerable; mismo motivo. |
| `decode-uri-component` (<=0.5.0) | high | `expo-router` vía `query-string` | `npm audit fix --force` instalaría `expo-router@58.x` (breaking). Esperar upgrade coordinado de SDK. |
| `uuid` (<11.1.1) | moderate | `@expo/ngrok` (dev tooling) | Sin fix disponible upstream. Solo afecta túneles de desarrollo, no producción. |

Vulnerabilidades resueltas por `npm audit fix` (sin force): `cross-spawn` (critical), `brace-expansion`,
`node-forge`, `terser`, `ws`. La dependencia directa `zod` del proyecto ya está en `^4.6.7` (>=4.6.6).

Verificación post-fix: `npm run typecheck` (0 errores) y `npm run test:run` (42 archivos, 490 tests, PASS).
