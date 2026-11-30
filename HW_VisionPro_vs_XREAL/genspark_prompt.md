# Genspark AI 슬라이드 요청서: Apple Vision Pro vs XREAL Air 2 Pro 체험 비교

## 0. 작성 지시 (Genspark에게)

- 용도: 대학 수업 「인텔리전스 디바이스(DSPM40040)」 과제 발표. 12/1(화) 수업에서 발표하고 의견 공유.
- 과제 원문: "2가지 AR(MR) 글래스를 써본 뒤 각각의 장단점을 포함한 느낀점 그리고 개선점을 PPT로 작성"
- 발표 시간: 10분 이내. 슬라이드 13장 내외 (아래 구성 그대로).
- 언어: 한국어. 제품명, 부품명, 기술 용어(pancake, birdbath, eye tracking, LiDAR, IMU, 6DoF 등)는 영어 그대로.
- 톤: 직접 써본 학생의 체험 발표. 1인칭 체험 문장 + 수업에서 배운 원리로 이유를 설명하는 구조.
- 디자인: 흰 배경 또는 밝은 회색의 깔끔한 테크 스타일. Vision Pro는 은색/회색, XREAL은 검정/주황 계열 포인트 색으로 구분. 장마다 핵심 문장 1개 + bullet 3~4개, 글자는 적게.
- 비교 슬라이드는 표 또는 좌우 2단 레이아웃 사용.
- 수치는 이 문서의 "2. 사실 정보"에 있는 값만 사용하고, 없는 숫자나 사양은 만들지 말 것.
- 각 슬라이드에 발표자 노트(30~50초 분량 대본)를 함께 작성.
- 마지막에 참고자료 슬라이드 포함.

---

## 1. 슬라이드 구성

### Slide 1. 표지
- 제목: Vision Pro vs XREAL Air 2 Pro: 직접 써보고 비교한 MR/AR 글래스
- 부제: "센서 수 경쟁이 아니라 최적화 문제"
- 인텔리전스 디바이스 (DSPM40040) / 경희대학교 정보디스플레이학과 / [이름] [학번] / 2026.12.01

### Slide 2. 비교 대상 한눈에
- Apple Vision Pro: 고성능 MR 헤드셋. 카메라로 바깥을 찍어 화면에 다시 보여주는 video see-through 방식. 센서가 많고 머리 위에서 직접 연산.
- XREAL Air 2 Pro: 경량 AR 글래스. 실제 바깥이 렌즈를 통해 비쳐 보이는 optical see-through 방식. 스마트폰/PC에 USB-C로 연결해 쓰는 착용형 화면.
- 핵심 질문: "같은 '눈앞 디스플레이'인데 왜 이렇게 다른 모양이 됐을까?"

### Slide 3. 사양 비교표
"2. 사실 정보"의 표를 그대로 표로 정리. 항목: 형태, 무게, 전원, 디스플레이, 광학 방식, 센서, 연산 위치, 입력 방식.

### Slide 4. Vision Pro 체험 ① 공중에 3D 그림 그리기
- 체험: 손을 펜처럼 써서 공중에 3D 모양의 그림을 그릴 수 있었다.
- 원리: 6개의 world-facing tracking camera와 LiDAR, TrueDepth camera가 손의 위치와 깊이를 추적하고, IMU가 머리 움직임을 추적해 그림이 공간에 고정된 것처럼 보인다.
- 수업 연결: Sensor fusion(카메라 + depth + IMU), 6DoF 추적.

### Slide 5. Vision Pro 체험 ② 교실 안의 3D 공룡
- 체험: 교실 안에서 공룡을 3D로 볼 수 있었다. 공룡이 움직일 때 손을 가까이 대면 진짜 움직이는 것 같은 느낌을 받았다.
- 한계: 실제로는 촉감이 없어서 손을 대는 순간 "가상"이라는 것이 드러났다.
- 원리: LiDAR로 교실 공간의 깊이를 파악해 공룡을 바닥과 공간에 맞춰 배치. 양안 시차(binocular disparity)로 입체감 형성.
- 수업 연결: 시각 피드백은 충분하지만 촉각(haptic) 출력이 없다. Sense → Process → Decide → Act 중 Act가 시각/청각에만 머무름.

### Slide 6. Vision Pro 장점
- 손, 눈, 음성으로 조작해 컨트롤러 없이 직관적이다 (hand tracking, eye tracking).
- 공간을 인식해 가상 물체가 실제 교실에 있는 것처럼 보인다 (LiDAR, 다수 카메라).
- 고해상도 micro-OLED(총 2,300만 픽셀)와 pancake 광학으로 선명하고 몰입감이 높다.
- 센서 처리 전용 R1 칩으로 지연이 짧아(12ms photon-to-photon) 움직여도 어지러움이 적다.

### Slide 7. Vision Pro 단점
- 무겁다: 본체 약 600~800g (모델·밴드에 따라 다름), 여기에 배터리 353g이 별도.
- 배터리를 항상 케이블로 연결해 몸에 지니고 있어야 해서 불편하다. 사용 시간도 약 2~2.5시간.
- 촉감이 없어 가상 물체와의 상호작용이 "보는 것"에서 끝난다.
- 원인 분석: 센서가 많을수록 인식은 좋아지지만 전력과 연산이 늘어난다. 그 결과 배터리를 머리 밖으로 빼야 했고, 무게와 발열 부담이 커졌다. (강의: "High sensor count can improve perception but increases power and computation")

### Slide 8. XREAL Air 2 Pro 체험: 영상 시청
- 체험: 스마트폰에 연결해 영상을 재생하고 보는 용도로 사용했다.
- 그냥 안경처럼 가벼워서 착용 부담이 거의 없었다.
- 버튼으로 렌즈 밝기를 바꿔 "그냥 안경"처럼 볼지 "선글라스"처럼 어둡게 볼지 정할 수 있어서 좋았다.

### Slide 9. XREAL Air 2 Pro 장점
- 75g으로 일반 안경 수준의 무게. 자체 배터리가 없어 가볍다 (전원은 연결 기기에서 공급).
- Electrochromic dimming 3단계: 전압으로 렌즈 투과율을 바꿔 주변 밝기에 맞게 몰입감과 시야를 선택. (강의: tint / electrochromic dimming은 외부광 대비 개선 수단)
- Sony micro-OLED 1920×1080(한쪽 눈), 최대 120Hz로 영상 화질이 좋다.
- 스마트폰, 노트북, 게임기에 꽂기만 하면 되어 사용이 간단하다.

### Slide 10. XREAL Air 2 Pro 단점
- 빛 샘: 글래스와 눈 사이에 거리가 있어 옆과 아래로 주변 빛이 들어와 몰입감이 깨졌다.
  - 원리: optical see-through + birdbath 구조는 얼굴을 막지 않는 열린 형태라 외부광이 들어오고, 밝은 배경은 가상 영상의 대비(contrast)를 떨어뜨린다.
- 시력이 나쁜 사람은 잘 안 보이는 경우가 있었다.
  - 원리: 가상 영상이 고정된 거리의 초점면에 맺히기 때문에 근시인 사람은 그 초점면이 흐리게 보인다. 현재는 별도 도수 렌즈 프레임을 끼워야 한다.
- 카메라가 없어 손 인식이나 공간 인식이 안 된다. 영상 보는 "화면" 역할에 머문다 (IMU 기반 머리 회전 추적만 가능).

### Slide 11. 직접 비교: 무엇을 얻고 무엇을 포기했나
좌우 2단 또는 표로 정리:

| 항목 | Vision Pro | XREAL Air 2 Pro |
|---|---|---|
| 착용감 | 무겁고 배터리 케이블이 불편 | 안경처럼 가벼움 |
| 몰입감 | 외부 빛 차단, 높음 | 주변 빛이 새어 들어와 깨짐 |
| 상호작용 | 손, 눈, 음성으로 3D 그림·공룡 체험 | 영상 재생 위주, 상호작용 거의 없음 |
| 외부 시야 | 카메라 영상으로 보는 바깥 | 실제 바깥을 직접 봄, 밝기 조절 가능 |
| 시력 보정 | 별도 렌즈 삽입(ZEISS Optical Inserts) | 별도 도수 렌즈 프레임 필요 |
| 설계 방향 | 센서 많이 + 고성능 연산 | 최소 센서 + 연산은 연결 기기에 |

- 정리 문장: Vision Pro는 "인식 성능"을, XREAL은 "무게·배터리·편안함"을 우선했다.

### Slide 12. 개선점 제안
**Vision Pro**
- 무게와 배터리: 연산 일부를 iPhone/Mac 같은 연결 기기로 넘겨 머리 위의 전력과 무게를 줄이기. 배터리를 머리끈 뒤쪽에 넣어 무게 중심을 맞추고 케이블을 없애기.
- 촉감 부재: 손목 밴드나 장갑형 햅틱 기기와 연동해, 가상 물체에 손이 닿는 순간 진동으로 피드백 주기.

**XREAL Air 2 Pro**
- 빛 샘: 얼굴 윤곽에 맞는 탈착식 차광 가드(light shield) 기본 제공, 또는 렌즈 테두리 디자인 개선.
- 시력 문제: 도수 조절 다이얼이나 초점 거리를 바꾸는 varifocal 렌즈로 별도 렌즈 없이 시력 보정.
- 밝기 조절 자동화: ambient light sensor를 넣어 주변 밝기에 따라 dimming 단계를 자동 전환.

- 각 개선안에는 trade-off가 있다는 점을 함께 언급 (예: 센서·렌즈를 추가하면 XREAL도 무거워지고 전력이 늘어남).

### Slide 13. 결론 및 수업 토론 질문
- 결론: "좋은 MR/AR 기기는 센서 개수가 아니라 용도에 맞는 최적화로 결정된다."
- 느낀점: Vision Pro는 미래의 경험을 보여줬지만 오래 쓰기 어려웠고, XREAL은 오래 쓰기 편했지만 할 수 있는 것이 적었다. 두 장점이 만나는 지점이 다음 세대 기기의 목표라고 느꼈다.
- 토론 질문: "어떤 센싱 기능은 글래스에 남기고, 어떤 기능은 스마트폰 같은 연결 기기로 넘겨야 할까?"

### Slide 14. 참고자료
- 강의자료: 인텔리전스 디바이스 Lecture 10_1 NED, 13_2 Vision Pro and XREAL, 3_2 Sensor Fusion, 7_1 Motion and position sensors
- Apple, Apple Vision Pro Technical Specifications: https://www.apple.com/apple-vision-pro/specs/
- XREAL, XREAL Air 2 Pro 제품 페이지: https://us.shop.xreal.com/products/xreal-air-2-pro
- XREAL Developer Docs, XREAL Glasses: https://docs.xreal.com/2.4.1/XREALDevices/XREAL%20Glasses

---

## 2. 사실 정보 (이 값만 사용)

| 항목 | Apple Vision Pro | XREAL Air 2 Pro |
|---|---|---|
| 형태 | MR 헤드셋 (video see-through) | AR 글래스 (optical see-through) |
| 무게 | 본체 약 600~800g (모델·밴드 구성에 따라 다름) + 외장 배터리 353g | 약 75g |
| 전원 | 케이블로 연결하는 외장 배터리, 일반 사용 약 2~2.5시간 | 자체 배터리 없음, USB-C로 연결 기기에서 전원 공급 |
| 디스플레이 | Micro-OLED, 총 2,300만 픽셀, 최대 120Hz | Sony 0.55인치 Micro-OLED, 한쪽 눈 1920×1080, 최대 120Hz, FOV 46° |
| 광학 방식 | Pancake lens (편광으로 광로를 접어 두께 감소) | Birdbath (beam splitter + 곡면 거울) |
| 외부광 제어 | 외부 빛을 차단하고 카메라 영상으로 바깥을 보여줌 | Electrochromic dimming 3단계 (렌즈 투과율 전환) |
| 센서 | 메인 카메라 2, world-facing tracking 카메라 6, eye-tracking 카메라 4, TrueDepth 카메라, LiDAR, IMU 4, flicker 센서, ambient light 센서, 마이크 6 | 카메라 없음, IMU 기반 머리 회전 추적 (3DoF) |
| 연산 | 본체 내장 M 시리즈 칩 + 센서 전용 R1 칩 (12ms photon-to-photon latency) | 연결된 스마트폰/PC가 담당 |
| 입력 | 손, 눈, 음성 | 연결 기기에서 조작, 글래스의 버튼 |
| 시력 보정 | ZEISS Optical Inserts (별도 구매) | 도수 렌즈 프레임 동봉, 렌즈는 별도 제작 |

## 3. 수업 개념 요약 (설명에 활용)

- AR optical see-through: 실제 바깥 빛 + 가상 영상 빛을 combiner로 합침. 외부광이 밝으면 가상 영상 대비가 떨어짐.
- VR / video see-through: 외부 빛을 광학적으로 차단하고 디스플레이 영상만 보여줌. 몰입감이 높음.
- Pancake: 편광 소자와 half mirror로 빛을 여러 번 반사시켜 광로를 접음. 두께는 줄지만 광효율이 낮아 더 밝은 광원과 전력이 필요.
- Birdbath: beam splitter와 곡면 거울 구조. 화질이 좋고 만들기 쉽지만 전면부가 두껍고 외부 투과율이 낮은 편(약 15~25%).
- Electrochromic dimming: 전압으로 렌즈 색을 바꿔 외부광을 줄이는 대비 개선 수단.
- Vergence-accommodation: 고정 초점면 디스플레이에서는 두 눈이 모이는 거리와 수정체 초점 거리가 어긋날 수 있음. Varifocal은 초점 거리를 바꿔 이를 보완.
- Eye tracking + foveated rendering: 시선이 향하는 중심부만 고해상도로 그려 연산량 절약.
- IMU: 가속도계 + 자이로스코프. 회전 추적은 가능하지만 IMU만으로 정확한 위치(6DoF) 추적은 어려워 카메라·depth 센서와 sensor fusion이 필요.
- 강의 결론: 센서가 많으면 인식은 좋아지지만 전력과 연산이 늘어난다. 경량 글래스는 크기·편안함·배터리를 우선한다. 시스템 설계는 센서 개수 경쟁이 아니라 최적화 문제다.
