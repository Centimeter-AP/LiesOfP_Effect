# 🎮 Lies of P 모작 — DirectX 11 자체 엔진 3D 액션 게임

> DirectX 11 자체 엔진으로 Lies of P를 모작한 6인 팀 프로젝트입니다.
> 저는 **이펙트 · 셰이더 파트**를 맡아 이펙트 구조 설계부터 이펙트 제작 툴, 인게임 이펙트까지 전부 담당했습니다.

![대표 이미지](docs/main_collage.jpg)

▶️ **[플레이 영상 (YouTube)](https://youtu.be/umvKZkgY9RQ)** &nbsp;|&nbsp; 📁 **[팀 원본 레포](https://github.com/YUgyeong-Choi/Team_Final)**

> ℹ️ 레포 용량 문제로 모델 · 텍스처 등 리소스(`Client/Bin/Resources`)는 커밋 기록에서 제외했습니다. 코드와 이펙트 데이터(JSON)만 포함되어 있어 그대로 실행되지는 않으며, 실제 동작은 플레이 영상에서 확인할 수 있습니다.

<br>

## 📌 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 기간 | 2025.08.01 ~ 2025.09.30 (약 60일) |
| 인원 | 6명 |
| 담당 | **Effect · Shader** (이펙트 구조 설계, 이펙트 툴, 인게임 이펙트 전반) |
| 언어 · 라이브러리 | C++, DirectX 11, HLSL 5.0, ImGui, PhysX, JSON, FMOD, assimp |
| 개발 환경 | Visual Studio 2022, GitHub Desktop, 3ds Max |
| 협업 | Notion(일정 · 문서), Discord(실시간 공유), GitHub(버전 관리) |

<br>

## 🙋 담당 업무 요약

| 분류 | 내용 |
|---|---|
| **이펙트 구조** | 키프레임 기반 `EffectBase`와 여러 이펙트를 시퀀스로 묶는 `EffectContainer` 설계 |
| **이펙트 툴** | ImGui · ImSequencer로 키프레임 시퀀스 편집기를 직접 제작, JSON 저장 / 불러오기 |
| **GPU 파티클** | Compute Shader로 파티클 연산을 GPU로 옮김. **3만 개 79 FPS → 20만 개 165 FPS** |
| **반투명 렌더링** | Weighted Blended OIT로 정렬 없이 반투명 파티클을 섞음 |
| **트레일** | Catmull-Rom 보간 트레일, 트레일을 따라 파티클 생성 |
| **셰이더** | Stretched Billboard, Glow, Distortion, Dissolve |
| **인게임 이펙트** | 툴로 이펙트 컨테이너 60여 종 제작 (타격, 보스, 컷신, 회복, 세이브 포인트, 비 등) |

<br>

## 🏗️ 이펙트 시스템 구조

```
CEffect_Manager (싱글톤) ── Create() / Pause() / Delete()
 └─ JSON에서 이펙트 정의를 읽어 프로토타입 등록, 태그 이름으로 생성
        │
        ▼
CEffectContainer ── vector<CEffectBase*> (시퀀스)
 │                  여러 이펙트를 한 타임라인으로 재생, 뼈(소켓) · 부모 행렬을 따라 이동
        ▼
CEffectBase (추상) ── 키프레임: Transform / Rotation / Scale / Color / 보간 방식
 ├─ CSpriteEffect      단일 Rect 이펙트
 ├─ CParticleEffect    Point Instancing + Compute Shader 이펙트
 ├─ CMeshEffect        메쉬를 사용하는 이펙트
 └─ CSwordTrailEffect  두 점을 사용하는 트레일 이펙트
```

- 이펙트의 파라미터를 **키프레임 단위로 타임라인에 저장**합니다. 애니메이션 툴의 키프레임 시퀀스와 같은 개념입니다.
- 종류가 다른 이펙트들도 하나의 시퀀스 안에서 시작 · 종료 위치와 키프레임을 함께 관리합니다.
- 툴에서 만든 결과는 **JSON 한 파일**로 저장되고, 게임 코드는 태그 이름 한 줄로 생성합니다.

```cpp
// 플레이어 왼쪽 어깨 뼈를 따라다니는 회복 이펙트 생성 예시
CEffectContainer::DESC desc = {};
desc.pParentMatrix = m_pTransformCom->Get_WorldMatrix_Ptr();
desc.pSocketMatrix = m_pModelCom->Get_CombinedTransformationMatrix(
                         m_pModelCom->Find_BoneIndex("Bn_L_Deltoid"));
MAKE_EFFECT(ENUM_CLASS(m_iLevelID), TEXT("EC_Player_Heal_Particle_P1"), &desc);
```

📂 [`EffectBase.h`](Client/Public/EffectBase.h) · [`EffectContainer.cpp`](Client/Private/EffectContainer.cpp) · [`Effect_Manager.cpp`](Client/Private/Effect_Manager.cpp)

<br>

## 🛠️ 이펙트 툴

<p align="center">
  <img src="docs/tool_sequencer.jpg" width="49%">
  <img src="docs/tool_particle_panel.jpg" width="40%">
</p>

팀원 누구나 코드 없이 이펙트를 만들고 고칠 수 있도록 전용 에디터를 만들었습니다.

| 기능 | 설명 |
|---|---|
| 키프레임 시퀀스 창 | ImSequencer로 여러 이펙트의 시작 · 끝 프레임을 타임라인에서 편집, 실시간 미리보기 |
| 키프레임 편집 | 위치 · 회전 · 크기 · 색 · 강도를 키프레임으로 추가하고 보간 방식 선택 (Lerp, EaseOutBack, EaseOutCubic 등) |
| 기즈모 | ImGuizmo로 뷰포트에서 이펙트를 직접 이동 · 회전 · 확대 |
| 텍스처 브라우저 | 썸네일을 보며 Diffuse · Mask · Noise 슬롯에 텍스처 지정 |
| 셰이더 패스 선택 | 이펙트별 패스(Mask, VStretch, Dissolve, Distortion, Shockwave 등)를 드롭다운으로 교체 |
| 파티클 설정 | 개수 · 범위 · 속도 · 수명 · 중력 · 자전 · 공전 · 가속도 · 루프 방식 · 파티클 타입 조절 |
| 트레일 설정 | 수명(Life Duration), 노드 간격(Node Interval), 보간 횟수(CatmullRom Divisions) 조절 |
| 저장 / 불러오기 | 단일 이펙트와 이펙트 컨테이너를 JSON으로 저장 |

📂 [`CYTool.cpp`](Client/Private/CYTool.cpp) · [`EffectSequence.cpp`](Client/Private/EffectSequence.cpp) · [`ToolParticle.cpp`](Client/Private/ToolParticle.cpp) · [`ToolTrail.cpp`](Client/Private/ToolTrail.cpp)

<br>

## ✨ 주요 구현

### 1. Compute Shader 기반 GPU 파티클

![Compute Shader 적용 전후](docs/compute_fps.jpg)

*왼쪽: CPU 연산 (30,000개, 79 FPS) / 오른쪽: Compute Shader 연산 (200,000개, 165 FPS)*

**문제**: 이펙트는 입자 수가 많을수록 확실히 보기 좋았지만, 초기 구현은 인스턴싱으로 그리되 입자 상태를 CPU에서 하나씩 갱신했기 때문에, 입자 수가 늘수록 프레임이 크게 떨어졌습니다.

**해결**: 입자 연산을 Compute Shader로 옮겨 GPU 스레드에서 병렬로 처리했습니다.

| 버퍼 | 용도 |
|---|---|
| **UAV** (Read / Write) | 시간에 따라 바뀌는 입자 상태(위치 · 속도 · 수명 · 회전)를 CS에서 갱신 |
| **SRV** (Read Only) | 입자가 초기 상태로 돌아갈 때 참조하는 초기값 버퍼 |
| **CBuffer** | 시간, 중력, 공전 축처럼 CPU가 정하고 CS는 읽기만 하는 값 |

- 하나의 Structured Buffer를 **UAV와 SRV로 동시에** 만들었습니다. CS에서 갱신한 결과를 렌더링 단계(VS/GS/PS)가 SRV로 바로 읽으므로, CPU로 다시 복사하는 과정이 없습니다.
- Dispatch 그룹 수는 `(입자 수 + 128 - 1) / 128`로 올림 계산해 남는 입자가 없도록 했습니다.
- 툴 모드에서는 초기값 버퍼를 기준으로 **타임라인의 절대 시간에서 상태를 다시 계산**합니다. 그래서 시퀀서를 앞뒤로 끌어도 파티클이 정확한 모습으로 보입니다.

**결과**: 같은 노트북에서 **입자 수 약 6.7배, FPS 약 2배** 향상

📂 [`ParticleComputeShader.cpp`](Engine/Private/ParticleComputeShader.cpp) · [`Shader_Compute_Particle.hlsl`](Client/Bin/ShaderFiles/Shader_Compute_Particle.hlsl) · [`ParticleEffect.cpp`](Client/Private/ParticleEffect.cpp)

#### 파티클 타입

![파티클 타입](docs/particle_types.jpg)

| Spread | Directional | Random | Shrink |
|---|---|---|---|
| Pivot에서 생성 위치를 향해 퍼짐 | 생성 기준 Center에서 Pivot 방향으로 일제히 이동 | 위치와 관계없이 완전히 무작위 방향 | 생성 위치에서 Pivot을 향해 모여듦 |

생성 범위는 xyz 박스 또는 원 · 타원 둘레로 지정할 수 있고, 입자별 반복 외에 **세트 단위 반복**, 타일 애니메이션 종료 시 반복 등 루프 방식도 고를 수 있습니다.

### 2. Weighted Blended OIT

![OIT 비교](docs/oit_compare.jpg)

*왼쪽: 정렬 없이 그려 Z-Fighting이 생긴 모습 / 오른쪽: Weighted Blended OIT 적용*

**문제**: 파티클처럼 입자가 매우 많으면 알파 블렌딩을 위한 거리 정렬 비용이 커지고, 정렬을 생략하면 반투명 입자가 제대로 섞이지 않습니다.

**해결**: McGuire & Bavoil의 Weighted Blended OIT 논문(JCGT, 2013)과 여러 구현을 분석해, 깊이를 가중치로 쓰는 OIT를 HLSL로 단순하게 구현했습니다.

```hlsl
// 1) 전처리: 깊이에 비례한 가중치로 색을 누적
float fDepth  = In.vProjPos.x / 1000.f;
float fWeight = pow(saturate(1 - fDepth), 2.f);
float3 vPremulRGB = vColor.rgb * vColor.a;
Out.vAccumulation = float4(vPremulRGB * fWeight, vColor.a * fWeight);
Out.vRevealage    = vColor.a;   // Blend: dest * (1 - srcAlpha)

// 2) 후처리: 누적된 색을 알파로 나눠 복원
float3 vColor = vAccum.rgb / max(vAccum.a, 1e-3);
float  fAlpha = 1 - saturate(fReveal);
Out.vBackBuffer = float4(vColor * fAlpha, fAlpha);
```

📂 [`Renderer.cpp`](Engine/Private/Renderer.cpp) · [`Effect_Shader_Defines.hlsli`](Client/Bin/ShaderFiles/Effect_Shader_Defines.hlsli) · [`Shader_Deferred.hlsl`](Client/Bin/ShaderFiles/Shader_Deferred.hlsl)

#### 이펙트 전용 렌더 타깃

![렌더 타깃 디버그 화면](docs/render_targets.jpg)

| 렌더 타깃 | 기록하는 값 |
|---|---|
| WB_Accumulation | 가중치가 곱해진 RGB |
| WB_Revealage | 투명도 |
| Emissive | Glow가 필요한 이펙트에 Intensity를 곱한 색 |
| Distortion | RG: 화면 UV 오프셋, B: 왜곡 강도 |
| Glow | Emissive를 다운샘플링하고 Blur한 결과 |

### 3. Catmull-Rom 보간 트레일

![트레일 파라미터 비교](docs/trail_params.jpg)

*한 애니메이션에서 설정이 다른 두 트레일을 동시에 재생한 모습*

**문제**: 칼끝 두 점을 매 프레임 이어 Quad를 만들면, 애니메이션이 빠르거나 프레임이 낮을 때 트레일이 각지게 보입니다.

**해결**: 노드 4개로 Catmull-Rom 보간을 해서 노드 사이에 정점을 더 만들었습니다. 수명 · 노드 간격 · 보간 횟수를 툴에서 조절할 수 있습니다.

```cpp
for (size_t i = 0; i + 3 < m_TrailNodes.size(); ++i)
    for (int s = 0; s <= m_Subdivisions; ++s)
    {
        float t = (float)s / m_Subdivisions;
        node.vInnerPos = CatmullRom(P0.vInnerPos, P1.vInnerPos, P2.vInnerPos, P3.vInnerPos, t);
        node.vOuterPos = CatmullRom(P0.vOuterPos, P1.vOuterPos, P2.vOuterPos, P3.vOuterPos, t);
        smoothNodes.push_back(node);
    }
UploadVertexBuffer(smoothNodes);   // 동적 버퍼에 덮어쓰기
```

**트레일 + 파티클**: 보간된 정점 위치마다 파티클을 생성하고, 이전 프레임 정점과의 차이로 구한 방향 벡터를 파티클의 초기 회전으로 씁니다.

![트레일 파티클](docs/trail_particle.jpg)
![트레일 생성 과정](docs/trail_pipeline.jpg)

📂 [`VIBuffer_SwordTrail.cpp`](Engine/Private/VIBuffer_SwordTrail.cpp) · [`SwordTrailEffect.cpp`](Client/Private/SwordTrailEffect.cpp) · [`Shader_TrailEffect.hlsl`](Client/Bin/ShaderFiles/Shader_TrailEffect.hlsl)

### 4. 셰이더

| Stretched Billboard | Glow |
|---|---|
| ![](docs/stretched_billboard.jpg) | ![](docs/glow.jpg) |
| 입자의 이동량과 방향 벡터로 Geometry Shader에서 쿼드를 늘림. 늘림 비율은 툴에서 지정 | Emissive 타깃에 Intensity를 곱해 기록 → 다운샘플링 + Gaussian Blur → 덧셈 합성 |

| Distortion | Dissolve |
|---|---|
| ![](docs/distortion.jpg) | ![](docs/dissolve.jpg) |
| 이펙트가 왜곡 마스크(RG: UV 오프셋, B: 강도)를 기록하고, 최종 장면의 UV를 그만큼 밀어 샘플링 | 정규화한 수명과 노이즈 마스크 값을 비교해 픽셀을 버림. 빠르고 불규칙하게 사라져야 하는 전기 이펙트에 사용 |

📂 [`Shader_ParticleEffect.hlsl`](Client/Bin/ShaderFiles/Shader_ParticleEffect.hlsl) · [`Shader_MeshEffect.hlsl`](Client/Bin/ShaderFiles/Shader_MeshEffect.hlsl) · [`Shader_SpriteEffect.hlsl`](Client/Bin/ShaderFiles/Shader_SpriteEffect.hlsl)

<br>

## 🎬 인게임 이펙트 예시

### Rain Volume — 넓은 야외 맵의 비

![Rain Volume](docs/rain_volume.jpg)

- 야외 맵이 넓어서 맵 전체에 비를 내릴 수는 없었습니다.
- **플레이어를 따라다니는 비 볼륨**을 만들어 야외 어디에서든 비가 보이게 했습니다.
- 실내와 야외가 이어지는 곳에는 고정 비 구역과 트리거를 두어, 지나갈 때 플레이어의 비 볼륨이 자연스럽게 켜지고 꺼지게 했습니다.
- 빗방울의 속도감과 궂은 날씨 분위기를 위해 Distortion을 약하게 적용했습니다.

### Pulse Battery — 회복 아이템

![회복 이펙트](docs/heal_effect.jpg)

- 습득 전: 원형 범위로 초기 위치를 정하고, 입자마다 따로 리셋하지 않고 **지정한 리셋 시간에 모든 입자가 함께 초기 위치로 돌아가는 기능**을 추가했습니다.
- 사용 시: 플레이어 뼈 위치를 참조해 파티클을 생성하고, 강한 Threshold 마스크와 Dissolve로 사라지는 번개 이펙트를 더했습니다.

### Stargazer — 세이브 포인트

![Stargazer](docs/stargazer.jpg)

- 비활성: 약하게 빛나는 원형 스프라이트, 천천히 떠다니는 파티클, 주변을 공전하는 나비 메쉬 이펙트
- 활성화 중: 강하게 퍼지는 폭발 이펙트와 강한 Distortion으로 화면 전체에 임팩트
- 활성화 후: 폭발한 파티클이 되돌아오는 듯한 **Shrink 파티클**, 일정 반경에 들어오면 소멸

### Player Attack — 휘두르는 방향에 맞춘 Slash

| 타격 이펙트 | 휘두르는 방향으로 회전한 Slash |
|---|---|
| ![](docs/hit_effect.jpg) | ![](docs/slash_rotation.jpg) |

- 칼끝 위치를 매 프레임 저장하고, 충돌 시 이전 프레임 위치와의 차이로 베는 방향을 구합니다.
- 플레이어의 Look 방향을 축으로 하는 회전 행렬을 만들어, Slash 이펙트가 실제로 휘두른 방향으로 그려지게 했습니다.
- 마지막 일격으로 몬스터가 쓰러지면 막타용 이펙트를 함께 재생합니다.

<br>

## 👥 팀원

| 이름 | 담당 | GitHub |
|---|---|---|
| **박채영** | Effect · Shader | [@Centimeter-AP](https://github.com/Centimeter-AP) |
| **임동하** | Player · Shader · Lighting · Optimization | [@Limdongha](https://github.com/Limdongha) |
| **최유경** | Framework · Camera System Development | [@YUgyeong-Choi](https://github.com/YUgyeong-Choi) |
| **김경래** | UI Development · Normal Monster | [@rudfodkdlel](https://github.com/rudfodkdlel) |
| **한영웅** | Map Tool Development | [@nevido2042](https://github.com/nevido2042) |
| **김장원** | Animation · Boss Monster Development | [@cowkjw](https://github.com/cowkjw) |

<br>

## 📚 참고 자료
- Morgan McGuire, Louis Bavoil, *Weighted Blended Order-Independent Transparency*, JCGT vol. 2, no. 2, 2013
- Frank D. Luna, *DirectX 11을 이용한 3D 게임 프로그래밍 입문*
- [Unity Manual — Particle System](https://docs.unity3d.com/kr/2021.3/Manual/class-ParticleSystem.html)

<br>

> 이 프로젝트는 학습 목적의 모작이며, 원작 Lies of P의 모든 권리는 원작사에 있습니다.

> 이 README의 정리에는 AI(Claude)의 도움을 받았으며, 프로젝트 코드는 팀원들이 직접 작성했습니다.

📧 bcy4601@gmail.com
