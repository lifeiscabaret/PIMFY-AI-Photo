# 📸 PIMFY Photo (핌피포토)
> **유기견의 개성과 맥락을 시각화하는 AI 프로필 생성 서비스**

> ⚠️ **배포 상태**: 비용 효율 판단에 따라 GPU 서버(NCP V100)를 반납하여 **라이브 데모는 운영하지 않습니다.**
> (기존 배포 주소: `http://223.130.146.245:3000` — 현재 접속 불가) 아래 [시작하기](#-시작하기-getting-started) 가이드로 로컬 실행할 수 있습니다.
>
> 📌 **본 README는 GPU 서버에서 실제 구축·운영했던 풀 파이프라인(SDXL 배경 생성 포함)을 기준으로 기술합니다.** 서버 반납 이후 공개 저장소는 GPU 없이도 구동되도록, **SDXL 배경 생성 → PIL 절차적 배경**으로 대체된 경량 데모 상태입니다. 데모에서 비활성인 모듈은 아래에 `⛔ 데모 비활성`으로 표기했습니다.

<p align="center">
  <img src="images/pimfyvirus.png" width="45%" alt="PIMFY Virus Data" />
  <img src="images/pimfy_profile.jpg" width="45%" alt="PIMFY AI Profile" />
</p>
<p align="center">
  <i>(왼쪽: 원본 유기동물 공고 데이터 / 오른쪽: AI를 통해 생성된 맞춤형 프로필)</i>
</p>

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![NCP](https://img.shields.io/badge/NAVER%20Cloud-03C75A?style=for-the-badge&logo=naver&logoColor=white)

---

## 📝 프로젝트 개요 (Overview)

보호소 직원은 동물 돌봄에 집중해야 하는데 입양 홍보 사진 제작까지 직접 해야 한다.
저품질 이미지는 입양률 저하로 이어지고, AI가 보편화된 시대에도 이 영역엔 아무것도 적용되지 않았다.

**PIMFY Photo**는 사진 한 장을 입력하면 배경 제거 → 업스케일 → 배경 합성 → AI 스토리 생성 → 프로필 카드 완성까지 단일 파이프라인으로 자동 처리한다.

- **개발 기간**: 2025.10 ~ 2026.01 | 고도화 진행 중
- **배포 환경**: NCP GPU 서버 (V100) · Docker
- **핵심 가치**: AI 기술이 닿지 않는 영역에 직접 적용 · 정량적 성능 최적화 · 사회적 임팩트 정량화

---

## 🏆 핵심 성과 (Key Achievements)

| 지표 | Before | After | 개선 내용 |
|------|--------|-------|----------|
| AI 추론 시간 | 360초 (약 6분) | 30초 내외 | GPT-4o-mini API 전환 · SDXL Docker 컨테이너 분리 · `startup` 전역 로딩 · FP16 적용 |
| GPU 메모리 점유 | FP32 기준 | FP16(`torch.float16`) · 캐시 정리(`torch.cuda.empty_cache`) 적용 | GPU 메모리 사용량 절감 |
| 이미지 선별 | — | OpenCV + rembg 마스크·구도 점수 기반 자동 선별 | 정량 점수 기반 자동화 |
| 모바일 저장 UX Depth | 4단계 | 2단계 | Web Share API 도입 |

---

## 🚀 핵심 서비스 (Core Service)

### 🧡 1. 핌피바이러스 프로필
핌피바이러스 DB의 실시간 공고 데이터와 연동하여, 유기동물의 기본 정보를 구조화된 프로필 카드로 자동 변환한다.
(`GET /api/dogs/search` → `POST /api/v1/generate-real-profile`)

### 🏠 2. 입양·임보 프로필
유기견의 성격과 특징을 AI가 분석하여, 차가운 보호소 배경 대신 SDXL로 생성한 파스텔톤 배경에 합성한다.
(`POST /api/v1/generate-adoption-profile`)

### 📸 3. 스튜디오 프로필
Real-ESRGAN 기반 4배 업스케일링으로 전문 스튜디오 수준의 고품질 프로필을 제공한다.
(`POST /api/v1/generate-studio-profile`)

> 📱 **멍생네컷**: 업로드한 사진으로 네컷 사진 형태의 프로필도 구성할 수 있습니다.
> HEIC(아이폰) 이미지는 프론트엔드(`heic2any`)·백엔드(`pillow-heif`) 양쪽에서 자동 처리됩니다.

---

## 🏗 시스템 아키텍처 (System Architecture)

AI 파이프라인은 메모리 부하 분산을 위해 **메인 API 서버**와 **SDXL 배경 생성 서버**를 별도 컨테이너로 분리한 마이크로서비스 구조로 설계했다.

```
이미지 입력
    │
    ▼
[자동 선별] OpenCV + rembg — 마스크 면적 · 중앙 근접도 · 해상도/비율 점수 기반 최적 이미지 선택
    │
    ▼
[Real-ESRGAN] 4배 업스케일링 (x4plus)
    │
    ▼
[rembg] 배경 제거 (isnet-general-use) — 스튜디오 프로필
    │
    ▼
[SDXL] 랜덤 파스텔톤 배경 생성 (별도 GPU 서비스, :8001)      ⛔ 데모: PIL 절차적 배경으로 대체
    │
    ▼
[GPT-4o-mini] 공공데이터 기반 감성 스토리 생성 + 텍스트 오버레이
    │
    ▼
프로필 카드 출력 (Pillow 합성 · UUID 저장) + Web Share API 공유
```

---

## 🏗 인프라 협업 (Infrastructure)

경기도 AI 고성능 컴퓨팅 지원사업 선정 프로젝트로, 메가존클라우드 담당자의 초기 서버 구성 지원을 받아 NCP GPU(V100) 인프라를 구축·운영했습니다.

---

## ⚙️ 기술 스택 (Tech Stack)

| 분류 | 기술 |
|------|------|
| AI 모델 | Real-ESRGAN · rembg · GPT-4o-mini · SDXL `⛔ 데모 비활성` |
| 전처리 | OpenCV |
| 최적화 | FP16(`torch.float16`) · `@app.on_event("startup")` 전역 로딩 · `torch.cuda.empty_cache` |
| Backend | FastAPI · PyTorch · Python |
| Frontend | Next.js 15 (App Router) · React 19 · TypeScript · TailwindCSS |
| DB | MySQL (`databases` + `aiomysql`) |
| 인프라 | NCP GPU 서버 (V100) · Docker · Cafe24 |

---

## 🔥 핵심 트러블슈팅 (Troubleshooting)

### 1️⃣ SDXL 추론 지연 개선 — 약 6분 → 30초 내외 *(GPU 운영 당시)*

**문제**: 이미지 1장당 처리 시간이 약 360초(6분)에 달해 실시간 서비스가 어려운 병목이었다.

**원인**:
- 단일 GPU 서버에서 로컬 LLM(KoAlpaca 5.8B)과 이미지 모델을 함께 구동
- 요청마다 모델을 다시 로드하는 Cold Start 구조로 장당 약 6분 소요
- FP32 가중치의 과도한 GPU 메모리 점유

**해결**:
- **GPT-4o-mini API 전환**: 로컬 LLM을 API로 분리해 GPU 부하 제거
- **SDXL 별도 Docker 컨테이너 분리**: 메인 API 서버(:8000)와 배경 생성 서비스(:8001)로 분리
- **`@app.on_event("startup")` 전역 로딩**: 서버 구동 시 모델을 메모리에 1회 상주시켜 재사용
- **FP16(`torch.float16`) · 캐시 정리(`torch.cuda.empty_cache`) 적용**: 가중치 경량화와 추론 후 캐시 정리로 GPU 메모리 사용량 절감

**결과**: 360초 → **30초 내외**로 단축. 실질적인 서비스 운영 가능 상태 확보.

---

### 2️⃣ 공고 사진 자동 선별 — OpenCV + rembg 마스크·구도 점수

**문제**: 공고마다 대표 사진과 추가 사진이 여러 장 있어, 프로필 카드에 쓸 사진을 선별할 정량 기준이 필요했다.

**해결**:
- **rembg 마스크 (`isnet-general-use`)**: 후보 사진마다 배경을 제거해 피사체 마스크를 추출 (`select_best_image`)
- **OpenCV 마스크·구도 점수**: `cv2.findNonZero` · `cv2.boundingRect`로 마스크 면적 비율과 중앙 근접도 점수를 계산
- **해상도·비율 보정**: 저해상도(<400px) · 가로로 긴(>2배) · 세로로 긴(>2.2배) 사진에 패널티, 고해상도(>800px) · 정사각형에 가까운 사진에 보너스
- **최종 점수 1위 자동 선택**: 후보 중 점수가 가장 높은 사진을 프로필 생성에 사용

**결과**: 별도 비용 없이 후보 사진에서 정량 점수 기반으로 최적 사진을 자동 선별.

---

### 3️⃣ 모바일 저장 UX 개선 — Web Share API

**문제**: 모바일 브라우저 보안 정책으로 이미지 다운로드 시 갤러리가 아닌 '파일 앱'으로 저장. 사용자 저장 Depth 4단계.

**해결**: Web Share API 도입으로 시스템 공유 시트 호출 → 갤러리 직접 저장. Depth **4단계 → 2단계** 축소.

---

### 4️⃣ DB 타입 불일치 및 Mixed Content 이미지 렌더링 실패

**문제**: 특정 DB 환경에서 문자열이 `bytes` 타입으로 반환되어 서버 에러 발생. HTTP 이미지 URL이 HTTPS 환경에서 Mixed Content로 렌더링 실패.

**해결**:
- `safe_dec()` 유틸리티 함수로 모든 DB 반환값 타입 검증 처리
- 이미지 데이터를 **Base64**로 인코딩하여 전송, Mixed Content 이슈 완전 차단

---

## 📂 프로젝트 구조 (Project Structure)

```
PIMFY-AI-Photo/
├── backend/
│   ├── main.py                 # 메인 API 서버 (프로필 생성, 공고 검색, AI 파이프라인)
│   ├── sdxl_server.py          # 배경 생성 마이크로서비스 (:8001) — 데모는 PIL 절차적 배경
│   ├── Dockerfile              # 메인 API 이미지 (pytorch 2.1.0 · CUDA 12.1 베이스)
│   ├── Dockerfile.sdxl         # SDXL 서비스 이미지
│   ├── requirements.txt        # 메인 API 의존성
│   └── requirements.sdxl.txt   # SDXL 서비스 의존성
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── profile/        # 프로필 생성 플로우 (Select/Ready/Adoption/General/Studio Step)
│   │   │   ├── mungsaeng/      # 멍생네컷 플로우 (Ready/Upload/Size Step)
│   │   │   ├── result/         # 결과 페이지
│   │   │   └── page.tsx        # 시작 페이지
│   │   ├── api/profileApi.ts   # 백엔드 API 호출 레이어
│   │   └── components/ui/      # 공용 UI (LoadingSpinner, Icons)
│   └── package.json
├── fonts/                      # 프로필 합성용 한글 폰트 (NanumGothic, Kyobo)
└── images/                     # README용 이미지 리소스
```

---

## 🛠 시작하기 (Getting Started)

> **사전 요구사항**: NVIDIA GPU + CUDA 12.1 환경 (AI 추론), Python 3.10+, Node.js 18+, MySQL

### 1. 저장소 복제
```bash
git clone https://github.com/lifeiscabaret/PIMFY-AI-Photo.git
cd PIMFY-AI-Photo
```

### 2. 백엔드 실행 (Backend)

`backend/.env` 파일을 생성하고 환경 변수를 설정합니다.

```env
DATABASE_URL=mysql+pymysql://user:password@host:3306/dbname
OPENAI_API_KEY=sk-...
IMAGE_BASE_PATH=/inday_fileinfo/img
SITE_BASE_URL=https://www.pimfyvirus.com
CURRENT_SERVER_URL=http://localhost:8000
```

**(A) 로컬 실행**
```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# SDXL 배경 생성 서비스 (별도 터미널, :8001)
uvicorn sdxl_server:app --host 0.0.0.0 --port 8001

# 메인 API 서버 (:8000)
uvicorn main:app --host 0.0.0.0 --port 8000
```

**(B) Docker 실행**
```bash
# 루트의 docker-compose로 메인 API + SDXL 서비스 동시 실행
docker compose up --build
```
> 메인 서버는 `sdxl-service:8001`로 SDXL 서비스를 호출하므로, 두 컨테이너를 동일 네트워크에서 실행하세요.

### 3. 프론트엔드 실행 (Frontend)

`frontend/.env.local` 파일에 백엔드 주소를 설정합니다.

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```bash
cd frontend
npm install
npm run dev
```

브라우저에서 `http://localhost:3000` 으로 접속합니다.

---

## 🌱 향후 계획 (Roadmap)

- [ ] 핌피 웹 AI 서비스 런칭 준비
- [ ] SDXL 배경 생성 디자이너 협업 예정
- [ ] 모델 튜닝
