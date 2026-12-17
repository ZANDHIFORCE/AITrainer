# AI Trainer

**스쿼트 사진 한 장으로 자세를 분류하고 판단 근거를 설명하는 Flask 서비스**

![Python](https://img.shields.io/badge/Language-Python-2563EB?style=flat-square)
![Flask](https://img.shields.io/badge/Backend-Flask-2563EB?style=flat-square)
![GPT-4o](https://img.shields.io/badge/Vision-GPT--4o-2563EB?style=flat-square)

**조동휘 담당**　Flask 요청 처리와 결과 화면 구현 · MediaPipe와 GPT-4o 비교 실험

## 스쿼트 자세 분석

<p><a href="docs/assets/fieldwork/walkthrough.png"><picture><source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="docs/assets/fieldwork/walkthrough-dark-mobile.png"><source media="(prefers-color-scheme: dark)" srcset="docs/assets/fieldwork/walkthrough-dark.png"><source media="(max-width: 700px)" srcset="docs/assets/fieldwork/walkthrough-mobile.png"><img src="docs/assets/fieldwork/walkthrough.png" width="916" alt="자세 교정 메뉴와 사진 URL 입력 화면, 가동 범위 부족 판정과 영문 응답 요약. 논문 그림 27–29."></picture></a></p>

경희대학교 졸업 프로젝트 · 2024.09 – 2025.02<br>[Flask 라우트](https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/app.py) · [실행 안내](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/SETUP.md) · [논문 PDF](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf)

## Flask 요청 처리

Flask가 `posture_analysis.py`를 실행해 예시 20장과 사용자 사진 1장을 GPT-4o에 전달합니다. 스크립트의 표준 출력에서 판정과 근거를 읽어 결과 화면에 표시합니다.

<p><a href="https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/app.py"><picture><source media="(max-width: 700px)" srcset="docs/assets/readme/routes-mobile.png"><img src="docs/assets/readme/routes.png" width="916" alt="Flask에서 자세 분석은 GPT-4o, 운동 강도는 로컬 계산, 식단 제안은 GPT-4o-mini로 처리합니다."></picture></a></p>

[자세 요청 처리](web/app.py#L32-L48) · [예시 사진 구성](web/posture_analysis.py#L28-L50) · [강도 계산](web/app.py#L51-L77) · [식단 요청 처리](web/app.py#L79-L98) · [식단 생성](web/diet_advice.py)

<details>
<summary><strong>운동 강도와 식단 추천</strong> · 입력과 결과 보기</summary>

운동 강도는 서버에서 계산하고, 식단은 골격근량과 식재료를 바탕으로 GPT-4o-mini가 제안합니다.

<p><a href="docs/assets/fieldwork/functions.png"><picture><source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="docs/assets/fieldwork/functions-dark-mobile.png"><source media="(prefers-color-scheme: dark)" srcset="docs/assets/fieldwork/functions-dark.png"><source media="(max-width: 700px)" srcset="docs/assets/fieldwork/functions-mobile.png"><img src="docs/assets/fieldwork/functions.png" width="916" alt="논문 그림 32–35. 강도 입력과 112.50 kg 계산 결과, 식단 입력과 생성된 식단 응답"></picture></a></p>

*중량과 식단은 당시 실행 예시입니다.*

</details>

## 자세 분류 방식 비교

동일한 사진 40장으로 네 가지 분류 방식을 비교했습니다.

<p><a href="docs/assets/fieldwork/predictions.png"><picture><source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="docs/assets/fieldwork/predictions-dark-mobile.png"><source media="(prefers-color-scheme: dark)" srcset="docs/assets/fieldwork/predictions-dark.png"><source media="(max-width: 700px)" srcset="docs/assets/fieldwork/predictions-mobile.png"><img src="docs/assets/fieldwork/predictions.png" width="916" alt="평균 F1은 MediaPipe 0.73, GPT 예시 없음 0.50, 초기 예시 0.69, 최종 0.83."></picture></a></p>

*GPT에는 자세별로 10장씩 묶어 보냈습니다. 웹에서 한 장씩 분석할 때의 F1은 측정하지 않았습니다. [사진별 판정 기록 보기](docs/evaluation/Model_evaluation_result.xlsx)*

### MediaPipe와 GPT의 판정 차이

[MediaPipe](experiments/mediapipe/app.py)는 관절 좌표로 자세를 판정했고, GPT는 예시가 없을 때 한 사진에서 여러 문제를 지적하기도 했습니다.

<p><a href="docs/assets/fieldwork/methods.png"><picture><source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="docs/assets/fieldwork/methods-dark-mobile.png"><source media="(prefers-color-scheme: dark)" srcset="docs/assets/fieldwork/methods-dark.png"><source media="(max-width: 700px)" srcset="docs/assets/fieldwork/methods-mobile.png"><img src="docs/assets/fieldwork/methods.png" width="916" alt="스쿼트 옆모습에 표시한 어깨·고관절·무릎·발목 위치와 판정 로그, 예시 없는 GPT의 실제 설명. 세 번째 응답에는 두 문제가 함께 나옵니다."></picture></a></p>

*두 방식의 서로 다른 실행 예시입니다. [관절 판정 로그](docs/evaluation/Output_results_for_each_model/Mediapipe_Pose_결과.jpg) · [GPT 응답 원본](docs/evaluation/Output_results_for_each_model/Plain_ChatGPT_가동범위부족.jpg)*

### 자세별 F1 비교

<p><a href="docs/assets/fieldwork/classes.png"><picture><source media="(max-width: 700px)" srcset="docs/assets/fieldwork/classes-mobile.png"><img src="docs/assets/fieldwork/classes.png" width="916" alt="논문 그림 23. 무릎 모임, 척추 정렬 문제, 올바른 자세는 최종 GPT 설정이, 가동 범위 부족은 MediaPipe가 가장 높은 F1을 기록했습니다."></picture></a></p>

**가동 범위 부족**을 제외한 세 유형에서 최종 GPT 설정이 앞섰습니다.

## Ablation Study · 예시의 영향

모델 가중치는 그대로 두고 예시 사진과 프롬프트 조건을 하나씩 바꿨습니다. **초기 예시 사진으로 되돌렸을 때** 평균 F1이 가장 크게 하락했습니다(0.8292 → 0.6964).

<a href="docs/assets/research/fig24.png"><img src="docs/assets/research/fig24.png" width="600" alt="논문 그림 24. 평균 F1은 최종 설정 0.8292, 한국어 0.7749, 시스템 지시 제거 0.7830, 초기 예시 0.6964"></a>

*졸업논문 6쪽 그림 24*

<details>
<summary>교체한 예시 사진 6장</summary>

[초기 예시](data/legacy_squat/)와 [최종 예시](data/squat/)의 파일 해시를 비교했습니다. 예시 20장(자세별 5장) 중 6장이 달랐고 평가 사진 40장은 모두 같았습니다. 최종 예시와 평가 사진 사이에 동일한 파일은 없었습니다.

| 자세 | 바뀐 예시 파일 번호 |
| --- | --- |
| 무릎 모임 | 1 |
| 가동 범위 부족 | 4, 5 |
| 척추 정렬 문제 | 1, 2, 5 |
| 올바른 자세 | 없음 |

논문 작성 당시의 해시 기록이 없어 당시 사진과 일치하는지는 확인할 수 없습니다.

</details>

<details>
<summary>조건별 실험 코드와 실제 출력 보기</summary>

최종 설정에서 GPT는 가동 범위 부족 6·7번을 무릎 모임으로 분류했습니다. [평가표](docs/evaluation/Model_evaluation_result.xlsx) ‘모델 성능 테스트’ 시트 C53·C54 참고.

| 실험 코드 | 평균 F1 | 실행 화면 |
|---|---:|---|
| [최종 설정](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_05_improved_chatgpt.py) | 0.8292 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/Improved_ChatGPT_결과.jpg) |
| [초기 예시](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_03_old_training_set_chatgpt.py) | 0.6964 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/OldData_ChatGPT_결과.jpg) |
| [한국어 질문](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_02_korean_chatgpt.py) | 0.7749 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/Kor_ChatGPT_결과.jpg) |
| [시스템 지시 제거](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_04_role_removed_chatgpt.py) | 0.7830 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/NoRole_ChatGPT_결과.jpg) |

[평가 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Model_evaluation_result.xlsx) · [논문 PDF](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf)

</details>

<a id="project-structure"></a>

## 📂 프로젝트 구조

```text
AITrainer/
├── web/  # Flask 웹 서비스
│   ├── app.py  # 요청 처리·운동 강도 계산
│   ├── posture_analysis.py  # GPT-4o 자세 분류·설명
│   ├── diet_advice.py  # GPT-4o-mini 식단 제안
│   └── templates/  # 입력 폼·결과 화면
├── experiments/  # 자세 분류 비교 실험
│   ├── mediapipe/  # 관절 좌표 기반 분석
│   └── gpt/  # 예시 사진·프롬프트 조건별 평가
├── data/  # 자세별 예시·평가 사진
│   ├── squat/  # 최종 예시
│   └── legacy_squat/  # 초기 예시
├── requirements.txt  # 웹 서비스 의존성
└── docs/  # 실행 안내·검증 기록·연구 자료
```

## 실행과 검증

- [실행 안내](docs/SETUP.md) · 가상환경, `OPENAI_API_KEY`, Flask 실행
- [검증 기록](docs/VALIDATION.md) · 화면 4개의 HTTP 200 응답과 운동 강도 계산 결과 확인
- 자세 분석과 식단 추천은 스크립트 실행을 모의 처리해 입력값 전달과 성공·실패 화면을 확인했습니다.
- 외부 AI를 다시 호출하지 않고 기존 평가표와 평균 F1을 대조했습니다.

## 현재 한계와 다음 개선

| 현재 한계 | 개선 방향 |
| --- | --- |
| 스크립트 실행 중 대기 | 호출 시간 제한 설정 |
| 이미지 URL 검증 미흡 | 입력값 검증 |
| 스크립트 실패 시<br>HTTP 200 반환 | 오류 상태 코드 구분<br>사용자 안내와 로그 분리 |
| 단건 성능 미측정 | 정확도·응답 시간·비용 측정 |

## 프로젝트 자료

**초보를 위한 AI 피트니스 트레이너**<br>
경희대학교 컴퓨터공학과<br>공동 저자 조동휘, 성무진

| 자료 | 내용 |
| :--- | :--- |
| [졸업논문](docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf) | 자세 분류 방식 비교와 Ablation Study |
| [발표 자료](docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pptx) | 프로젝트 개요와 연구 결과 |
| [평가 원본](docs/evaluation/Model_evaluation_result.xlsx) | 모델별·실험 조건별 평가 수치 |
| [실행 결과](docs/evaluation/Output_results_for_each_model/) | 모델별 분류 출력 캡처 |
