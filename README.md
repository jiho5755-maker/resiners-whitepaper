# Resiners 화이트페이퍼 2025

Resiners® Clear Space White Paper의 한국어 버전입니다.

## 📁 파일 구조

```
resiners-whitepaper/
├── index.html          # 메인 HTML 파일
├── style.css          # 스타일시트
└── README.md          # 이 파일
```

## 🚀 GitHub Pages 배포 방법

### 1단계: GitHub 저장소 생성

1. GitHub에 로그인
2. 우측 상단의 **+** 버튼 클릭 → **New repository**
3. 저장소 이름 입력 (예: `resiners-whitepaper`)
4. **Public** 선택 (중요!)
5. **Initialize this repository with a README** 체크 해제
6. **Create repository** 클릭

### 2단계: 파일 업로드

#### 방법 A: 웹 인터페이스 사용
1. 생성된 저장소 페이지에서 **uploading an existing file** 클릭
2. `index.html`과 `style.css` 파일을 드래그 앤 드롭
3. **Commit changes** 클릭

#### 방법 B: Git 명령어 사용
```bash
cd resiners-whitepaper
git init
git add .
git commit -m "Initial commit: Resiners whitepaper"
git branch -M main
git remote add origin https://github.com/[사용자명]/resiners-whitepaper.git
git push -u origin main
```

### 3단계: GitHub Pages 활성화

1. 저장소 페이지에서 **Settings** 탭 클릭
2. 왼쪽 메뉴에서 **Pages** 클릭
3. **Source** 섹션에서:
   - Branch: `main` 선택
   - Folder: `/ (root)` 선택
4. **Save** 클릭

### 4단계: 배포 확인

몇 분 후 다음 URL로 접속 가능:
```
https://[사용자명].github.io/resiners-whitepaper/
```

또는 `index.html`이 루트에 있으면:
```
https://[사용자명].github.io/resiners-whitepaper/index.html
```

## 🔗 메이크샵 연결 방법

1. 메이크샵 관리자 페이지 접속
2. 메인 페이지 편집 모드 진입
3. 버튼 위젯 추가
4. 버튼 텍스트 입력 (예: "화이트페이퍼 보기")
5. 링크에 GitHub Pages URL 입력:
   ```
   https://[사용자명].github.io/resiners-whitepaper/
   ```
6. 저장

## 📱 접근성

- ✅ 로그인 불필요 (Public 저장소)
- ✅ 모바일 반응형 지원
- ✅ 인터넷 연결만 있으면 누구나 접속 가능
- ✅ 24시간 접근 가능

## 🔄 업데이트 방법

파일을 수정한 후:

```bash
git add .
git commit -m "Update whitepaper"
git push
```

GitHub Pages는 자동으로 업데이트됩니다 (몇 분 소요).

## 📝 참고사항

- Chart.js와 Google Fonts는 CDN을 통해 로드됩니다 (인터넷 연결 필요)
- 모든 스타일은 `style.css`에 포함되어 있습니다
- 모바일과 데스크톱 모두에서 최적화되어 있습니다

## 📧 문의

문제가 발생하면 GitHub Issues를 통해 문의해주세요.
