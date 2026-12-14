# AI Trainer

**스쿼트 사진 한 장으로 자세와 그 이유를 알려주는 Flask 서비스**

조동휘 · MediaPipe와 GPT-4o 비교 실험, 예시 사진과 프롬프트 개선, 웹 서비스 구현

[졸업논문](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf) · [평가 데이터](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Model_evaluation_result.xlsx) · [Flask 코드](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/web/app.py) · [실행 방법](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/SETUP.md)

## 예시 사진이 만든 F1 차이

스쿼트 사진 40장을 고정하고 질문 언어, 시스템 지시, 예시 사진을 하나씩 바꿨습니다. 세 조건 중 **이전 예시 사진을 다시 사용했을 때** 평균 F1이 0.8292에서 0.6964로 가장 크게 떨어졌습니다.

<a href="docs/assets/research/fig24.png">
<picture>
  <source media="(max-width: 700px)" srcset="docs/assets/research/study-380.png">
  <img src="docs/assets/research/study-916.png" width="916" alt="논문 그림 24. 최종 설정의 평균 F1 0.8292에서 이전 예시 사용 시 0.6964로 0.1328 하락. 한국어 질문은 0.7749, 시스템 지시 제거는 0.7830.">
</picture>
</a>

*논문 6쪽 그림 24 · 강조한 두 값은 최종 설정과 이전 예시의 평균 F1입니다.*

실험 코드　[최종 설정](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/experiments/gpt/experiment_05_improved_chatgpt.py) · [이전 예시](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/experiments/gpt/experiment_03_old_training_set_chatgpt.py) · [한국어 질문](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/experiments/gpt/experiment_02_korean_chatgpt.py) · [시스템 지시 제거](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/experiments/gpt/experiment_04_role_removed_chatgpt.py)

<details>
<summary>평가 방법과 실제 실행 기록 보기</summary>

자세 네 유형별로 10장을 묶어 GPT-4o에 보냈습니다. 질문을 한국어로 바꿨을 때 평균 F1은 0.7749, 시스템 지시를 제거했을 때는 0.7830이었습니다. 웹에서 한 장씩 분석할 때의 성능은 별도로 측정하지 않았습니다.

가동 범위가 부족한 사진 10장에 대한 응답입니다. 3번 사진은 이전 예시를 썼을 때 올바르게 분류했지만, 최종 설정에서는 올바른 자세(Right Form)로 잘못 판단했습니다.

**이전 예시** · [전체 출력](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Output_results_for_each_model/OldData_ChatGPT_결과.jpg)

![이전 예시를 사용했을 때 3번 사진의 응답은 Shallow Squat](docs/assets/research/OldData.png)

**최종 설정** · [전체 출력](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Output_results_for_each_model/Improved_ChatGPT_결과.jpg)

![최종 설정에서 3번 사진의 응답은 Right Form](docs/assets/research/Improved.png)

[한국어 질문 출력](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Output_results_for_each_model/Kor_ChatGPT_결과.jpg) · [시스템 지시 제거 출력](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Output_results_for_each_model/NoRole_ChatGPT_결과.jpg)

</details>

## 자세별로 달랐던 두 모델의 강점

예시 없이 GPT-4o에 질문했을 때 평균 F1은 0.50이었습니다. 예시를 추가하니 0.69로 올랐지만 MediaPipe의 0.73보다 낮았습니다. 예시 사진과 프롬프트를 조정한 뒤에는 **평균 F1이 0.83**으로 올라 웹 서비스에 GPT-4o를 적용했습니다.

| 평가 항목 | MediaPipe | 개선한 GPT-4o |
| :--- | ---: | ---: |
| 척추 정렬 문제 | 0.60 | **0.82** |
| 가동 범위 부족 | **1.00** | 0.70 |

*논문 그림 23 · 네 유형 중 두 유형의 F1을 발췌했습니다.*

<details>
<summary>모델별 세부 지표와 평가 방법</summary>

무릎 모임, 가동 범위 부족, 척추 정렬 문제, 올바른 자세를 각각 10장씩 평가했습니다. 아래 표는 논문에 실린 소수 둘째 자리 수치입니다. 실행 간 변동과 다른 촬영 환경에서의 성능은 확인하지 않았습니다.

| 방식 | P | R | F1 | Acc. |
| :--- | ---: | ---: | ---: | ---: |
| MediaPipe Pose | 0.75 | 0.75 | 0.73 | 0.88 |
| Plain GPT | 0.63 | 0.53 | 0.50 | 0.76 |
| Trained GPT | 0.71 | 0.70 | 0.69 | 0.85 |
| Improved GPT | 0.86 | 0.83 | 0.83 | 0.91 |

- 논문 그림 14·16·19·22의 평균값입니다. P는 정밀도, R은 재현율, Acc.는 유형별 이진 분류 정확도의 평균입니다.
- 논문에서 Trained는 요청에 예시를 넣는 few-shot prompting을 뜻합니다. 모델 가중치는 변경하지 않았습니다.
- [평가 코드](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/experiments/gpt/experiment_05_improved_chatgpt.py)는 유형별로 10장을 한 번에 전송합니다. 웹에서는 한 장씩 분석합니다.

</details>

## 웹에서 확인한 분석 결과

사용자가 사진 URL을 입력하면 Flask가 유형별 예시 5장씩 총 20장과 사용자 사진을 GPT-4o에 보냅니다. 아래 사진에는 허벅지가 바닥과 평행해질 만큼 내려가지 않아 가동 범위가 부족하다는 설명이 붙었습니다.

<a href="docs/assets/screenshots/결과화면.jpg"><img src="docs/assets/research/analysis.png" width="420" alt="실제 웹 화면. 허벅지가 바닥과 평행한 높이까지 내려가지 않아 가동 범위 부족으로 분류한 사례"></a>

[Flask 요청 처리](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/web/app.py) · [자세 분석](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/web/posture_analysis.py) · [식단 제안](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/web/diet_advice.py)

## 실행 및 연구 자료

[설치 및 실행 방법](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/SETUP.md) · [검증 범위](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/VALIDATION.md)

<details>
<summary>프로젝트 구조와 남은 과제</summary>

```text
web/                  Flask 서버, 분석 스크립트, 화면 템플릿
experiments/gpt/      GPT 설정별 실험
experiments/mediapipe/ 관절 좌표 기반 분석
data/                 기존 예시와 개선한 예시 이미지
docs/                 평가 기록, 논문, 발표 자료, 실행 안내
```

외부 API를 동기로 호출하며 매번 예시 사진을 함께 전송합니다. 응답 시간과 비용 측정, 타임아웃 처리, 이미지 URL 검증과 실패 안내가 남아 있습니다. 운동·식단 제안은 연구용이며 개인별 진단 정확도를 검증하지 않았습니다.

</details>

**초보를 위한 AI 피트니스 트레이너** · AI Trainer for Fitness Beginner<br>
경희대학교 컴퓨터공학과 · 공동 저자 조동휘, 성무진

[논문 PDF](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf) · [발표 자료](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pptx) · [평가 원본 Excel](https://github.com/ZANDHIFORCE/AITrainer/blob/96578fadabf6a7f11b7b7e37face0dd6f0dbac13/docs/evaluation/Model_evaluation_result.xlsx) · [GitHub 저장소](https://github.com/ZANDHIFORCE/AITrainer)
