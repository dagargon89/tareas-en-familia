# 05 · Contrato de API

**Proyecto:** Tareas en Familia · **Versión:** 1.2 (ADR-009: E-51 y E-52, alta del segundo padre; ADR-010: E-53, cambio de contraseña) · **Congelada el 2026-11-23** al cerrar el Sprint 2 (ADR-008). Cualquier cambio en endpoints, tipos o `ApiClient` requiere un ADR de cambio de contrato (Metodología v4 §11) · **Fecha:** 2026-11-22

## 1. Convenciones

| Aspecto | Regla |
|---|---|
| Base | `/api/v1`, mismo dominio que la SPA |
| Formato | JSON UTF-8. Nombres de campo en `snake_case` |
| Fechas | `YYYY-MM-DD`; fecha-hora ISO 8601 con offset (`2026-11-22T18:30:00-07:00`); horas `HH:MM` |
| Autenticación | Cookie de sesión `tf_sesion` (ADR-003) |
| CSRF | Header `X-CSRF-TOKEN` en `POST`, `PUT`, `PATCH`, `DELETE`. El token se obtiene con `GET /csrf`, es uno por sesión (se renueva al iniciar sesión, entrar a modo padre y cerrar sesión) y viaja en el header `X-CSRF-TOKEN` de todas las respuestas de `/api/*` salvo `/salud`, incluidas las de error |
| Éxito | `200` con el recurso, `201` al crear, `204` sin cuerpo |
| Error | `{ "error": { "codigo": "PIN_INCORRECTO", "mensaje": "…", "campos": { "titulo": "…" } } }` |
| Paginación | `?pagina=1&por_pagina=20` → `{ "datos": [...], "meta": { "pagina", "por_pagina", "total" } }` |

### Códigos de error

| HTTP | `codigo` | Cuándo |
|---|---|---|
| 400 | `VALIDACION` | Campos inválidos (`campos` trae el detalle) |
| 401 | `SIN_SESION` | No hay sesión de dispositivo |
| 401 | `CREDENCIALES` | Correo o contraseña incorrectos |
| 401 | `PIN_INCORRECTO` | PIN incorrecto; incluye `intentos_restantes`. Un PIN que no son 4 dígitos responde 400 `VALIDACION` y no cuenta como intento |
| 403 | `SIN_PERFIL` | Ruta `/yo/*` sin perfil activo |
| 403 | `MODO_PADRE_REQUERIDO` | Ruta de administración sin modo padre vigente |
| 403 | `PROHIBIDO` | El recurso pertenece a otro perfil |
| 403 | `CSRF` | Token ausente o inválido |
| 404 | `NO_ENCONTRADO` | Recurso inexistente |
| 409 | `ESTADO_INVALIDO` | Transición no permitida (aprobar algo no `hecha`, marcar un día futuro) |
| 409 | `SALDO_INSUFICIENTE` | Canje sin puntos disponibles |
| 423 | `BLOQUEADO` | Perfil o modo padre bloqueado; incluye `bloqueado_hasta`. Un bloqueo ya vencido se devuelve como `bloqueado_hasta: null` |
| 429 | `DEMASIADOS_INTENTOS` | Throttling |
| 500 | `ERROR_INTERNO` | Error no controlado; sin traza en producción (la traza va a `writable/logs`) |

## 2. Endpoints

Columna **Filtro**: `—` público · `S` sesión de dispositivo · `P` perfil activo · `MP` modo padre.

### 2.1 Sistema y acceso

| ID | Método y ruta | Filtro | Cuerpo | Respuesta | RF |
|---|---|---|---|---|---|
| E-01 | `GET /salud` | — | — | `{ estado: "ok", version }` | — |
| E-02 | `GET /csrf` | — | — | `{ token }` | — |
| E-03 | `POST /auth/login` | — | `{ email, password }` | `Sesion` | RF-02 |
| E-04 | `POST /auth/logout` | S | — | `204` | RF-02 |
| E-05 | `GET /sesion` | S | — | `Sesion` | RF-01, RF-02 |
| E-06 | `GET /perfiles` | S | — | `PerfilPublico[]` | RF-01 |
| E-07 | `POST /perfiles/{id}/entrar` | S | `{ pin }` | `Sesion` | RF-01 |
| E-08 | `POST /perfiles/salir` | S | — | `Sesion` | RF-01 |
| E-09 | `POST /modo-padre` | S | `{ pin }` | `Sesion` | RF-02 |
| E-10 | `DELETE /modo-padre` | S | — | `Sesion` | RF-02 |
| E-49 | `GET /instalacion` | — | — | `EstadoInstalacion` | RF-20 |
| E-50 | `POST /instalacion` | — (CSRF) | `InstalacionEntrada` | `Sesion` (201) | RF-20 |

E-50 solo funciona con 0 usuarios: comprueba y crea dentro de una transacción con bloqueo (`GET_LOCK` con nombre fijo más `SELECT … FOR UPDATE` sobre `usuarios`; con la tabla vacía, `FOR UPDATE` solo podría acabar en un deadlock). Con usuarios existentes responde 409 `ESTADO_INVALIDO`; con token ausente o incorrecto (cuando se requiere) responde 403 `PROHIBIDO`; con datos inválidos 400 `VALIDACION`. Tiene el mismo throttling que el login. Al crear, regenera el id de sesión y deja `usuario_id` en sesión.

### 2.2 Hija (perfil activo)

| ID | Método y ruta | Filtro | Cuerpo | Respuesta | RF |
|---|---|---|---|---|---|
| E-11 | `GET /yo/dia?fecha=` | P | — | `Dia` | RF-04, RF-13 |
| E-12 | `POST /yo/instancias/{id}/hecha` | P | `multipart`: `foto?` | `Instancia` | RF-05, RF-06 |
| E-13 | `GET /yo/progreso` | P | — | `Progreso` | RF-08, RF-10, RF-11, RF-12 |
| E-14 | `GET /yo/recompensas` | P | — | `RecompensaParaPerfil[]` | RF-09 |
| E-15 | `POST /yo/canjes` | P | `{ recompensa_id }` | `Canje` (201) | RF-09 |
| E-16 | `GET /yo/canjes` | P | — | `Canje[]` | RF-09 |
| E-17 | `GET /yo/semana?desde=` | P | — | `Semana` | RF-14 |
| E-18 | `GET /yo/tareas` | P (Aventureras y Pro) | — | `Tarea[]` (propias) | RF-15, RF-19 |
| E-19 | `POST /yo/tareas` | P (Aventureras y Pro) | `TareaPropiaEntrada` | `Tarea` (201) | RF-15, RF-19 |
| E-20 | `PUT /yo/tareas/{id}` | P (Aventureras y Pro) | `TareaPropiaEntrada` | `Tarea` | RF-15, RF-19 |
| E-21 | `DELETE /yo/tareas/{id}` | P (Aventureras y Pro) | — | `204` (desactiva) | RF-15, RF-19 |
| E-22 | `PATCH /yo/preferencias` | P | `{ sonidos?, tema? }` | `PerfilPublico` | RF-18 |

Reglas de E-18 a E-21 (RF-15, RF-19):

- Exploradoras: 403 `PROHIBIDO` en las cuatro rutas.
- Aventureras: solo `tipo = escolar`; cualquier otro tipo responde 403 `PROHIBIDO`. Pro: cualquier tipo (S5).
- El servidor fija `perfil_id` (perfil activo), `creada_por = perfil` y `puntos = puntos_tarea_propia`; ignora esos campos si llegan en el cuerpo.
- En una escolar propia el servidor usa siempre la categoría "Escuela" y `una_vez` desde hoy; `categoria_id` es opcional y solo lo usa Pro en tareas no escolares. Si Pro no lo envía (no tiene acceso a E-32), el servidor asigna la categoría por tipo: `casa` → "Casa", `actividad` → "Actividad". *Aclaración de comportamiento del 2026-11-23, posterior al freeze y sin cambio de forma: no requiere ADR.*
- Editar o desactivar una tarea ajena, o una propia ya aprobada, responde 403 `PROHIBIDO` o 409 `ESTADO_INVALIDO` respectivamente.
- "Ya aprobada" aplica a las propias de una sola vez (`una_vez`, como toda escolar). Una rutina de Pro (`diaria` o `semanal`) se puede editar o desactivar aunque tenga instancias aprobadas: igual que las del padre (RF-03), solo cambian o se borran las pendientes desde hoy y el historial se conserva. Una escolar no cambia a otro tipo ni al revés (400 `VALIDACION` en `tipo`), y al crear una rutina la `fecha_inicio` no puede ser anterior a hoy. *Aclaración de comportamiento del 2026-11-23 (S5), sin cambio de forma: no requiere ADR.*

Reglas de E-17, E-22 y E-46 (*aclaraciones de comportamiento del 2026-11-23, sin cambio de forma*):

- E-17 y E-46 devuelven la semana ISO (lunes a domingo) que contiene `desde`; sin `desde`, la semana en curso. Cada instancia aparece solo en su `fecha` (una escolar no se repite cada día hasta su entrega; la entrega viene en `fecha_entrega`). E-46 sin `perfil_id` trae las de todas las hijas activas.
- E-22: el nivel Exploradoras no tiene modo oscuro (doc 08 §3), así que solo acepta `tema = claro`; otro valor responde 400 `VALIDACION`.

### 2.3 Padre (modo padre)

| ID | Método y ruta | Filtro | Cuerpo | Respuesta | RF |
|---|---|---|---|---|---|
| E-23 | `GET /admin/perfiles` | MP | — | `PerfilAdmin[]` | RF-17 |
| E-24 | `POST /admin/perfiles` | MP | `PerfilEntrada` | `PerfilAdmin` (201) | RF-17 |
| E-25 | `PUT /admin/perfiles/{id}` | MP | `PerfilEntrada` (pin opcional) | `PerfilAdmin` | RF-17 |
| E-26 | `POST /admin/perfiles/{id}/desbloquear` | MP | — | `PerfilAdmin` | RF-17 |
| E-27 | `DELETE /admin/perfiles/{id}?definitivo=` | MP | — | `204` | RF-17 |
| E-28 | `GET /admin/tareas?perfil_id=&activa=` | MP | — | `Tarea[]` | RF-03 |
| E-29 | `POST /admin/tareas` | MP | `TareaEntrada` | `Tarea` (201) | RF-03, RF-13 |
| E-30 | `PUT /admin/tareas/{id}` | MP | `TareaEntrada` | `Tarea` | RF-03 |
| E-31 | `DELETE /admin/tareas/{id}` | MP | — | `204` (desactiva) | RF-03 |
| E-32 | `GET /admin/categorias` | MP | — | `Categoria[]` | RF-03 |
| E-33 | `GET /admin/aprobaciones` | MP | — | `InstanciaRevision[]` | RF-07 |
| E-34 | `POST /admin/instancias/{id}/revision` | MP | `{ decision, mensaje? }` | `ResultadoRevision` | RF-07, RF-08 |
| E-35 | `POST /admin/instancias/revision-lote` | MP | `{ ids: number[] }` | `ResultadoRevision[]` | RF-07 |
| E-36 | `GET /evidencias/{id}` | S (dueña o MP) | — | Imagen WebP | RF-06 |
| E-37 | `GET /admin/recompensas` | MP | — | `Recompensa[]` | RF-09 |
| E-38 | `POST /admin/recompensas` | MP | `RecompensaEntrada` | `Recompensa` (201) | RF-09 |
| E-39 | `PUT /admin/recompensas/{id}` | MP | `RecompensaEntrada` | `Recompensa` | RF-09 |
| E-40 | `GET /admin/canjes?estado=` | MP | — | `Canje[]` | RF-09 |
| E-41 | `POST /admin/canjes/{id}/revision` | MP | `{ decision: "aprobado" \| "rechazado" \| "entregado" }` | `Canje` | RF-09 |
| E-42 | `GET /admin/metas` | MP | — | `Meta[]` | RF-12 |
| E-43 | `POST /admin/metas` | MP | `MetaEntrada` | `Meta` (201) | RF-12 |
| E-44 | `PUT /admin/metas/{id}` | MP | `MetaEntrada & { estado? }` | `Meta` | RF-12 |
| E-45 | `GET /admin/panel?semana=` | MP | — | `Panel` | RF-16 |
| E-46 | `GET /admin/semana?desde=&perfil_id=` | MP | — | `Semana` | RF-14 |
| E-47 | `GET /admin/configuracion` | MP | — | `Configuracion` | RF-18 |
| E-48 | `PUT /admin/configuracion` | MP | `ConfiguracionEntrada` | `Configuracion` | RF-18 |
| E-51 | `GET /admin/usuarios` | MP | — | `UsuarioAdmin[]` | RF-02 (ADR-009) |
| E-52 | `POST /admin/usuarios` | MP | `UsuarioEntrada` | `UsuarioAdmin` (201) | RF-02 (ADR-009) |
| E-53 | `PUT /admin/usuarios/{id}/password` | MP | `CambioPasswordEntrada` | `UsuarioAdmin` | RF-02 (ADR-010) |

E-52 (ADR-009): máximo 2 padres; con 2 responde 409 `ESTADO_INVALIDO`. Reglas de `UsuarioEntrada` iguales a la instalación: `nombre` de 1 a 60, `email` válido y no registrado, `password` de 10 caracteres o más y `pin` de 4 dígitos no trivial; con datos inválidos, 400 `VALIDACION` con `campos`. La comprobación del máximo y el alta van en una transacción con `SELECT … FOR UPDATE`. La respuesta nunca trae hashes.

E-53 (ADR-010): si `{id}` es el padre de la sesión, `password_actual` es obligatoria y se verifica con el mismo límite del login (5 por minuto por IP, 429); incorrecta → 400 `VALIDACION` en `campos.password_actual`. Si `{id}` es el otro padre, es un restablecimiento y no se pide la actual. `password` nueva de 10 caracteres o más (400 en `campos.password`); padre inexistente → 404.

### 2.4 Reglas de transición

| Recurso | De | A | Quién | Endpoint |
|---|---|---|---|---|
| Instancia | `pendiente`, `devuelta` | `hecha` | Dueña, fecha ≤ hoy | E-12 |
| Instancia | `hecha` | `aprobada` | Padre | E-34, E-35 (el lote aprueba cada `hecha` en su propia transacción; omite sin abortar las que no están `hecha`, las inexistentes y los repetidos; `ids` de 1 a 100) |
| Instancia | `hecha` | `devuelta` | Padre, mensaje obligatorio | E-34 |
| Canje | `solicitado` | `aprobado` / `rechazado` | Padre | E-41 |
| Canje | `aprobado` | `entregado` | Padre | E-41 |
| Meta | `activa` | `cumplida` | Sistema al llegar al objetivo | Interno |
| Meta | `activa` | `cancelada` | Padre o vencimiento | E-44, cron |

Las instancias de tipo `actividad` con 0 puntos pasan de `hecha` a `aprobada` automáticamente (RF-14).

## 3. Tipos y `ApiClient` (contrato único)

Archivo: `src/web/src/api/ApiClient.ts`. Es el único punto de acceso a la API desde la SPA. Al cerrar el Sprint 2, esta sección se congela; cualquier cambio posterior sigue el control de cambios de la Metodología v4 §11.

```ts
// ===== Tipos base =====
export type NivelUx = 'exploradoras' | 'aventureras' | 'pro';
export type ColorToken = 'indigo' | 'ambar' | 'menta' | 'rosa' | 'lavanda';
export type TipoTarea = 'casa' | 'escolar' | 'actividad';
export type EstadoInstancia = 'pendiente' | 'hecha' | 'aprobada' | 'devuelta';
export type EstadoCanje = 'solicitado' | 'aprobado' | 'entregado' | 'rechazado';
export type EstadoMeta = 'activa' | 'cumplida' | 'cancelada';
export type DiaSemana = 'lu' | 'ma' | 'mi' | 'ju' | 'vi' | 'sa' | 'do';
export type Frecuencia = 'una_vez' | 'diaria' | 'semanal';

export interface ApiError { codigo: string; mensaje: string; campos?: Record<string, string>;
  intentos_restantes?: number; bloqueado_hasta?: string; }

// ===== Acceso =====
export interface Sesion {
  usuario: { id: number; nombre: string } | null;
  perfil_activo: PerfilPublico | null;
  modo_padre_hasta: string | null;
}
export interface PerfilPublico {
  id: number; apodo: string; avatar: string; color: ColorToken; nivel_ux: NivelUx;
  sonidos: boolean; tema: 'claro' | 'oscuro' | 'sistema'; bloqueado_hasta: string | null;
}
export interface PerfilAdmin extends PerfilPublico { activo: boolean; orden: number; pin_intentos: number; }
export interface PerfilEntrada { apodo: string; avatar: string; color: ColorToken; nivel_ux: NivelUx;
  pin?: string; orden?: number; activo?: boolean; }

export interface EstadoInstalacion { requerida: boolean; requiere_token: boolean; }
export interface InstalacionEntrada { nombre: string; email: string; password: string; pin: string; token?: string; }

// ===== Tareas =====
export interface Recurrencia { frecuencia: Frecuencia; dias_semana: DiaSemana[] | null;
  hora: string | null; fecha_inicio: string; fecha_fin: string | null; }
export interface Tarea {
  id: number; perfil_id: number; categoria_id: number; titulo: string; icono: string; puntos: number;
  tipo: TipoTarea; materia: string | null; fecha_entrega: string | null; requiere_foto: boolean;
  creada_por: 'padre' | 'perfil'; activa: boolean; recurrencia: Recurrencia;
}
export interface TareaEntrada {
  perfil_id: number; categoria_id: number; titulo: string; icono: string; puntos: number; tipo: TipoTarea;
  materia?: string | null; fecha_entrega?: string | null; requiere_foto?: boolean; recurrencia: Recurrencia;
}
export type TareaPropiaEntrada = Omit<TareaEntrada, 'perfil_id' | 'puntos' | 'categoria_id'> & { categoria_id?: number };
export interface Categoria { id: number; nombre: string; icono: string; color: ColorToken; }

export interface Instancia {
  id: number; tarea_id: number; perfil_id: number; fecha: string; hora: string | null;
  fecha_entrega: string | null; titulo: string; icono: string; color: ColorToken; tipo: TipoTarea;
  materia: string | null; puntos: number; estado: EstadoInstancia; requiere_foto: boolean;
  tiene_evidencia: boolean; evidencia_id: number | null; mensaje_devolucion: string | null;
  completada_en: string | null;
}
export interface Dia { fecha: string; es_hoy: boolean; instancias: Instancia[];
  resumen: { total: number; hechas: number; aprobadas: number }; }
export interface Semana { desde: string; hasta: string; dias: Dia[]; }

// ===== Juego =====
export interface Nivel { nombre: string; xp_desde: number; xp_hasta: number | null; }
export interface Insignia { codigo: string; nombre: string; descripcion: string; icono: string;
  color: ColorToken; obtenida_en: string | null; }
export interface Meta { id: number; titulo: string; premio: string; objetivo_puntos: number;
  progreso_puntos: number; fecha_inicio: string; fecha_limite: string | null; estado: EstadoMeta; }
export interface MetaEntrada { titulo: string; premio: string; objetivo_puntos: number;
  fecha_inicio: string; fecha_limite?: string | null; }
export interface Progreso {
  xp: number; saldo: number; disponible: number; nivel: Nivel; siguiente_nivel: Nivel | null;
  racha_semanas: number; semana_actual: { asignadas: number; aprobadas: number; porcentaje: number };
  insignias: Insignia[]; meta_familiar: Meta | null;
}
export interface Recompensa { id: number; titulo: string; icono: string; costo: number; activa: boolean; }
export type RecompensaEntrada = Omit<Recompensa, 'id'>;
export interface RecompensaParaPerfil extends Recompensa { alcanza: boolean; faltan: number; }
export interface Canje { id: number; perfil_id: number; recompensa: Recompensa; costo: number;
  estado: EstadoCanje; created_at: string; }

// ===== Padre =====
export interface InstanciaRevision extends Instancia { perfil: PerfilPublico; }
export interface ResultadoRevision { instancia: Instancia; puntos_acreditados: number;
  insignias_nuevas: Insignia[]; meta_cumplida: boolean; }
export interface PanelHija { perfil: PerfilPublico; porcentaje_semana: number; por_aprobar: number;
  racha_semanas: number; disponible: number; proximas_entregas: Instancia[]; }
export interface Panel { semana_iso: string; hijas: PanelHija[]; meta_familiar: Meta | null;
  canjes_pendientes: Canje[]; }
export interface Configuracion { racha_umbral: number; sonidos_default: boolean; dias_generacion: number;
  evidencia_dias_retencion: number; puntos_tarea_propia: number; }
export interface ConfiguracionEntrada { racha_umbral?: number; sonidos_default?: boolean; pin_padre?: string; } // pin_padre cambia el PIN del usuario de la sesión
export interface UsuarioAdmin { id: number; nombre: string; email: string; es_actual: boolean; } // es_actual: el padre de esta sesión (ADR-009)
export interface UsuarioEntrada { nombre: string; email: string; password: string; pin: string; }      // ADR-009
export interface CambioPasswordEntrada { password: string; password_actual?: string; }                  // ADR-010: la actual solo para la propia

// ===== Chat familiar (ADR-011) y Asistente IA (ADR-012) =====
export type RolActorChat = 'padre' | 'hija';
export interface ActorChat {
  actor_id: string; tipo: RolActorChat; id: number; apodo: string;
  avatar: string; color: ColorToken; nivel_ux: NivelUx | null;
}
export interface ParticipantesChat { actual: ActorChat; participantes: ActorChat[]; }
export interface ConfigFirebaseCliente {
  projectId: string; apiKey: string; emulador: boolean;
  authEmulatorUrl: string | null; firestoreEmulatorHost: string | null; firestoreEmulatorPort: number | null;
}
export interface TokenChatRespuesta {
  token: string; expira_en: number; actor: ActorChat;
  participantes: ActorChat[]; configuracion: ConfigFirebaseCliente;
}
export interface MensajeAsistenteHistorial { rol: 'usuario' | 'asistente'; texto: string; }
export interface RespuestaAsistente { respuesta: string; sugerencias: string[]; modo_demo: boolean; }

// ===== Cliente único =====
export interface ApiClient {
  // Sistema y acceso
  salud(): Promise<{ estado: 'ok'; version: string }>;                         // E-01
  login(email: string, password: string): Promise<Sesion>;                     // E-03
  logout(): Promise<void>;                                                     // E-04
  sesion(): Promise<Sesion>;                                                   // E-05
  perfiles(): Promise<PerfilPublico[]>;                                        // E-06
  entrarPerfil(id: number, pin: string): Promise<Sesion>;                      // E-07
  salirPerfil(): Promise<Sesion>;                                              // E-08
  entrarModoPadre(pin: string): Promise<Sesion>;                               // E-09
  salirModoPadre(): Promise<Sesion>;                                           // E-10
  estadoInstalacion(): Promise<EstadoInstalacion>;                             // E-49
  instalar(datos: InstalacionEntrada): Promise<Sesion>;                        // E-50
  // Hija
  dia(fecha?: string): Promise<Dia>;                                           // E-11
  marcarHecha(instanciaId: number, foto?: File): Promise<Instancia>;           // E-12
  progreso(): Promise<Progreso>;                                               // E-13
  recompensasPerfil(): Promise<RecompensaParaPerfil[]>;                        // E-14
  solicitarCanje(recompensaId: number): Promise<Canje>;                        // E-15
  misCanjes(): Promise<Canje[]>;                                               // E-16
  semana(desde?: string): Promise<Semana>;                                     // E-17
  misTareas(): Promise<Tarea[]>;                                               // E-18
  crearTareaPropia(t: TareaPropiaEntrada): Promise<Tarea>;                     // E-19
  editarTareaPropia(id: number, t: TareaPropiaEntrada): Promise<Tarea>;        // E-20
  desactivarTareaPropia(id: number): Promise<void>;                            // E-21
  preferencias(p: { sonidos?: boolean; tema?: PerfilPublico['tema'] }): Promise<PerfilPublico>; // E-22
  // Padre
  adminPerfiles(): Promise<PerfilAdmin[]>;                                     // E-23
  crearPerfil(p: PerfilEntrada): Promise<PerfilAdmin>;                         // E-24
  editarPerfil(id: number, p: PerfilEntrada): Promise<PerfilAdmin>;            // E-25
  desbloquearPerfil(id: number): Promise<PerfilAdmin>;                         // E-26
  borrarPerfil(id: number, definitivo: boolean): Promise<void>;               // E-27
  adminTareas(f?: { perfil_id?: number; activa?: boolean }): Promise<Tarea[]>; // E-28
  crearTarea(t: TareaEntrada): Promise<Tarea>;                                 // E-29
  editarTarea(id: number, t: TareaEntrada): Promise<Tarea>;                    // E-30
  desactivarTarea(id: number): Promise<void>;                                  // E-31
  categorias(): Promise<Categoria[]>;                                          // E-32
  aprobaciones(): Promise<InstanciaRevision[]>;                                // E-33
  revisar(id: number, decision: 'aprobada' | 'devuelta', mensaje?: string): Promise<ResultadoRevision>; // E-34
  aprobarLote(ids: number[]): Promise<ResultadoRevision[]>;                    // E-35
  urlEvidencia(evidenciaId: number): string;                                   // E-36
  adminRecompensas(): Promise<Recompensa[]>;                                   // E-37
  crearRecompensa(r: RecompensaEntrada): Promise<Recompensa>;                  // E-38
  editarRecompensa(id: number, r: RecompensaEntrada): Promise<Recompensa>;     // E-39
  adminCanjes(estado?: EstadoCanje): Promise<Canje[]>;                         // E-40
  revisarCanje(id: number, decision: 'aprobado' | 'rechazado' | 'entregado'): Promise<Canje>; // E-41
  metas(): Promise<Meta[]>;                                                    // E-42
  crearMeta(m: MetaEntrada): Promise<Meta>;                                    // E-43
  editarMeta(id: number, m: MetaEntrada & { estado?: EstadoMeta }): Promise<Meta>; // E-44
  panel(semanaIso?: string): Promise<Panel>;                                   // E-45
  adminSemana(desde?: string, perfilId?: number): Promise<Semana>;             // E-46
  configuracion(): Promise<Configuracion>;                                     // E-47
  guardarConfiguracion(c: ConfiguracionEntrada): Promise<Configuracion>;       // E-48
  adminUsuarios(): Promise<UsuarioAdmin[]>;                                    // E-51 (ADR-009)
  crearUsuario(u: UsuarioEntrada): Promise<UsuarioAdmin>;                      // E-52 (ADR-009)
  cambiarPassword(usuarioId: number, datos: CambioPasswordEntrada): Promise<UsuarioAdmin>; // E-53 (ADR-010)
  // Chat familiar y Asistente IA (ADR-011, ADR-012)
  participantesChat(): Promise<ParticipantesChat>;                                         // E-54
  tokenChat(): Promise<TokenChatRespuesta>;                                                // E-55
  preguntarAsistente(mensaje: string, historial?: MensajeAsistenteHistorial[]): Promise<RespuestaAsistente>; // E-56
}
```

E-02 (`GET /csrf`) no aparece en la interfaz: la implementación lo llama internamente antes de la primera petición mutante y reintenta una vez ante `403 CSRF`.

## 4. Implementaciones del contrato

| Implementación | Archivo | Uso |
|---|---|---|
| `HttpApiClient` | `src/web/src/api/HttpApiClient.ts` | Producción y desarrollo contra CI4 |

`HttpApiClient` es la única implementación (ADR-008). Las pruebas de componentes usan dobles por prueba con la forma de `ApiClient`.
