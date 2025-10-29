# 오토인코더를 사용한 용강 제조 공정 실시간 이상 탐지 시스템

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.9+-red.svg)](https://pytorch.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.0+-green.svg)](https://opencv.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.68+-teal.svg)](https://fastapi.tiangolo.com)

## 🎯 프로젝트 개요

**오토인코더를 사용한 제조 공정의 실시간 위험감지 시스템**으로, 멀티모달 AI 기술을 활용하여 IP 카메라 영상 데이터를 실시간으로 분석하고 이상 상황을 자동으로 탐지합니다.

### 주요 기능
- 🔴 **실시간 이상 탐지**: Autoencoder 모델을 사용한 용강 상태 모니터링
- 📹 **멀티 카메라 지원**: 1호기, 3호기, 4호기 동시 모니터링
- 🌐 **RTSP 스트리밍**: IP 카메라로부터 실시간 영상 수신
- 📊 **데이터 파이프라인**: 영상 데이터의 자동 수집, 처리, 저장
- 🔄 **자동 재연결**: 네트워크 오류 시 자동 복구
- 📡 **실시간 API**: FastAPI를 통한 외부 시스템 연동

## 🚀 빠른 시작

### 1. 저장소 클론
```bash
git clone https://github.com/0jun1204/melting-furnace-anomaly-detection.git
cd melting-furnace-anomaly-detection
```

### 2. 의존성 설치
```bash
pip install torch torchvision
pip install opencv-python
pip install fastapi uvicorn
pip install numpy pillow
```

### 3. 설정 변경
`rt_detect.py` 파일에서 실제 카메라 정보로 변경:
```python
STREAMS = [
    {
        "url": "rtsp://your_username:your_password@your_camera_ip:554/stream_path",
        "roi": (1650, 875, 2200, 1200),
        "tag": "1호기",
        "num": 1,
        "model_path": "1hogi_autoencoder_model.pth",
        "threshold": 0.03,
        "enabled": True,  # 실제 카메라 연결 시 활성화
    },
    # ... 다른 호기들
]
```

### 4. 실행
```bash
python rt_detect.py
```

## 📁 프로젝트 구조

```
melting-furnace-anomaly-detection/
├── 📄 README.md                    # 이 파일
├── 📄 사용설명서.md                # 상세 사용 설명서
├── 📄 pipe.md                      # 데이터 파이프라인 기술 문서
├── 🐍 process.py                   # 핵심 이상 탐지 클래스
├── 🐍 rt_detect.py                 # 실시간 RTSP 처리 및 FastAPI 서버
├── 🤖 1hogi_autoencoder_model.pth  # 1호기 AI 모델 (별도 다운로드 필요)
├── 🤖 3hogi_autoencoder_model.pth  # 3호기 AI 모델 (별도 다운로드 필요)
├── 🤖 4hogi_autoencoder_model.pth  # 4호기 AI 모델 (별도 다운로드 필요)
└── 📁 rt_output/                   # 출력 파일 저장 폴더
    ├── 📁 1hogi/                   # 1호기 출력 파일
    ├── 📁 3hogi/                   # 3호기 출력 파일
    ├── 📁 4hogi/                   # 4호기 출력 파일
    └── 📄 rtsp_realtime.ndjson     # 실시간 로그 (모든 호기 공유)
```

## 🔧 주요 컴포넌트

### `process.py` - 이상 탐지 엔진
- **RealTimeAnomalyDetector 클래스**: 핵심 이상 탐지 로직
- **ConvAutoencoder 모델**: 딥러닝 모델 정의
- **영상 전처리**: ROI 추출, 리사이징, 정규화
- **AI 모델 추론**: 이상 판정 및 시각화

### `rt_detect.py` - 실시간 처리 시스템
- **RTSP 스트림 처리**: 멀티 카메라 동시 처리
- **FastAPI 서버**: 실시간 데이터 스트리밍
- **멀티스레딩**: 각 호기별 독립 처리
- **자동 재연결**: 네트워크 오류 복구

## 📊 출력 데이터

### 실시간 로그 (NDJSON)
```json
{"ts":"2025-01-24T13:32:10.263","num":0,"anl":0}
{"ts":"2025-01-24T13:32:10.500","num":2,"anl":1}
```

### 필드 설명
- `ts`: 타임스탬프 (ISO 8601)
- `num`: 호기 번호 (0=1호기, 2=3호기, 3=4호기)
- `anl`: 이상 여부 (0=정상, 1=이상)

## 🌐 API 사용법

### 실시간 스트림
```http
GET http://localhost:8001/stream
Content-Type: application/x-ndjson
```

### API 문서
```http
GET http://localhost:8001/docs
```

## ⚙️ 시스템 요구사항

### 하드웨어
- **CPU**: Intel i5 이상 또는 동등한 성능
- **RAM**: 최소 8GB (권장 16GB)
- **GPU**: NVIDIA GPU (CUDA 지원) 권장
- **네트워크**: 안정적인 인터넷 연결

### 소프트웨어
- **Python**: 3.8 이상
- **운영체제**: Windows 10/11, Linux, macOS
- **OpenCV**: 영상 처리용
- **PyTorch**: AI 모델 실행용
- **FastAPI**: 웹 API 서버용

## 🔒 보안 고려사항

- **RTSP 인증 정보 보호**: 실제 카메라 인증 정보를 코드에 직접 포함하지 마세요
- **환경 변수 사용**: 민감한 정보는 환경 변수나 별도 설정 파일로 관리
- **방화벽 설정**: 필요한 포트만 열고 접근 제한
- **HTTPS 사용**: 프로덕션 환경에서는 HTTPS 사용 권장

## 📚 문서

- [상세 사용설명서](사용설명서.md) - 시스템 사용법 및 설정 가이드
- [데이터 파이프라인 기술 문서](pipe.md) - 기술적 구현 상세 설명

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 `LICENSE` 파일을 참조하세요.

## 📞 문의
남영준 : 010-9059-4613
프로젝트에 대한 문의사항이 있으시면 이슈를 생성해 주세요.

---

**🎯 이 시스템을 통해 오토인코더를 사용한 실시간 용강 제조 공정의 안전성을 실시간으로 모니터링하고 이상 상황을 신속하게 감지할 수 있습니다.**
