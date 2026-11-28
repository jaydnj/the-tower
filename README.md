# 더 타워 (The Tower) · 웹 빌드 v0.7

love.js 호환 모드 정적 빌드입니다. `index.html`을 파일로 바로 열면 동작하지 않습니다. HTTP로 여세요.

```bash
cd web
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

세이브는 브라우저 IndexedDB에 저장됩니다.
