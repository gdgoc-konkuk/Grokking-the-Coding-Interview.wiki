# 기여 가이드 (Contribution Guide)

## 기여하는 방법 (How to Contribute)
우리 저장소에 기여하는 것을 환영합니다! 아래 단계를 따라 솔루션을 추가하세요.

### 1. 저장소 포크 및 클론 (Fork and Clone the Repository)
이 저장소를 포크하고 로컬 환경에 클론합니다.

```sh
git clone https://github.com/YOUR_USERNAME/gdsc-konkuk/Grokking-the-Coding-Interview.git
cd Grokking-the-Coding-Interview
```

### 2. 솔루션 작성 (Create Your Solution)
알고리즘 또는 시스템 디자인 문제를 해결한 후, 적절한 디렉토리에 솔루션을 추가하세요.
- 문제명을 디렉토리 이름으로 사용합니다.
- 자신의 GitHub 사용자명을 파일 이름으로 사용하며, 적절한 확장자를 붙입니다.

**예시:**
```
find-shortest-path/├── ekgns33.java
binary-search/├── ekgns33.py
```

### 3. 새로운 브랜치 생성 (Create a New Branch)
변경 사항을 적용하기 전에 새 브랜치를 생성합니다.

```sh
git checkout -b feature/your-solution
```

### 4. 변경 사항 커밋 (Commit Your Changes)
의미 있는 커밋 메시지와 함께 변경 사항을 커밋합니다.

```sh
git add .
git commit -m "Add solution for find-shortest-path"
```

### 5. 푸시 및 PR 생성 (Push and Create a Pull Request)
브랜치를 푸시하고 `main` 브랜치로 풀 리퀘스트(PR)를 생성합니다.

```sh
git push origin feature/your-solution
```

그 후 GitHub에서 `main` 브랜치로 병합 요청(PR)을 생성하세요.

### 6. 코드 리뷰 과정 (Review Process)
- PR은 병합 전에 리뷰됩니다.
- 코드가 베스트 프랙티스를 따르고 충분한 문서화가 되었는지 확인하세요.
- 요청이 있을 경우 필요한 변경을 반영하고 PR을 업데이트하세요.

### 7. `main` 브랜치로 병합 (Merge into Main)
PR이 승인되면 `main` 브랜치로 병합됩니다.

---

기여해 주셔서 감사합니다! 🚀

