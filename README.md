# Real-ESRGAN (model service)

업스케일(Real-ESRGAN) 모델을 HTTP 서비스로 띄우는 폴더입니다.

- 기본 포트: `9001`
- 엔드포인트: `POST /upscale`
- backend는 이 서비스를 `REALESRGAN_URL`로 호출합니다.

`POST /upscale`는 폼 필드로 `face_enhance=true/false`를 받아 얼굴 보정(GFPGAN)을 선택적으로 적용합니다.

## 가중치 파일 위치

서비스는 아래 우선순위로 가중치를 찾습니다.

1) 환경변수 `REALESRGAN_WEIGHTS`에 지정된 경로
2) `./weights/{MODEL_NAME}.pth`
3) `./{MODEL_NAME}.pth`

기본 `MODEL_NAME`은 `RealESRGAN_x4plus`입니다.

## Conda 환경

GPU(CUDA 11.8) 환경:
```bash
conda env create -f ../envs/fridai-realesrgan-cu118.yml
conda activate fridai-realesrgan
```

CPU 환경:
```bash
conda env create -f ../envs/fridai-realesrgan-cpu.yml
conda activate fridai-realesrgan
```

## 실행

```bash
uvicorn realesrgan_service:app --host 0.0.0.0 --port 9001
```

## 환경변수

- `REALESRGAN_MODEL_NAME` : 기본 `RealESRGAN_x4plus`
- `REALESRGAN_OUTSCALE` : 기본 4
- `REALESRGAN_WEIGHTS` : Real-ESRGAN 가중치 파일 경로
- `GFPGAN_MODEL_PATH` : GFPGAN 가중치 경로(기본은 공식 릴리즈 URL)
