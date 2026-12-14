# AI Trainer

**스쿼트 사진 한 장으로 자세를 분류하고 판단 근거를 설명하는 Flask 서비스**

![Python](https://img.shields.io/badge/Language-Python-2563EB?style=flat-square)
![Flask](https://img.shields.io/badge/Backend-Flask-2563EB?style=flat-square)
![GPT-4o](https://img.shields.io/badge/Vision-GPT--4o-2563EB?style=flat-square)

## 스쿼트 자세 분석

<p><a href="docs/assets/screenshots/결과화면.jpg"><picture><source media="(max-width: 700px)" srcset="docs/assets/readme/service-mobile.png"><img src="docs/assets/readme/service.png" width="916" alt="개발 당시 웹 결과 화면. 스쿼트 깊이가 부족하다고 판정하고 이유를 설명한 사례 · Flask에서 URL을 받아 예시 20장과 함께 보내고 분류와 이유를 표시합니다."></picture></a></p>

*개발 당시 웹 화면과 현재 코드의 처리 순서입니다. 클릭하면 원본을 볼 수 있습니다.*

**조동휘 · 웹 구현**　Flask 라우트 설계, 분석 스크립트 실행과 결과 화면 연결<br>**담당 실험**　MediaPipe와 GPT-4o 비교, 예시 사진과 프롬프트 개선<br>
경희대학교 졸업 프로젝트 · 2024.09 – 2025.02<br>[Flask 라우트](https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/app.py) · [실행 안내](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/SETUP.md) · [논문 PDF](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf)

## Flask 요청 처리

사진 분석과 식단 생성은 각각 별도의 Python 스크립트를 실행합니다. 운동 강도는 외부 API 없이 입력값으로 계산합니다.

<p><a href="https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/app.py"><picture><source media="(max-width: 700px)" srcset="docs/assets/readme/routes-mobile.png"><img src="docs/assets/readme/routes.png" width="916" alt="Flask에서 자세 분석은 GPT-4o, 운동 강도는 로컬 계산, 식단 제안은 GPT-4o-mini로 처리합니다."></picture></a></p>

[Flask 라우트](https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/app.py) · [자세 분석](https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/posture_analysis.py) · [식단 생성](https://github.com/ZANDHIFORCE/AITrainer/blob/main/web/diet_advice.py)

<details>
<summary>운동 강도 계산과 식단 입력 화면 보기</summary>

남성, 체중 70kg, 키 175cm, 골격근량 30kg을 입력해 `Beginner`와 `52.50 kg`이 표시되는지 확인했습니다. 이 값은 계산 경로를 확인하기 위한 예시입니다.

<a href="docs/assets/readme/intensity.png"><img src="docs/assets/readme/intensity.png" width="380" alt="운동 강도 계산 입력"></a>

<a href="docs/assets/readme/calculate.png"><img src="docs/assets/readme/calculate.png" width="380" alt="Flask 계산 결과 52.50 kg"></a>

골격근량과 보유 식재료를 입력하는 화면입니다. 식단 응답은 이번에 호출하지 않았습니다.

<a href="docs/assets/readme/diet.png"><img src="docs/assets/readme/diet.png" width="380" alt="식단 입력 폼"></a>

</details>

## 자세 분류 방식 비교

처음에는 GPT-4o에 사진만 보여 주고 분류를 요청했습니다. 관절 좌표를 쓰는 MediaPipe보다 평균 F1이 낮았습니다. 네 자세를 구분하는 기준을 전달하려고 유형마다 예시를 5장씩 넣고, 사진과 지시문을 조정했습니다. 요청에 예시를 포함하는 방식으로 모델 가중치는 변경하지 않았습니다.

<p><a href="https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf"><picture><source media="(max-width: 700px)" srcset="docs/assets/readme/scores-mobile.png"><img src="docs/assets/readme/scores.png" width="916" alt="네 유형의 평균 F1. MediaPipe 0.73, 예시 없는 GPT 0.50, 초기 예시 0.69, 최종 설정 0.83"></picture></a></p>

> **웹에는 평균 F1이 가장 높았던 GPT-4o를 적용했습니다.**

척추 정렬 문제는 개선한 GPT가 0.82로 MediaPipe의 0.60보다 높았지만, 가동 범위 부족은 MediaPipe가 1.00으로 GPT의 0.70보다 높았습니다.

### Ablation Study · 예시 사진의 영향

최종 설정에서 질문 언어, 시스템 지시, 예시 사진을 하나씩 바꿨습니다. 평균 F1은 최종 설정에서 **0.8292**, 한국어 질문에서 0.7749, 시스템 지시를 뺐을 때 0.7830이었습니다. 이전 예시를 다시 썼을 때 **0.6964**로 가장 크게 떨어졌습니다.

<a href="docs/assets/research/fig24.png"><img src="docs/assets/research/fig24.png" width="600" alt="논문 그림 24. 평균 F1은 최종 설정 0.8292, 한국어 0.7749, 시스템 지시 제거 0.7830, 이전 예시 0.6964"></a>

*졸업논문 6쪽 그림 24 · 최종 설정의 0.8292를 위 그래프에서는 0.83으로 표시했습니다.*

<details>
<summary>평균이 올라도 놓친 사례 · 3번 사진</summary>

가동 범위가 부족한 사진입니다. 이전 예시로는 맞혔지만 최종 설정에서는 올바른 자세로 잘못 분류했습니다.

<p><a href="https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/Improved_ChatGPT_결과.jpg"><picture><source media="(max-width: 700px)" srcset="docs/assets/readme/example-mobile.png"><img src="docs/assets/readme/example.png" width="916" alt="3번 응답이 Shallow Squat에서 Right Form으로 달라진 실제 출력"></picture></a></p>

</details>

<details>
<summary>조건별 실험 코드와 실제 출력 보기</summary>

| 실험 코드 | 평균 F1 | 실행 화면 |
|---|---:|---|
| [최종 설정](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_05_improved_chatgpt.py) | 0.8292 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/Improved_ChatGPT_결과.jpg) |
| [이전 예시](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_03_old_training_set_chatgpt.py) | 0.6964 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/OldData_ChatGPT_결과.jpg) |
| [한국어 질문](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_02_korean_chatgpt.py) | 0.7749 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/Kor_ChatGPT_결과.jpg) |
| [시스템 지시 제거](https://github.com/ZANDHIFORCE/AITrainer/blob/main/experiments/gpt/experiment_04_role_removed_chatgpt.py) | 0.7830 | [출력 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Output_results_for_each_model/NoRole_ChatGPT_결과.jpg) |

[평가 원본](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/evaluation/Model_evaluation_result.xlsx) · [논문 PDF](https://github.com/ZANDHIFORCE/AITrainer/blob/main/docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf)

</details>

평가 사진은 무릎 모임, 가동 범위 부족, 척추 정렬 문제, 올바른 자세 각 10장입니다. 모든 조건에서 같은 40장을 사용했고 GPT에는 같은 유형 10장씩 보냈습니다. 웹의 단건 분석 성능과 다른 촬영 조건에서의 성능은 측정하지 않았습니다.

<a id="project-structure"></a>

## 📂 프로젝트 구조

주요 파일 기준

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
├── requirements.txt  # 웹 서비스 의존성
└── docs/  # 실행 안내·검증 기록·연구 자료
```

- 웹에서는 사진 한 장을 분석하고, GPT 비교 실험에서는 같은 자세 유형의 사진 10장을 한 번에 평가합니다.
- `data/squat/`과 `data/legacy_squat/`에 개선한 예시와 이전 예시를 구분해 보관합니다.

## 실행과 검증

- [실행 안내](docs/SETUP.md)에서 가상환경 설정, `OPENAI_API_KEY` 등록, Flask 실행 방법을 확인할 수 있습니다.
- [검증 기록](docs/VALIDATION.md)에는 메뉴와 입력 화면 4개의 HTTP 200 응답, 운동 강도 계산 결과가 담겨 있습니다.
- 자세 분석과 식단 제안은 외부 스크립트 실행을 모의 처리해 입력값 전달과 성공·실패 시 화면 출력을 확인했습니다.

## 현재 한계와 다음 개선

- 외부 스크립트가 끝날 때까지 요청이 대기합니다. 호출 시간 제한과 이미지 URL 검증을 추가할 계획입니다.
- 스크립트가 실패해도 HTTP 200을 반환하고 오류 문구를 화면에 표시합니다. 실패 상태 코드를 구분하고 사용자 안내와 내부 로그를 분리할 계획입니다.
- 이번 검증에서는 실제 AI 호출과 논문 수치 재계산을 진행하지 않았습니다. 웹에서 사진 한 장씩 분석할 때의 성능과 응답 시간, 비용은 추가 측정이 필요합니다.

## 프로젝트 자료

**초보를 위한 AI 피트니스 트레이너**<br>
경희대학교 컴퓨터공학과 · 공동 저자 조동휘, 성무진

| 자료 | 내용 |
| :--- | :--- |
| [졸업논문](docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pdf) | 자세 분류 방식 비교와 Ablation Study |
| [발표 자료](docs/reports/AI%20Trainer%20for%20Fitness%20Beginner_조동휘.pptx) | 프로젝트 개요와 연구 결과 |
| [평가 원본](docs/evaluation/Model_evaluation_result.xlsx) | 모델별·실험 조건별 평가 수치 |
| [실행 결과](docs/evaluation/Output_results_for_each_model/) | 모델별 분류 출력 캡처 |
