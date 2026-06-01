# GitHub Pages 배포 안내

이 폴더는 GitHub Pages에 바로 올릴 수 있는 정적 사이트 구조다.

## 포함 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | GitHub Pages 루트 주소에서 홈페이지로 이동 |
| `CodeError_Planning_Homepage.html` | 메인 홈페이지 |
| `CodeError_Item_Catalog_200.md` | 홈페이지 아이템 카드 데이터 원본 |
| `LineScore_Prototype.html` | 라인 점수 시스템 프로토타입 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 서빙하도록 설정 |

## GitHub에서 처음 배포하는 방법

1. GitHub에서 새 저장소를 만든다.
2. 이 폴더의 파일을 저장소에 업로드하거나 Git으로 push한다.
3. 저장소의 `Settings` -> `Pages`로 이동한다.
4. `Build and deployment`에서 `Deploy from a branch`를 선택한다.
5. Branch는 `main`, folder는 `/root`를 선택하고 저장한다.
6. 잠시 기다리면 `https://계정명.github.io/저장소명/` 주소가 생성된다.

## 로컬에서 Git으로 올리는 명령 예시

```powershell
git init
git branch -M main
git add .
git commit -m "Publish CODE ERROR planning homepage"
git remote add origin https://github.com/사용자명/저장소명.git
git push -u origin main
```

GitHub Pages를 켠 뒤에는 `CodeError_Item_Catalog_200.md`를 수정하고 push하면 홈페이지 아이템 카드도 함께 갱신된다.
