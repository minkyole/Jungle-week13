<div align="center">

# 🧲 Week 13 · Physics Asset 에디터 · PhysX

**래그돌용 물리 에셋 편집기**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)
![PhysX](https://img.shields.io/badge/PhysX-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

*크래프톤 정글 게임테크랩 4기 · 13주차 · 팀 프로젝트*

</div>

---

## 📖 소개

PhysX를 붙이고, 스켈레톤에 물리 바디와 조인트를 만드는 Physics Asset 에디터를 만들었습니다. 저는 **Physics Asset 에디터 전반과 물리 디버그 드로우**를 맡았습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 🦴 | **Physics Asset 에⁠디⁠터** | Skeleton Tree · Graph · Details 패⁠널, 바⁠디 · Shape · Constraint 추⁠가 · 삭⁠제, 기⁠즈⁠모 편⁠집, Simulate, 저⁠장 · 열⁠기 |
| 📐 | **디⁠버⁠그 드⁠로⁠우** | Physics Body, Constraint 제⁠한(반⁠투⁠명 면 · Dial · 좌⁠표⁠축), LineBatcher |
| 🎮 | **게⁠임⁠플⁠레⁠이** | SweepSingle을 PhysX 씬 쿼⁠리⁠로 전⁠환, 물⁠리 시⁠연 씬 |

> 📂 **주요 파일:** `PhysicsAssetEditor.*`, `PhysicsDebugDraw.*`, `PhysicsAssetTreePanel.*`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[Skeleton Tree] --> B[본에 바디 생성]
    B --> C[Shape 추가]
    B --> D[Constraint<br/>연결]
    C --> E[기즈모 ·<br/>Details 편집]
    D --> E
    E --> F[디버그<br/>드로우로 확인]
    E --> G[Simulate ·<br/>PhysX]
    E --> H[Physics Asset<br/>저장]
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| tiresomenist, minkyole, Seokwon-Park, kimpro4214 | 26개 (merge 제⁠외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week13/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
