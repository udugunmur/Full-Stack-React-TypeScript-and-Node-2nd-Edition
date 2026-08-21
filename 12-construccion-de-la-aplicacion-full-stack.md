# Parte 4: Desarrollo de la Aplicación Full-Stack

## Capítulo 12: Construcción de la aplicación Full-Stack

### Sección: Introducción

En el [Capítulo 10](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/10-base-de-datos-y-persistencia-con-postgresql-y-prisma.md), construimos una API CRUD completa con Express, Prisma y PostgreSQL. En el [Capítulo 11](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/11-autenticacion-y-autorizacion.md), la protegimos con autenticación JWT, hash de contraseñas con Argon2, control de acceso basado en roles y rotación de tokens de actualización (*refresh tokens*). El backend está completo, pero no tiene cliente. Nada llama aún a esos puntos de conexión.

En este capítulo, construiremos el frontend de React que consume nuestra API autenticada. En el camino, abordaremos la configuración de CORS y la condición de carrera en la actualización de tokens (*token refresh race condition*), un error de concurrencia que puede cerrar la sesión de los usuarios mientras su sesión aún es válida. Al final, tendrá una aplicación full-stack completa donde los usuarios pueden registrarse, iniciar sesión, crear publicaciones y administrar sus perfiles, con la autenticación gestionada de manera fluida entre el cliente y el servidor.

En este capítulo, vamos a cubrir los siguientes temas principales:

- Conexión del frontend al backend
- Creación de un cliente API con seguridad de tipos
- Gestión del estado de autenticación con Redux
- Enrutamiento y rutas protegidas
- Construcción de los componentes de la interfaz de usuario
- Manejo de la actualización de tokens y condiciones de carrera
- Actualizaciones optimistas y retroalimentación en tiempo real
- Pruebas del cliente
- Consideraciones de producción

---

### Sección: Requisitos técnicos

Para seguir este capítulo, necesitará las mismas herramientas que hemos estado utilizando a lo largo del libro: **Node.js 24 o posterior**, **Visual Studio Code** y una **terminal**. También necesitará el proyecto Express + Prisma + PostgreSQL + Auth del [Capítulo 11](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/11-autenticacion-y-autorizacion.md) en ejecución (el backend debe ser accesible para que el frontend se comunique con él).

Todo el código de este capítulo está disponible en el repositorio de GitHub del libro en [https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main](https://github.com/PacktPublishing/Full-Stack-React-TypeScript-and-Node-2nd-Edition/tree/main) en la carpeta `Chap12`.

---

### Sección 1: Conexión del frontend al backend

Cree un nuevo proyecto de React + TypeScript con Vite de la misma manera que lo hemos hecho desde el [Capítulo 4](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/04-aprendizaje-de-conceptos-de-aplicaciones-de-pagina-unica-con-react.md):

```bash
npm create vite@latest chap12-frontend -- --template react-ts cd chap12-frontend npm install @reduxjs/toolkit react-redux react-router
```

La plantilla proporciona `index.html`, `src/main.tsx`, `src/vite-env.d.ts` y `src/index.css`. Consérvelos todos. Luego cree la siguiente estructura de carpetas dentro de `src`:

```text
src/ api/ # API client, interceptors, typed endpoints features/ # Feature modules (auth, posts, profile) routes/ # Route definitions and guards components/ # Shared UI components store/ # Redux store configuration types/ # Shared TypeScript interfaces
```

Esta separación mantiene cada responsabilidad en su propio espacio. La carpeta `api` maneja toda la comunicación con el backend. La carpeta `features` agrupa componentes relacionados, hooks y slices de Redux por dominio en lugar de por tipo de archivo. La carpeta `routes` define la estructura de navegación y las reglas de acceso de la aplicación.

#### El error CORS

Cuando solicita datos de `http://localhost:3000/api` mientras su aplicación React se ejecuta en `http://localhost:5173`, el navegador bloquea la solicitud. Abra la consola de desarrollo de su navegador y verá algo como esto:

```text
Access to fetch at 'http://localhost:3000/api/v1/posts' from origin 'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

Esto es el Intercambio de Recursos de Origen Cruzado (**CORS**) en acción. Los navegadores aplican una política de seguridad llamada **Política del Mismo Origen** (*Same-Origin Policy*), que impide que JavaScript en un origen (una combinación de protocolo, host y puerto) lea respuestas de un origen diferente. Su aplicación React está en el puerto 5173 y su API está en el puerto 3000. Puertos diferentes significan orígenes diferentes, por lo que el navegador bloquea la respuesta. 

Para ser precisos, no bloquea la solicitud en sí. Su API recibe la solicitud, la procesa y devuelve una respuesta. Luego, el navegador inspecciona los encabezados de respuesta, no ve ningún permiso CORS y se niega a permitir que su JavaScript lea los datos. La solicitud tuvo éxito a nivel de red; el navegador simplemente ocultó el resultado de su código. Por lo tanto, CORS no es un firewall del lado del servidor, sino una política del navegador que protege al usuario.

La solución es indicarle al navegador que su API permite explícitamente solicitudes desde el origen de su frontend.

> **Figura 12.1** – Cómo funciona CORS. El navegador envía la solicitud y el backend la procesa, pero el navegador bloquea la lectura de la respuesta por parte de JavaScript a menos que estén presentes los encabezados CORS correctos. Agregar encabezados Access-Control-Allow-Origin y Access-Control-Allow-Credentials le indica al navegador que es seguro exponer la respuesta.

#### Configuración de CORS en el backend

Instale el middleware `cors` en su proyecto de backend del [Capítulo 11](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/11-autenticacion-y-autorizacion.md). Este es el único cambio de backend en todo este capítulo; todo lo demás que construimos en el [Capítulo 11](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/11-autenticacion-y-autorizacion.md) permanece exactamente como está.

```bash
npm install cors npm install -D @types/cors
```

Luego agréguelo a su pila de middleware, después de Helmet y antes de la limitación de tasa (*rate limiting*):

```typescript
import cors from 'cors'; app.use(cors({ origin: 'http://localhost:5173', credentials: true, }));
```

La opción `origin` le dice al navegador qué origen tiene permitido leer las respuestas. La opción `credentials: true` es crítica para nosotros porque usamos cookies `httpOnly` para los tokens de actualización. Sin ella, el navegador no enviará cookies en solicitudes de origen cruzado y nuestro punto de conexión de actualización nunca recibirá el token de actualización.

Cuando `credentials` es `true`, no puede utilizar un comodín (`*`) para el origen. El navegador requiere un origen explícito cuando hay credenciales involucradas. El middleware también envía un encabezado de respuesta `Access-Control-Allow-Credentials: true`, que es lo que le indica al navegador que es seguro exponer la respuesta al JavaScript del frontend.

#### El proxy de desarrollo de Vite

Existe un segundo enfoque para el desarrollo que evita CORS por completo. Vite puede actuar como proxy de solicitudes a la API para que, desde la perspectiva del navegador, todo provenga del mismo origen:

```typescript
// vite.config.ts import { defineConfig } from 'vite'; import react from '@vitejs/plugin-react'; export default defineConfig({ plugins: [react()], server: { proxy: { '/api': { target: 'http://localhost:3000', changeOrigin: true, }, }, }, });
```

Con esta configuración, una llamada `fetch` a `/api/v1/posts` desde su código de React llega al servidor de desarrollo de Vite, que la reenvía a `http://localhost:3000/api/v1/posts`. El navegador ve una solicitud del mismo origen, por lo que no se necesitan encabezados CORS. Para que esto funcione, sus llamadas `fetch` deben usar rutas relativas (`/api/v1/posts`) en lugar de URLs absolutas (`http://localhost:3000/api/v1/posts`).

Configuramos ambos enfoques: la configuración CORS del backend porque la producción la necesita y el proxy de Vite porque simplifica el desarrollo local y evita problemas de rutas de cookies entre puertos.

#### Variables de entorno

Vite expone variables de entorno al código del cliente solo cuando tienen el prefijo `VITE_`. Cree un archivo `.env` en su proyecto frontend:

```env
VITE_API_URL=http://localhost:3000/api
```

Acceda a él en el código con `import.meta.env.VITE_API_URL`. Durante el desarrollo con el proxy activo, puede configurarlo simplemente como `/api`.

---

### Sección 2: Creación de un cliente API con seguridad de tipos

Necesitamos una capa entre nuestros componentes de React y la red. Esta capa adjunta encabezados de autenticación, maneja la expiración de tokens y proporciona respuestas tipadas.

#### El cliente base

Defina las clases de error en `src/api/errors.ts`:

```typescript
// src/api/errors.ts export class AuthError extends Error { constructor(message: string) { super(message); this.name = 'AuthError'; } } export class ApiError extends Error { status: number; constructor(status: number, message: string) { super(message); this.status = status; this.name = 'ApiError'; } }
```

Ahora cree el cliente en `src/api/client.ts`:

```typescript
// src/api/client.ts import { ApiError, AuthError } from './errors'; import { getAccessToken } from './token'; import { attemptTokenRefresh } from './refresh'; const BASE_URL = import.meta.env.VITE_API_URL; interface RequestOptions extends Omit<RequestInit, 'body'> { body?: unknown; } export async function apiClient<T>( endpoint: string, options: RequestOptions = {} ): Promise<T> { const { body, headers: customHeaders, ...restOptions } = options; const headers: HeadersInit = { 'Content-Type': 'application/json', ...customHeaders, }; const accessToken = getAccessToken(); if (accessToken) { (headers as Record<string, string>)['Authorization'] = `Bearer ${accessToken}`; } const response = await fetch(`${BASE_URL}${endpoint}`, { ...restOptions, headers, credentials: 'include', body: body ? JSON.stringify(body) : undefined, }); if (response.status === 401) { const refreshed = await attemptTokenRefresh(); if (refreshed) { return apiClient<T>(endpoint, options); } throw new AuthError('Session expired'); } if (!response.ok) { const error = await response.json().catch(() => ({})); throw new ApiError(response.status, error.message ?? 'Request failed'); } if (response.status === 204) { return undefined as T; } return response.json() as Promise<T>; }
```

Puntos clave:
1. `credentials: 'include'` indica al navegador que envíe cookies con cada solicitud.
2. El parámetro genérico `<T>` proporciona respuestas con seguridad de tipos.
3. El manejo de 401 desencadena un intento de actualización silenciosa antes de fallar.

> [!IMPORTANT]
> Si el endpoint es `/auth/refresh` en sí, debe lanzar el error inmediatamente en lugar de llamar a `attemptTokenRefresh` para evitar un bloqueo por recursión infinita (*deadlock*).

#### Gestión de tokens en memoria

El token de acceso reside en una variable con ámbito de módulo, no en el almacenamiento del navegador (`localStorage` o `sessionStorage` son vulnerables a scripts maliciosos inyectados mediante XSS).

Cree `src/api/token.ts`:

```typescript
// src/api/token.ts let accessToken: string | null = null; export function getAccessToken(): string | null { return accessToken; } export function setAccessToken(token: string | null): void { accessToken = token; }
```

Esta variable sobrevive a los re-renderizados de los componentes, pero se pierde al actualizar la página. Cuando la página se carga, la aplicación llama al endpoint de actualización para obtener un nuevo token de acceso a partir de la cookie `httpOnly`.

#### Funciones de endpoint tipadas

Cree `src/api/endpoints.ts`:

```typescript
// src/api/endpoints.ts import { apiClient } from './client'; import type { User, Post, LoginResponse, PostList } from '../types'; export const authApi = { login: (email: string, password: string) => apiClient<LoginResponse>('/auth/login', { method: 'POST', body: { email, password }, }), register: (email: string, password: string, username: string) => apiClient<LoginResponse>('/auth/register', { method: 'POST', body: { email, password, username }, }), refresh: () => apiClient<{ accessToken: string }>('/auth/refresh', { method: 'POST', }), logout: () => apiClient<void>('/auth/logout', { method: 'POST' }), }; export const postsApi = { getAll: () => apiClient<PostList>('/v1/posts'), getById: (id: string) => apiClient<Post>(`/v1/posts/${id}`), create: (data: { title: string; content: string }) => apiClient<Post>('/v1/posts', { method: 'POST', body: data }), update: (id: string, data: { title?: string; content?: string }) => apiClient<Post>(`/v1/posts/${id}`, { method: 'PUT', body: data }), delete: (id: string) => apiClient<void>(`/v1/posts/${id}`, { method: 'DELETE' }), }; export const usersApi = { getProfile: () => apiClient<User>('/v1/users/me'), getAll: () => apiClient<User[]>('/v1/users'), };
```

---

### Sección 3: Gestión del estado de autenticación con Redux

Construiremos la gestión de estado en cuatro partes: el auth slice, los async thunks, los reducers y la configuración del store.

#### El auth slice

Cree `src/features/auth/authSlice.ts`:

```typescript
// src/features/auth/authSlice.ts import { createSlice, createAsyncThunk } from '@reduxjs/toolkit'; import { authApi, usersApi } from '../../api/endpoints'; import { setAccessToken } from '../../api/token'; import type { User } from '../../types'; interface AuthState { user: User | null; isAuthenticated: boolean; isLoading: boolean; error: string | null; } const initialState: AuthState = { user: null, isAuthenticated: false, isLoading: true, error: null, };
```

`isLoading` comienza en `true` a propósito para evitar el parpadeo (*flash*) donde un usuario conectado ve brevemente la página de inicio de sesión antes de ser redirigido.

#### Async thunks

Agregue los thunks a `src/features/auth/authSlice.ts`:

```typescript
export const login = createAsyncThunk( 'auth/login', async (credentials: { email: string; password: string }, { rejectWithValue }) => { try { const response = await authApi.login(credentials.email, credentials.password); setAccessToken(response.accessToken); return response.user; } catch (error) { return rejectWithValue( error instanceof Error ? error.message : 'Login failed' ); } } ); export const register = createAsyncThunk( 'auth/register', async ( data: { email: string; password: string; username: string }, { rejectWithValue } ) => { try { const response = await authApi.register(data.email, data.password, data.username); setAccessToken(response.accessToken); return response.user; } catch (error) { return rejectWithValue( error instanceof Error ? error.message : 'Registration failed' ); } } ); export const logout = createAsyncThunk('auth/logout', async () => { await authApi.logout(); setAccessToken(null); }); export const initializeAuth = createAsyncThunk( 'auth/initialize', async (_, { rejectWithValue }) => { try { const { accessToken } = await authApi.refresh(); setAccessToken(accessToken); const user = await usersApi.getProfile(); return user; } catch { setAccessToken(null); return rejectWithValue('No valid session'); } } );
```

El thunk `initializeAuth` se ejecuta al montar la aplicación: llama al endpoint de actualización y, si tiene éxito, recupera el perfil del usuario.

#### Los reducers del slice

Agregue el slice y sus reducers en `src/features/auth/authSlice.ts`:

```typescript
const authSlice = createSlice({ name: 'auth', initialState, reducers: { clearError: (state) => { state.error = null; }, }, extraReducers: (builder) => { builder .addCase(login.pending, (state) => { state.isLoading = true; state.error = null; }) .addCase(login.fulfilled, (state, action) => { state.isLoading = false; state.isAuthenticated = true; state.user = action.payload; }) .addCase(login.rejected, (state, action) => { state.isLoading = false; state.error = action.payload as string; }) .addCase(register.fulfilled, (state, action) => { state.isLoading = false; state.isAuthenticated = true; state.user = action.payload; }) .addCase(logout.fulfilled, (state) => { state.user = null; state.isAuthenticated = false; }) .addCase(initializeAuth.fulfilled, (state, action) => { state.isLoading = false; state.isAuthenticated = true; state.user = action.payload; }) .addCase(initializeAuth.rejected, (state) => { state.isLoading = false; state.isAuthenticated = false; }); }, }); export const { clearError } = authSlice.actions; export default authSlice.reducer;
```

#### Configuración del store

Cree `src/store/index.ts`:

```typescript
// src/store/index.ts import { configureStore } from '@reduxjs/toolkit'; import authReducer from '../features/auth/authSlice'; export const store = configureStore({ reducer: { auth: authReducer, }, }); export type RootState = ReturnType<typeof store.getState>; export type AppDispatch = typeof store.dispatch;
```

---

### Sección 4: Enrutamiento y rutas protegidas

En React Router v7, todo se importa directamente desde `react-router`.

#### Estructura de rutas

Cree `src/routes/AppRouter.tsx`:

```tsx
// src/routes/AppRouter.tsx import { BrowserRouter, Routes, Route } from 'react-router'; import { Layout } from '../components/Layout'; import { ProtectedRoute } from './ProtectedRoute'; import { AdminRoute } from './AdminRoute'; import { LoginPage } from '../features/auth/LoginPage'; import { RegisterPage } from '../features/auth/RegisterPage'; import { PostsPage } from '../features/posts/PostsPage'; import { CreatePostPage } from '../features/posts/CreatePostPage'; export function AppRouter() { return ( <BrowserRouter> <Routes> <Route element={<Layout />}> {/* Public routes */} <Route path="/login" element={<LoginPage />} /> <Route path="/register" element={<RegisterPage />} /> {/* Protected routes */} <Route element={<ProtectedRoute />}> <Route path="/" element={<PostsPage />} /> <Route path="/posts/:id" element={<div>coming soon</div>} /> <Route path="/posts/new" element={<CreatePostPage />} /> <Route path="/profile" element={<div>coming soon</div>} /> </Route> {/* Admin routes */} <Route element={<AdminRoute />}> <Route path="/admin" element={<div>coming soon</div>} /> </Route> </Route> </Routes> </BrowserRouter> ); }
```

Cree `src/components/Layout.tsx`:

```tsx
// src/components/Layout.tsx import { Outlet } from 'react-router'; import { Navigation } from './Navigation'; export function Layout() { return ( <> <Navigation /> <Outlet /> </> ); }
```

#### El componente ProtectedRoute

Cree `src/routes/ProtectedRoute.tsx`:

```tsx
// src/routes/ProtectedRoute.tsx import { Navigate, Outlet, useLocation } from 'react-router'; import { useAppSelector } from '../store/hooks'; export function ProtectedRoute() { const { isAuthenticated, isLoading } = useAppSelector((state) => state.auth); const location = useLocation(); if (isLoading) { return <div>Loading...</div>; } if (!isAuthenticated) { return <Navigate to="/login" state={{ from: location }} replace />; } return <Outlet />; }
```

#### El componente AdminRoute

Cree `src/routes/AdminRoute.tsx`:

```tsx
// src/routes/AdminRoute.tsx import { Navigate, Outlet } from 'react-router'; import { useAppSelector } from '../store/hooks'; export function AdminRoute() { const { user, isAuthenticated, isLoading } = useAppSelector( (state) => state.auth ); if (isLoading) { return <div>Loading...</div>; } if (!isAuthenticated) { return <Navigate to="/login" replace />; } if (user?.role !== 'ADMIN') { return <Navigate to="/" replace />; } return <Outlet />; }
```

#### Redirección después del inicio de sesión

```typescript
const location = useLocation(); const navigate = useNavigate(); const from = (location.state as { from?: { pathname: string } })?.from?.pathname ?? '/'; // After successful login: navigate(from, { replace: true });
```

---

### Sección 5: Construcción de los componentes de la interfaz de usuario

#### Inicializador de autenticación en la raíz

Cree `src/App.tsx`:

```tsx
// src/App.tsx import { useEffect } from 'react'; import { Provider } from 'react-redux'; import { store } from './store'; import { useAppDispatch } from './store/hooks'; import { initializeAuth } from './features/auth/authSlice'; import { AppRouter } from './routes/AppRouter'; import { ErrorBoundary } from './components/ErrorBoundary'; function AuthInitializer({ children }: { children: React.ReactNode }) { const dispatch = useAppDispatch(); useEffect(() => { dispatch(initializeAuth()); }, [dispatch]); return <>{children}</>; } export default function App() { return ( <Provider store={store}> <ErrorBoundary fallback={<div>Something went wrong.</div>}> <AuthInitializer> <AppRouter /> </AuthInitializer> </ErrorBoundary> </Provider> ); }
```

#### El formulario de inicio de sesión

Cree `src/features/auth/LoginPage.tsx`:

```tsx
// src/features/auth/LoginPage.tsx import { useActionState } from 'react'; import { useAppDispatch, useAppSelector } from '../../store/hooks'; import { login } from './authSlice'; import { useNavigate, useLocation, Link } from 'react-router'; export function LoginPage() { const dispatch = useAppDispatch(); const navigate = useNavigate(); const location = useLocation(); const { error } = useAppSelector((state) => state.auth); const from = (location.state as { from?: { pathname: string } })?.from?.pathname ?? '/'; const [, submitAction, isPending] = useActionState( async (_prev: null, formData: FormData) => { const email = formData.get('email') as string; const password = formData.get('password') as string; const result = await dispatch(login({ email, password })); if (login.fulfilled.match(result)) { navigate(from, { replace: true }); } return null; }, null ); return ( <form action={submitAction}> <h1>Log In</h1> {error&&<p className="error">{error}</p>} <input name="email" type="email" placeholder="Email" required /> <input name="password" type="password" placeholder="Password" required /> <button type="submit" disabled={isPending}> {isPending ? 'Logging in...' : 'Log In'} </button> <p> Don't have an account? <Link to="/register">Register</Link> </p> </form> ); }
```

#### El formulario de registro

Controlador de acción para `RegisterPage`:

```typescript
const [, submitAction, isPending] = useActionState( async (_prev: null, formData: FormData) => { const email = formData.get('email') as string; const password = formData.get('password') as string; const username = formData.get('username') as string; const result = await dispatch(register({ email, password, username })); if (register.fulfilled.match(result)) { navigate('/', { replace: true }); } return null; }, null );
```

#### La lista de publicaciones

Cree `src/features/posts/PostsPage.tsx`:

```tsx
// src/features/posts/PostsPage.tsx import { useEffect, useState } from 'react'; import { Link } from 'react-router'; import { postsApi } from '../../api/endpoints'; import type { Post } from '../../types'; export function PostsPage() { const [posts, setPosts] = useState<Post[]>([]); const [isLoading, setIsLoading] = useState(true); useEffect(() => { postsApi.getAll() .then((res) => setPosts(res.data)) .finally(() => setIsLoading(false)); }, []); if (isLoading) { return <p>Loading posts...</p>; } return ( <div> <h1>Posts</h1> <Link to="/posts/new">Create Post</Link> {posts.map((post) => ( <article key={post.id}> <Link to={`/posts/${post.id}`}> <h2>{post.title}</h2> </Link> <p>{post.content.slice(0, 150)}...</p> </article> ))} </div> ); }
```

#### Formulario de creación de publicación

Cree `src/features/posts/CreatePostPage.tsx`:

```tsx
// src/features/posts/CreatePostPage.tsx import { useActionState } from 'react'; import { useNavigate } from 'react-router'; import { postsApi } from '../../api/endpoints'; export function CreatePostPage() { const navigate = useNavigate(); const [error, submitAction, isPending] = useActionState( async (_prev: string | null, formData: FormData) => { const title = formData.get('title') as string; const content = formData.get('content') as string; try { await postsApi.create({ title, content }); navigate('/'); return null; } catch (e) { return e instanceof Error ? e.message : 'Failed to create post'; } }, null ); return ( <form action={submitAction}> <h1>Create Post</h1> {error&&<p className="error">{error}</p>} <input name="title" placeholder="Title" required /> <textarea name="content" placeholder="Content" rows={10} required /> <button type="submit" disabled={isPending}> {isPending ? 'Creating...' : 'Create Post'} </button> </form> ); }
```

#### Navegación con renderizado condicional

Cree `src/components/Navigation.tsx`:

```tsx
// src/components/Navigation.tsx import { Link } from 'react-router'; import { useAppSelector, useAppDispatch } from '../store/hooks'; import { logout } from '../features/auth/authSlice'; export function Navigation() { const { isAuthenticated, user } = useAppSelector((state) => state.auth); const dispatch = useAppDispatch(); return ( <nav> <Link to="/">Home</Link> {isAuthenticated ? ( <> <Link to="/posts/new">New Post</Link> <Link to="/profile">{user?.username}</Link> {user?.role==='ADMIN'&&<Link to="/admin">Admin</Link>} <button onClick={() => dispatch(logout())}>Logout</button> </> ) : ( <> <Link to="/login">Login</Link> <Link to="/register">Register</Link> </> )} </nav> ); }
```

> **Figura 12.2** – El ciclo de vida del token del lado del cliente. Después del inicio de sesión, el token de acceso reside en una variable JavaScript y se envía con cada solicitud a la API. Cuando caduca (401), el cliente llama silenciosamente al punto de conexión de actualización, que lee la cookie httpOnly automáticamente. Se emite un nuevo token de acceso y la solicitud original se reintenta.

---

### Sección 6: Manejo de la actualización de tokens y condiciones de carrera

#### El problema

Si un usuario regresa a la pestaña después de 20 minutos y desencadena tres llamadas a la API en paralelo, todas recibirán un 401. Sin coordinación, las tres llamarían al endpoint de actualización. La primera llamada tiene éxito y consume el token de actualización. La segunda y tercera llamadas envían el token ya consumido. Debido a la detección de reutilización (*reuse detection*), el servidor invalida todos los tokens del usuario, cerrando su sesión injustamente.

#### La solución

Permitir que solo proceda una llamada de actualización y hacer que las demás esperen a la misma promesa.

Cree `src/api/refresh.ts`:

```typescript
// src/api/refresh.ts import { authApi } from './endpoints'; import { setAccessToken } from './token'; let refreshPromise: Promise<boolean> | null = null; export async function attemptTokenRefresh(): Promise<boolean> { if (refreshPromise) { return refreshPromise; } refreshPromise = performRefresh(); const result = await refreshPromise; refreshPromise = null; return result; } async function performRefresh(): Promise<boolean> { try { const { accessToken } = await authApi.refresh(); setAccessToken(accessToken); return true; } catch { setAccessToken(null); return false; } }
```

> **Figura 12.3** – La condición de carrera en la actualización de tokens. Sin deduplicación (izquierda), tres 401 concurrentes desencadenan tres llamadas de actualización independientes y la rotación de tokens invalida todos los tokens. Con deduplicación (derecha), las tres solicitudes esperan la misma promesa, lo que da como resultado exactamente una llamada de actualización.

---

### Sección 7: Actualizaciones optimistas y retroalimentación en tiempo real

#### Eliminación optimista de publicaciones

```tsx
import { useOptimistic, useTransition } from 'react'; function PostsList({ initialPosts }: { initialPosts: Post[] }) { const [posts, setPosts] = useState(initialPosts); const [optimisticPosts, removeOptimistic] = useOptimistic( posts, (current, deletedId: string) => current.filter((p) => p.id !== deletedId) ); const [, startTransition] = useTransition(); async function handleDelete(id: string) { startTransition(async () => { removeOptimistic(id); try { await postsApi.delete(id); setPosts((prev) => prev.filter((p) => p.id !== id)); } catch { // Optimistic state reverts automatically when transition settles // Show an error toast to the user } }); } return ( <ul> {optimisticPosts.map((post) => ( <li key={post.id}> {post.title} <button onClick={() => handleDelete(post.id)}>Delete</button> </li> ))} </ul> ); }
```

#### Límites de error para fallos de API

Cree `src/components/ErrorBoundary.tsx`:

```tsx
// src/components/ErrorBoundary.tsx import { Component, type ReactNode } from 'react'; interface Props { children: ReactNode; fallback: ReactNode; } interface State { hasError: boolean; } export class ErrorBoundary extends Component<Props, State> { state: State = { hasError: false }; static getDerivedStateFromError(): State { return { hasError: true }; } render() { if (this.state.hasError) { return this.props.fallback; } return this.props.children; } }
```

---

### Sección 8: Pruebas del cliente

#### Pruebas unitarias del auth slice

Cree `src/features/auth/authSlice.test.ts`:

```typescript
// src/features/auth/authSlice.test.ts import { describe, it, expect } from 'vitest'; import authReducer, { clearError } from './authSlice'; describe('auth reducer', () => { const initialState = { user: null, isAuthenticated: false, isLoading: true, error: null, }; it('should return the initial state', () => { expect(authReducer(undefined, { type: 'unknown' })).toEqual(initialState); }); it('should clear error', () => { const stateWithError = { ...initialState, error: 'Something went wrong' }; expect(authReducer(stateWithError, clearError())).toEqual(initialState); }); it('should set user on login fulfilled', () => { const user = { id: '1', username: 'Test', email: 'test@test.com', role: 'USER' }; const action = { type: 'auth/login/fulfilled', payload: user }; const state = authReducer(initialState, action); expect(state.isAuthenticated).toBe(true); expect(state.user).toEqual(user); expect(state.isLoading).toBe(false); }); it('should clear user on logout fulfilled', () => { const loggedInState = { ...initialState, isAuthenticated: true, user: { id: '1', username: 'Test', email: 'test@test.com', role: 'USER' }, }; const action = { type: 'auth/logout/fulfilled' }; const state = authReducer(loggedInState, action); expect(state.isAuthenticated).toBe(false); expect(state.user).toBeNull(); }); });
```

#### Pruebas de componentes con React Testing Library

Cree `src/features/auth/LoginPage.test.tsx`:

```tsx
// src/features/auth/LoginPage.test.tsx import { describe, it, expect, vi } from 'vitest'; import { render, screen } from '@testing-library/react'; import userEvent from '@testing-library/user-event'; import { Provider } from 'react-redux'; import { MemoryRouter } from 'react-router'; import { configureStore } from '@reduxjs/toolkit'; import authReducer from './authSlice'; import { LoginPage } from './LoginPage'; function renderWithProviders(ui: React.ReactElement) { const store = configureStore({ reducer: { auth: authReducer }, preloadedState: { auth: { user: null, isAuthenticated: false, isLoading: false, error: null, }, }, }); return render( <Provider store={store}> <MemoryRouter>{ui}</MemoryRouter> </Provider> ); } describe('LoginPage', () => { it('renders login form', () => { renderWithProviders(<LoginPage />); expect(screen.getByPlaceholderText('Email')).toBeInTheDocument(); expect(screen.getByPlaceholderText('Password')).toBeInTheDocument(); expect(screen.getByRole('button', { name: /log in/i })).toBeInTheDocument(); }); it('displays error from state', () => { const store = configureStore({ reducer: { auth: authReducer }, preloadedState: { auth: { user: null, isAuthenticated: false, isLoading: false, error: 'Invalid credentials', }, }, }); render( <Provider store={store}> <MemoryRouter> <LoginPage /> </MemoryRouter> </Provider> ); expect(screen.getByText('Invalid credentials')).toBeInTheDocument(); }); });
```

#### Simulación de la capa API

```typescript
import { vi } from 'vitest'; import * as endpoints from '../../api/endpoints'; vi.mock('../../api/endpoints', () => ({ authApi: { login: vi.fn(), register: vi.fn(), refresh: vi.fn(), logout: vi.fn(), }, postsApi: { getAll: vi.fn(), create: vi.fn(), delete: vi.fn(), }, }));
```

---

### Sección 9: Consideraciones de producción

#### Compilación para producción

```bash
npm run build npm run preview
```

#### Configuración del entorno

Cree `.env.production`:

```env
VITE_API_URL=https://api.yourdomain.com
```

#### CORS para producción

```typescript
app.use(cors({ origin: process.env.ALLOWED_ORIGIN ?? 'http://localhost:5173', credentials: true, }));
```

#### Lista de verificación de seguridad

- **Sin tokens en `localStorage`**: Mantenga el token de acceso en memoria y el token de actualización en una cookie `httpOnly`.
- **Flags `httpOnly` y `Secure` en cookies**: En producción, asegúrese de incluir `secure: true` y `sameSite: 'strict'`.
- **Sin datos confidenciales en cargas útiles de JWT**: Los JWT están codificados, no cifrados.
- **Content Security Policy mediante Helmet**: Aplique encabezados estrictos.
- **Validación de entrada en ambos lados**: Zod en el backend y validación interactiva en el cliente.

#### Arquitectura de despliegue

- **Frontend React (SPA)**: Servido desde una red de distribución de contenido (CDN) como Vercel, Netlify o Cloudflare Pages.
- **API Express**: Desplegada en una plataforma Node.js como Railway, Render, Fly.io o VPS con Docker.
- **Base de datos PostgreSQL**: Alojada en un servicio administrado o contenedor dedicado.

> **Figura 12.4** – Arquitectura de despliegue en producción. La SPA de React se sirve desde una CDN, la API de Express se ejecuta en un host Node.js y PostgreSQL se administra por separado. Toda la comunicación se realiza a través de HTTPS con los encabezados CORS adecuados.

---

### Sección: Resumen

Este capítulo conectó el backend de los capítulos anteriores con un frontend funcional en React. Comenzamos con CORS, el error que aparece la primera vez que una aplicación React en un puerto llama a una API en otro, y lo resolvimos con el middleware `cors` para producción y el proxy de Vite para el desarrollo local.

A partir de ahí, construimos un cliente API con seguridad de tipos sobre `fetch`, con un interceptor que adjunta el token de acceso y maneja las respuestas 401 actualizando el token en segundo plano. El estado de autenticación reside en Redux Toolkit en lugar de React Context, porque el interceptor se ejecuta fuera del árbol de componentes y necesita acceso sincrónico al token. El token de acceso permanece en una variable con ámbito de módulo en lugar de `localStorage`, mientras que el token de actualización reside en una cookie `httpOnly` que el navegador administra por sí mismo.

React Router en modo declarativo nos proporcionó la estructura de enrutamiento, con `ProtectedRoute` y `AdminRoute` verificando la autenticación y el rol antes de renderizar a sus hijos. Los formularios utilizaron `useActionState` con `FormData` nativo, y `useOptimistic` brindó a los usuarios información instantánea sobre las mutaciones mientras el servidor respondía.

La parte más desafiante fue la condición de carrera en la actualización de tokens que se anticipó en el [Capítulo 11](file:///Users/edugonmor/repos/Full-Stack-React-TypeScript-and-Node-2nd-Edition/11-autenticacion-y-autorizacion.md). Una promesa con ámbito de módulo deduplica las llamadas de actualización concurrentes, de modo que varios 401 simultáneos desencadenan exactamente una actualización en lugar de activar la detección de reutilización de la rotación de tokens. En cuanto a las pruebas, realizamos pruebas unitarias de reducers, pruebas de componentes respaldadas por un store real de Redux y pruebas de integración que simulan el límite de la API.

El resultado es una aplicación TypeScript full-stack completa donde los tipos del esquema de Prisma se transmiten hasta los componentes de React, y la autenticación se maneja de manera consistente desde el registro y el inicio de sesión hasta la actualización y el cierre de sesión.
