# Login Page & Auth

| Campo | Valor |
|-------|-------|
| **Archivos** | `components/LoginPage.tsx`, `auth/AuthContext.tsx` |
| **Libreria** | `@react-oauth/google` |
| **Storage** | `localStorage` (key: `bff_token`) |

## LoginPage

Pagina de login con Google OAuth. Diseno minimalista con animacion de olas:

```
┌─────────────────────────────────────┐
│                                     │
│                                     │
│          [Logo OceanTides]          │
│      Solo cuentas autorizadas       │
│                                     │
│    [G  Acceder con Google]          │
│                                     │
│    ┌─────────────────────────┐      │
│    │ Acceso denegado (error) │      │  ← Solo si auth falla
│    └─────────────────────────┘      │
│                                     │
│  ~~~~~ waves animation ~~~~~        │
│  ~~~~~~~~~~~~~~~~~~~~~~~~~          │
└─────────────────────────────────────┘
```

### Google Login flow

```typescript
const googleLogin = useGoogleLogin({
  onSuccess: (resp) => {
    login(resp.access_token)  // Envia al backend
  },
  onError: () => {},
})
```

### Animacion de olas

SVG con parallax waves (solo desktop). Mobile tiene version simplificada.

## AuthContext

React Context que maneja el estado de autenticacion global:

```typescript
interface AuthState {
  user: User | null       // {email, name, picture}
  token: string | null    // JWT
  loading: boolean        // Verificando token al mount
  error: string | null    // Mensaje de error
  login: (credential: string) => Promise<void>
  logout: () => void
}
```

### Provider hierarchy

```
main.tsx:
  <GoogleOAuthProvider clientId={VITE_GOOGLE_CLIENT_ID}>
    <AuthProvider>
      <App />
    </AuthProvider>
  </GoogleOAuthProvider>
```

### Flujo de login

```typescript
const login = useCallback(async (accessToken: string) => {
  setError(null)

  // 1. Enviar access_token al backend
  const res = await fetch('/api/auth/google', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ access_token: accessToken }),
  })

  // 2. Manejar errores
  if (res.status === 403) {
    setError('Acceso denegado')  // Email no en whitelist
    return
  }

  // 3. Guardar JWT y datos del usuario
  const data = await res.json()
  localStorage.setItem('bff_token', data.token)
  setToken(data.token)
  setUser(data.user)
}, [])
```

### Verificacion al mount

Al cargar la pagina, si hay un token en localStorage, se verifica:

```typescript
useEffect(() => {
  if (!token) {
    setLoading(false)
    return
  }
  // Verificar token con backend
  fetch('/api/auth/me', {
    headers: { Authorization: `Bearer ${token}` }
  })
    .then((r) => r.json())
    .then((u) => setUser(u))    // Token valido
    .catch(() => logout())       // Token expirado/invalido
    .finally(() => setLoading(false))
}, [token])
```

### Logout

```typescript
const logout = useCallback(() => {
  localStorage.removeItem('bff_token')
  setToken(null)
  setUser(null)
}, [])
```

## Hook: useAuth()

```typescript
export function useAuth() {
  const ctx = useContext(AuthContext)
  if (!ctx) throw new Error('useAuth must be inside AuthProvider')
  return ctx
}

// Uso:
const { user, token, loading, error, login, logout } = useAuth()
```

## Variable de entorno

```
VITE_GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
```

---

**Anterior:** [Modales](06-Frontend-Modales) | **Siguiente:** [Componentes Legacy](06-Frontend-Componentes-Legacy) | **Indice:** [Home](Home)
