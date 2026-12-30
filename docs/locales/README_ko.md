# CoreImage

**GalapagOS의 사진 효과, 그림 파일, 빠른 계산입니다.**

[English](../../README.md) · **한국어**

> CoreImage는 독립 구현인 GalapagOS의 한 부분입니다. Apple Inc.와 제휴하거나 Apple의 승인이나 후원을
> 받지 않았습니다. [상표](#상표)를 보십시오.

## 무엇인가

PNG와 JPEG 같은 그림 파일을 읽고 쓰는 일, 필터로 그림을 바꾸는 일, 그리고 둘 다에 필요한 긴 숫자 줄의
계산입니다. 이 레포는 그 일을 하는 프레임워크 셋을 맡습니다.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS)는 부분들을 합치고 저마다의 판을 고정하는
레포입니다.

## 상태

아직 쓴 것이 없습니다. AppKit이 그림을 ImageIO로 읽으므로 ImageIO를 AppKit과 함께 먼저 씁니다. 나머지 둘은 앱이 요구할 때 씁니다.

## 담는 것

| 부분 | 하는 일 |
|---|---|
| ImageIO | 그림 파일을 읽고 씁니다 |
| CoreImage | 필터와, 필터 여럿을 잇는 일입니다 |
| Accelerate | 벡터, 행렬, 그림의 계산입니다 |

## 시작하는 곳

| 부분 | 소스 |
|---|---|
| ImageIO, CoreImage | 여기서 새로 씁니다. [WinObjC](https://github.com/microsoft/WinObjC)(MIT)에 둘의 일부가 있어 먼저 봅니다 |
| Accelerate | 행렬은 [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)(BSD)를 쓰고, 나머지는 여기서 씁니다 |

## 경계

- **셋 다 AppKit과 UIKit을 모릅니다.** 그 아래에 있으므로 둘 다 쓸 수 있습니다.
- **CoreImage의 클래스는 여기에만 있습니다.** AppKit 레포가 fork한 원본에는 QuartzCore 안에 몇 개가 있지만, 원본도 그것을 짓지 않습니다.
- **PDFKit은 AppKit 레포에 있습니다.** PDFKit이 보이는 것이 AppKit의 뷰이기 때문입니다.
- **Accelerate는 바탕 말고는 아무것도 쓰지 않습니다.**

## 기여

일은 `develop` 브랜치에서 하고, `main` 은 PR로 받습니다. PR은 `develop` 에 열어 주십시오. commit 하나에
변경 하나를 담고, 동작이 바뀌면 시험을 함께 넣습니다.

## 라이선스

여기서 쓴 것은 [Apache-2.0](../../LICENSE)입니다. OpenBLAS는 자기 라이선스를 지킵니다.

## 상표

Apple과 macOS는 미국과 그 밖의 나라에 등록된 Apple Inc.의 상표입니다.
여기서는 CoreImage가 무엇과 호환되는지 말하는 데만 씁니다.
