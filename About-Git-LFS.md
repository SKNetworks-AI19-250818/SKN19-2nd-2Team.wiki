## 데이터 받는 방법 (Git LFS 설치 필수)

- 우리 프로젝트의 데이터(.csv 등 대용량 파일)는 Git LFS (Large File Storage) 로 관리됩니다.
- **가장 먼저 Git LFS를 설치한 뒤 저장소를 clone 해야 정상적으로 데이터를 확인할 수 있습니다.**

Git LFS 설치가 안 되어 있으면, 데이터 파일이 아래처럼 포인터 파일로만 보일 수 있습니다.
```
version https://git-lfs.github.com/spec/v1
oid sha256:xxxxxxxx
size 210123456
```

### 1. Git LFS 설치 (최초 1회)
```bash
# Windows (Git Bash)
git lfs install
```

### 2. 저장소 Clone
```bash
git clone https://github.com/SKNetworks-AI19-250818/SKN19-2nd-2Team.git
cd SKN19-2nd-2Team
```

### 3. LFS 파일 다운로드
``` bash
# 일반 clone 시 자동으로 내려오지만, 혹시 빠진 경우 실행
git lfs pull
```