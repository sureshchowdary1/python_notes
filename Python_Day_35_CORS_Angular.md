# Python Day 35 Notes: CORS and Angular Connection

## 1. CORS
The browser blocks calls to a different origin (scheme, host or port) unless the API allows it.
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:4200"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 2. Angular service
```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private http = inject(HttpClient);
  token: string | null = null;          // kept in memory

  login(username: string, password: string) {
    const body = new URLSearchParams({ username, password });
    const headers = { 'Content-Type': 'application/x-www-form-urlencoded' };
    return this.http
      .post<{ access_token: string }>('http://localhost:8000/login', body.toString(), { headers })
      .pipe(tap(r => (this.token = r.access_token)));
  }

  me() {
    return this.http.get<{ user: string }>('http://localhost:8000/me');
  }
}
```

## 3. Interceptor
```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token;
  if (token && req.url.startsWith('http://localhost:8000/')) {
    req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
  return next(req);
};
// app.config.ts
// providers: [provideHttpClient(withInterceptors([authInterceptor]))]
```

## 4. Calling it
```typescript
this.auth.login('demo', 'demo-pass')
  .pipe(switchMap(() => this.auth.me()))
  .subscribe(r => console.log(r.user));   // demo
```

## 5. Where to keep the token
Memory is safer than localStorage but is lost on refresh. An HttpOnly cookie survives refresh and hides the token from scripts, but needs CSRF protection.
