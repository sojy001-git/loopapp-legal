# loopapp-legal (public)

LoopApp 법적 문서만 공개하는 **별도 public 저장소**용 파일입니다.  
앱 소스(`LoopApp`)는 private, 이 폴더 내용만 GitHub Pages에 올립니다.

## 공개 URL (Pages 활성화 후)

| 문서 | URL |
|------|-----|
| 목록 | https://sojy001-git.github.io/loopapp-legal/ |
| 개인정보 처리방침 | https://sojy001-git.github.io/loopapp-legal/privacy.html |
| 이용약관 | https://sojy001-git.github.io/loopapp-legal/terms.html |

## 최초 설정 (한 번만)

### 1. GitHub에 public 레포 만들기

1. https://github.com/new
2. Repository name: **`loopapp-legal`**
3. **Public** 선택
4. README / .gitignore / license **추가 안 함** (빈 레포)
5. Create repository

### 2. 이 폴더 내용 push

PowerShell (LoopApp 프로젝트 루트에서):

```powershell
cd legal-site
git init
git add .
git commit -m "Initial legal pages"
git branch -M main
git remote add origin https://github.com/sojy001-git/loopapp-legal.git
git push -u origin main
```

### 3. GitHub Pages 켜기

1. https://github.com/sojy001-git/loopapp-legal/settings/pages
2. Source: **Deploy from a branch**
3. Branch: **main**, Folder: **/ (root)**
4. Save → 1~3분 후 위 URL 확인

## 문서 수정 후 재배포

`legal-site/` 안 HTML을 수정한 뒤:

```powershell
cd legal-site
git add .
git commit -m "Update legal copy"
git push
```

URL이 같으면 **앱 재빌드는 필요 없습니다.**

## 앱 연동

`LoopApp/eas.json` production:

```
EXPO_PUBLIC_PRIVACY_POLICY_URL=https://sojy001-git.github.io/loopapp-legal/privacy.html
EXPO_PUBLIC_TERMS_OF_SERVICE_URL=https://sojy001-git.github.io/loopapp-legal/terms.html
```
