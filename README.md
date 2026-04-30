# 🎬 Movie Poster & Info Classifier (Multimodal Learning)

> **이미지(포스터)**와 **텍스트(줄거리)** 데이터를 결합하여 영화의 장르를 분류하는 딥러닝 프로젝트입니다.
> 초기 모델의 성능 정체를 **최신 아키텍처 도입**과 **정규화 기법**으로 해결하며 성능을 최적화했습니다.

---

## 🚀 1. Project Overview

*   **목표**: 영화 포스터 이미지와 텍스트 설명을 활용한 **8개 장르 다중 분류**
*   **핵심 성과**: 모델 개선 및 최적화를 통해 **F1-Score 0.41 → 0.52 (약 25% 향상)** 달성
*   **주요 기술**: `Python`, `PyTorch`, **`EfficientNet`**, **`Bi-LSTM`**, `Word2Vec`, `Albumentations`

---

## 🏗️ 2. Model Architecture

본 프로젝트는 서로 다른 형태의 데이터를 동시에 이해하는 **멀티모달(Multimodal) 학습 구조**를 채택했습니다.

### 🖼️ Image Path: **EfficientNet-B0**

*   **기존 문제**: 일반 CNN 모델 사용 시 포스터의 복잡한 시각적 패턴을 학습하지 못해 성능 정체 발생
*   **해결**: **EfficientNet** 도입을 통해 적은 파라미터로도 고차원의 **특징(Feature) 추출** 성공
*   **핵심 기법**: MBConv 블록 내 **Squeeze-and-Excitation(SE)** 구조를 활용한 **채널별 가중치 최적화**

### 📝 Text Path: **Bi-LSTM**

*   **데이터 가공**: **Word2Vec**으로 임베딩된 **300차원 벡터** 데이터 사용
*   **구조**: 문장의 문맥과 단어 간의 관계를 앞뒤로 파악하기 위해 **양방향(Bidirectional) LSTM** 설계

### 🤝 Fusion Layer

*   각 통로에서 추출된 이미지/텍스트 벡터를 **결합(Concatenation)** 한 후, **Fully Connected Layer**를 거쳐 최종 장르 도출

---

## 🛠️ 3. Optimization & Training Strategies

모델의 **일반화 성능**을 높이기 위해 적용한 핵심 설정입니다.

*   **강력한 데이터 증강 (Augmentation)**: `Albumentations`를 활용해 **좌우 반전, 밝기 대비 조정, 색상 전이** 등을 적용하여 모델의 **과적합(Overfitting) 방지**
*   **정규화 기법 적용**:
    *   **Dropout (0.5)**: 신경망의 일부를 무작위로 제외하여 **특정 특징에 편중되는 현상 차단**
    *   **L2 Regularization (Weight Decay 1e-4)**: 가중치 크기를 제어하여 **모델의 복잡도 최적화**
*   **Hyperparameters**:
    *   **Optimizer**: **Adam** (Learning Rate: 0.001)
    *   **Batch Size**: 32 / **Epochs**: 10

---

## 📈 4. Experiment & Results

성능 향상을 위한 단계별 실험 기록입니다.

| 단계 | 모델 구성 | 주요 변경 사항 | **F1-Score** |
| :--- | :--- | :--- | :---: |
| **Step 1** | Base CNN + LSTM | 초기 모델 설정 (7:2:1 Split) | 0.419 |
| **Step 2** | Base CNN + LSTM | 하이퍼파라미터 튜닝 | 0.443 |
| **Step 3** | Base CNN + LSTM | **Dropout & L2 Regularization** 적용 | 0.455 |
| **Step 4** | **EfficientNet + LSTM** | **백본(Backbone) 모델 전면 교체** | **0.525** |

![성능 향상 단계](images/성능_향상_단계.png)

---

## 🧠 5. Key Lessons

*   **멀티모달 데이터 처리**: 이미지와 텍스트라는 서로 다른 성격의 데이터를 효과적으로 **결합(Fusion)** 하는 파이프라인 설계 능력을 배양했습니다.
*   **성능 개선의 논리적 흐름**: 단순히 모델만 바꾸는 것이 아니라, **데이터 증강 → 규제 기법 → 아키텍처 개선** 순으로 성능 정체를 해결하는 **문제 해결 역량**을 키웠습니다.
*   **시행착오의 기록**: `Cosine Annealing Scheduler` 적용 실패 과정을 분석하며 **학습률 제어(Learning Rate Scheduling)**의 중요성을 이해했습니다.