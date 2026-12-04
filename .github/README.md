# ComfyUI RDNA4 (RX 9000) 최적화 포터블

Radeon RX 9060 XT / 9070 / 9070 XT(gfx1200·gfx1201) 전용으로 손본 ComfyUI 윈도우 포터블입니다.
압축을 풀고 `run_ckattention.bat`을 실행하면 바로 씁니다. 따로 설치할 것은 없습니다.

## 공식 AMD 포터블과 비교 (RX 9070 XT, 같은 모델·같은 워크플로)

| 워크플로 (공식 템플릿) | 공식 포터블 | 이 포터블 | 배속 |
|---|---|---|---|
| SDXL 1024², 25스텝 | 7.3초 | 6.2초 | 1.17배 |
| Anima 1024², 30스텝 | 17.3초 | 10.1초 | **1.71배** |
| MOSS INT8 1024², 25스텝 | 20.8초 | 14.2초 | **1.46배** |
| MiniMax H3 INT8 864×480, 124프레임, 20스텝 | 241.8초 | 110.0초 | **2.20배** |

- 공식: ComfyUI v0.47.0 `ComfyUI_windows_portable_amd.7z`(PyTorch 2.9.1 + ROCm 7.2.1), 기본 `run_amd_gpu.bat`
- 이 포터블: 같은 ComfyUI v0.47.0 + 로컬 패치, `run_ckattention.bat`
- 모델 로드와 텍스트 인코딩이 끝난 뒤 다시 생성할 때 걸린 시간(warm 실행의 중앙값)입니다. 같은 시드로 만든 결과물은 거의 같습니다.
- 처음 실행할 때는 MIOpen이 VAE 커널을 찾느라 해상도마다 한 번씩 더 걸립니다. 그다음부터는 캐시를 씁니다.
- 측정 환경: Ryzen 7 9800X3D, RAM 96 GB, 그래픽 드라이버 32.0.32029.2010

## 무엇이 다른가

- **최신 ROCm 스택**: PyTorch 2.16 + ROCm 10.3 나이틀리. FlashAttention 2.8.4와 SageAttention 2.2.0을 gfx12용으로 빌드해서 넣었습니다.
- **comfy-kitchen HIP 커널 튜닝**: RDNA4 WMMA에 맞춘 INT8/FP8 GEMM 타일, INT8·Sol 어텐션, ConvRot 양자화, AdaLN/RMSNorm/RoPE 융합 커널.
- **ComfyUI 패치**
  - Anima, Krea2, MiniMax H3의 정규화·RoPE 경로를 kitchen 융합 커널로 바꿈
  - VAE 디코드/인코드를 AMD에서 MIOpen으로 돌림
  - 동적 VRAM: 샘플링이나 VAE 전에 안 쓰는 모델을 먼저 내림. Windows VRAM 한도를 넘겨 갑자기 느려지는 것을 막으려고 `--reserve-vram 3`을 씁니다.

## 주의

- RX 9000 시리즈만 지원합니다(RX 7000 이하 및 NVIDIA 미지원).
- 모델 파일은 들어 있지 않습니다.
- 자세한 사용법과 업데이트 방법은 압축본 안의 `README_VERY_IMPORTANT.txt`를 보세요.

## 이 브랜치

- `rdna4` 브랜치 = upstream `master` + RDNA4 로컬 패치(`local:` 커밋). 패치 목록은 커밋 기록에서 볼 수 있습니다.
- comfy-kitchen 패치: https://github.com/qweqweewqe7-create/comfy-kitchen/tree/rdna4
- ComfyUI 원래 README는 [README.md](../README.md)에 그대로 있습니다.

ComfyUI는 GPL-3.0, comfy-kitchen은 Apache-2.0을 따릅니다.
