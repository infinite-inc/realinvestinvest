# 부동산 투자 분석기 — Vercel 배포 가이드

## 파일 구조
```
deploy/
├── index.html    ← 앱 전체 (단일 파일)
└── vercel.json   ← Vercel 라우팅 설정
```

## 배포 방법

### 방법 1. Vercel CLI (터미널)
```bash
# 1. Vercel CLI 설치
npm install -g vercel

# 2. deploy 폴더로 이동
cd deploy

# 3. 배포
vercel --prod
```
→ `https://realestateinvest.vercel.app` 접속 확인

---

### 방법 2. Vercel 웹 대시보드 (드래그앤드롭)
1. [vercel.com](https://vercel.com) 접속 → 로그인
2. **Add New Project** → **Browse** 클릭
3. `deploy/` 폴더 전체 선택 (또는 드래그앤드롭)
4. Framework: **Other** 선택
5. **Deploy** 클릭

---

### 방법 3. GitHub 연동 자동 배포
```bash
cd deploy
git init
git add .
git commit -m "deploy: 부동산 투자 분석기"
git remote add origin https://github.com/유저명/realestateinvest.git
git push -u origin main
```
→ Vercel에서 GitHub repo 연결 → 이후 push 시 자동 배포

---

## 비밀번호 변경
`index.html` 에서 아래 줄 수정:
```js
const APP_PASSWORD = "invest2026";
```

## 사이트 정보
- URL: https://realestateinvest.vercel.app
- 비밀번호: invest2026
- 배포일: 2026-05-03
