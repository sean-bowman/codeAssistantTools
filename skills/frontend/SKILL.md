---
name: frontend
description: Apply frontend engineering patterns for React, Streamlit, authentication, multi-user systems, async operations, and state management when building interfaces for physics models and engineering tools. Covers React hooks/context, Streamlit session state and caching, auth patterns, and async data fetching.
---

# Frontend Design Reference

This skill covers practical frontend patterns for engineering tool development. Sean is not a
frontend specialist, so this skill compensates for knowledge gaps in auth, multi-user patterns,
async, and layout design.

---

## Streamlit (Primary: Python dashboards and physics model UIs)

### Core Mental Model

Streamlit re-runs the entire script top-to-bottom on every user interaction. Design around this:
- All state that must persist across reruns must live in `st.session_state`
- Expensive computations must be cached; raw recalculation on every rerun kills performance
- There is no true async in Streamlit — long operations block the UI

### Session State

```python
# Initialize at top of script (guard with 'not in' to avoid overwrite on rerun)
if 'results' not in st.session_state:
    st.session_state.results = None
if 'configLoaded' not in st.session_state:
    st.session_state.configLoaded = False

# Write to state
st.session_state.results = runCalculation(inputs)

# Read from state
if st.session_state.results is not None:
    displayResults(st.session_state.results)
```

### Caching

```python
# Cache data that is loaded from disk or computed from static inputs
@st.cache_data
def loadPropellantProperties(propellantName: str) -> dict:
    '''Load propellant property table. Re-runs only if propellantName changes.'''
    return readJsonFile(f'data/{propellantName}.json')

# Cache resources that should not be recreated (DB connections, ML models, etc.)
@st.cache_resource
def getDbConnection():
    return connectToDatabase()
```

Cache invalidation: change the function arguments or add `st.cache_data.clear()` explicitly.

### Forms (Prevent Rerun on Every Input)

Wrap related inputs in `st.form` to batch them into a single submission:

```python
with st.form('engine_parameters'):
    chamberPressure = st.number_input('Chamber Pressure [psia]', value=300.0)
    mixtureRatio = st.number_input('Mixture Ratio (O/F)', value=2.0)
    submitted = st.form_submit_button('Calculate')

if submitted:
    results = runEngineCalc(chamberPressure, mixtureRatio)
    st.session_state.results = results
```

### Multi-Page Apps

Use the `pages/` directory structure:

```
app.py               # Main entry point (landing page)
pages/
  1_Engine_Design.py
  2_Feed_System.py
  3_Results.py
```

Page names become navigation labels (underscores → spaces). Leading numbers control ordering.

### Plotly Integration

```python
import plotly.graph_objects as go

fig = go.Figure()
fig.add_trace(go.Scatter(x=xData, y=yData, name='Isp vs O/F'))
fig.update_layout(xaxis_title='O/F [-]', yaxis_title='Isp [s]')

st.plotly_chart(fig, width='stretch')   # fill the container width
```

**Never use `use_container_width`** — it is deprecated and removed after 2025-12-31. Use the
`width` parameter instead, on `st.plotly_chart`, `st.dataframe`, `st.button`, `st.image`, etc.:

- `use_container_width=True`  → `width='stretch'`
- `use_container_width=False` → `width='content'`

This applies to all Streamlit elements that accept `width`, not just Plotly charts.

### Authentication

Use `streamlit-authenticator` for simple multi-user auth:

```python
import streamlit_authenticator as stauth

# Config loaded from YAML: credentials, cookie name/key/expiry
authenticator = stauth.Authenticate(config['credentials'], config['cookie']['name'],
                                     config['cookie']['key'], config['cookie']['expiry_days'])

name, authStatus, username = authenticator.login('Login', 'main')

if authStatus:
    authenticator.logout('Logout', 'main')
    st.write(f'Welcome {name}')
    # ... rest of app
elif authStatus is False:
    st.error('Username/password is incorrect')
```

### Known Limitations

- No true async: long computations freeze the UI; use `st.spinner` for visual feedback
- No persistent server-side state between different users' sessions (use a DB or file)
- Re-runs make global mutable state dangerous; always use `st.session_state`
- Custom components are complex; use built-in widgets for internal tools

---

## React (Three.js viewers, interactive web apps)

### Component Conventions

- Use **functional components with hooks** exclusively; no class components
- One component per file; file name matches component name
- Props types documented with TypeScript or JSDoc

```jsx
// Preferred pattern
function EngineViewer({ engineConfig, onParamChange }) {
  const [viewAngle, setViewAngle] = useState(0)

  return (
    <div className='engine-viewer'>
      {/* ... */}
    </div>
  )
}
```

### State Management

| Scope | Tool | When to Use |
|-------|------|------------|
| Local UI state | `useState` | Component-specific, doesn't need to be shared |
| Derived state | `useMemo` | Expensive computations from existing state |
| Shared state (small) | `useContext` | Theme, user info, simple cross-component sharing |
| Complex shared state | `useReducer` + Context | Multi-action state with complex transitions |
| Server state | React Query / SWR | API data fetching, caching, re-fetching |

### Async Data Fetching

```jsx
useEffect(() => {
  let cancelled = false   // cleanup flag to prevent state update on unmounted component

  async function fetchData() {
    try {
      const data = await api.getEngineData(engineId)
      if (!cancelled) setEngineData(data)
    } catch (err) {
      if (!cancelled) setError(err.message)
    }
  }

  fetchData()
  return () => { cancelled = true }   // cleanup on unmount or dep change
}, [engineId])
```

### Authentication Patterns

**JWT with protected routes:**

```jsx
// Store token in memory (most secure) or localStorage (persistent but XSS risk)
// sessionStorage is a middle ground: persistent across page reloads, cleared on tab close

// Protected route wrapper
function ProtectedRoute({ children }) {
  const { isAuthenticated } = useAuth()
  return isAuthenticated ? children : <Navigate to='/login' />
}

// In router
<Route path='/dashboard' element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
```

Token refresh: intercept 401 responses, attempt refresh, retry original request, redirect to login
if refresh also fails.

### Layout

- **CSS Grid** for page-level layout (rows/columns)
- **Flexbox** for component-level alignment (single-axis distribution)
- Media queries for responsive breakpoints

```css
/* Page shell */
.appLayout {
  display: grid;
  grid-template-columns: 240px 1fr;   /* sidebar + main */
  grid-template-rows: 60px 1fr;       /* header + content */
  height: 100vh;
}
```

---

## General Principles

- **Don't over-engineer**: for internal tools, built-in widgets beat custom components
- **Separate concerns**: data fetching/calculation logic should not live inside render functions
- **Keep state explicit**: avoid global mutable state; make data flow visible
- **Progressive enhancement**: get the basic function working, then add auth/multi-user/polish
- **Error boundaries**: wrap major UI sections so one component failure doesn't crash the whole app

---

## Common Gaps to Watch For

- Forgetting cleanup in `useEffect` (leads to state updates on unmounted components)
- Missing loading/error states in async operations (UI hangs with no feedback)
- Streamlit: not wrapping related inputs in `st.form` (causes premature reruns)
- Streamlit: expensive functions not decorated with `@st.cache_data` (slow every rerun)
- Auth: storing JWT in localStorage without XSS mitigations
- Auth: not handling token expiry gracefully (user gets mysterious 401 errors)