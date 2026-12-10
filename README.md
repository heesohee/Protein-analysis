# Protein-analysis

단백질 구조 예측과 단백질-리간드 상호작용 분석을 다루는 저장소입니다.

## 교육

| 강의 | 내용 | 폴더 |
|---|---|---|
| 2026 인코워크숍 순천향대학교 (2026-06-25) | AI 기반 단백질 구조 예측과 신약 후보물질 탐색: DeepChem × AlphaFold로 배우는 단백질-리간드 상호작용 모델링 | [교육/2026_sch-workshop](교육/2026_sch-workshop) |

강의 페이지는 [Bioinfo Courses](https://heesohee.github.io/bioinfo-courses/) 사이트에서 볼 수 있습니다.

### 2026_sch-workshop 구성

```
교육/2026_sch-workshop/
├── index.qmd               강의 소개
├── 01-sbdd.qmd             01. SBDD 기초
├── 02-docking.qmd          02. 단백질-리간드 도킹
├── 03-acnn.qmd             03. 딥러닝 기반 ACNN
├── 04-alphafold.qmd        04. AlphaFold 기반 구조 예측
├── notebooks/              Colab 실습 노트북 (실행 결과 포함)
│   ├── 01_protein_ligand_modeling.ipynb   실습 1. 포켓 탐색, Vina 도킹, Random Forest 결합 친화도 예측
│   ├── 02_atomic_convolutions.ipynb       실습 2. AtomicConvModel (ACNN)
│   ├── 03_deepchem_alphafold.ipynb        실습 3. ColabFold 구조 예측 → 예측 구조에 도킹
│   └── 03_assignment_template.ipynb       과제. 서열에서 도킹까지 + 미니 가상 스크리닝
├── slides/                 강의 슬라이드 PDF (45쪽)
├── images/slides/          강의 노트에 쓰는 슬라이드 그림
├── _quarto.yml             이 폴더만 따로 미리 볼 때 쓰는 Quarto 설정
└── styles.css
```

### 내 컴퓨터에서 보기

준비물: [Quarto](https://quarto.org/docs/get-started/) 1.4 이상

```bash
cd 교육/2026_sch-workshop
quarto preview
```

노트북은 Colab 전용 설치 코드(conda, ColabFold, GPU)가 있어서 사이트를 만들 때 실행하지 않고, 저장된 실행 결과를 그대로 보여 줍니다.
직접 실행하려면 각 노트북을 Google Colab에서 여세요.

## 출처와 저작권

- 강의 슬라이드, 슬라이드 그림, 강의 노트: © 2026 (주)인실리코젠. 별도 허락 없이 복제·변경·배포할 수 없습니다.
- 실습 2, 3 노트북은 [DeepChem 튜토리얼](https://github.com/deepchem/deepchem/tree/master/examples/tutorials)(MIT License)을 한국어로 옮기고 워크숍에 맞게 고친 것입니다.
- 실습 3은 [ColabFold](https://github.com/sokrypton/ColabFold)(MIT License) 노트북을 바탕으로 합니다.
