---
layout: default
title: "Horizon Summary: 2026-12-04 (KO)"
date: 2026-12-04
lang: ko
---

> 수집한 91건 중 6건을 선정했습니다.

---

**AI 기술과 활용 동향**
1. [llama.cpp v1.1.1 출시: MoE 모델 지원 및 배치 API 개편](#item-tech-news-1) ⭐️ 9.0/10
2. [Google Chrome, 2027년 3월부터 ECDSA P-256 CA 키 신뢰 중단](#item-tech-news-2) ⭐️ 9.0/10
3. [Qwen 4-35B-A3B 모델 공개: 1M 컨텍스트와 멀티모달 MoE 아키텍처 도입](#item-tech-news-3) ⭐️ 9.0/10
4. [llama.cpp b12950 릴리스: GGML 백엔드 내부 연산 도입](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI Codex CLI v0.174.0 업데이트: 클라우드 채팅 및 TUI 작업 관리 개선](#item-tech-news-5) ⭐️ 8.0/10
6. [eMudhra 인증서의 취약한 ECDSA 개인 키 발견 분석](#item-tech-news-6) ⭐️ 8.0/10

---

## AI 기술과 활용 동향

<a id="item-tech-news-1"></a>
### [llama.cpp v1.1.1 출시: MoE 모델 지원 및 배치 API 개편](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) ⭐️ 9.0/10

llama.cpp v1.1.1은 Qwen4-35B-A3B, Amazon-FMR/Ergo, MiniCPM5 MoE 등 새로운 혼합 전문가\(MoE\) 모델 아키텍처에 대한 지원을 추가하고 ggml을 v1.2.0으로 업데이트했다. 이번 릴리스는 배치 API를 풀 스팬\(pool spans\) 및 어텐션 스코프\(attention scopes\) 방식으로 전면 개편했으며, 서버 모드의 셸 도구 백그라운드 작업 처리와 같은 다수의 안정성 개선을 포함한다. 또한 Jinja 파싱 기능 확장과 함께 다양한 코어 및 서버 관련 버그 수정이 이루어졌다.

github · github-actions\[bot\] · Dec 4, 08:21

**「배경」** llama.cpp는 로컬 환경에서 대규모 언어 모델\(LLM\)을 효율적으로 추론하기 위해 설계된 오픈 소스 라이브러리이다. 이 프로젝트는 지속적인 모델 아키텍처 업데이트와 API 최적화를 통해 다양한 하드웨어 환경에서의 추론 성능을 개선해 왔다.

**「영향」** 기존 배치 API를 사용하던 개발자는 \`llama\_batch\_ext\_set\_decision\_order\(\)\`가 \`llama\_batch\_ext\_set\_pool\_span\_type\(\)\`으로 변경되는 등 API 명칭과 구조가 수정됨에 따라 코드 업데이트가 필요하다.

**태그**: `#llama.cpp`, `#LLM`, `#inference`, `#open-source`, `#machine-learning`

---

<a id="item-tech-news-2"></a>
### [Google Chrome, 2027년 3월부터 ECDSA P-256 CA 키 신뢰 중단](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 9.0/10

구글 크롬은 2027년 3월 15일부터 ECDSA P-256\(secp256r1\) 알고리즘을 사용하는 인증기관\(CA\)의 키에 대한 신뢰를 중단할 계획입니다. 해당 기한 이후에도 P-256 기반 인증서 체인을 사용하는 웹사이트에 접속할 경우 전체 페이지 경고 화면이 표시됩니다. 웹사이트 운영자는 인증서 체인 내의 CA 키를 점검하고, 기한 전에 호스팅 제공업체와 협력하여 더 높은 보안 표준을 따르는 인증서로 교체해야 합니다.

hackernews · arwt · Dec 4, 05:16 · [토론](https://news.ycombinator.com/item?id=50756729)

**「배경 지식」** 웹 보안의 핵심인 TLS 인증서는 인증기관\(CA\)의 디지털 서명을 통해 신뢰성을 확보하며, 이 과정에서 ECDSA와 같은 타원곡선 암호화 알고리즘이 널리 사용되어 왔습니다. 그러나 최근 양자 컴퓨터의 발전과 기존 암호화 표준의 취약성에 대한 우려가 커지면서, 브라우저 제조사들은 더 높은 보안 수준을 제공하는 차세대 암호화 표준으로의 전환을 추진하고 있습니다.

**「영향 및 대응」** 웹사이트 운영자는 현재 사용 중인 인증서 체인의 암호화 알고리즘을 확인해야 하며, P-256 키를 사용하는 경우 서비스 중단이나 사용자 접속 차단을 방지하기 위해 사전에 인증서 교체 작업을 수행해야 합니다.

**「커뮤니티 반응」** 일부 사용자는 이번 조치가 P-256 곡선의 보안 취약성에 대한 암호학계의 우려를 반영한 것이라고 분석하며, ECC\(타원곡선암호\) 표준의 전반적인 약화 가능성을 제기했습니다. 또한, 브라우저들이 왜 특정 하이브리드 표준으로 수렴하는지에 대한 기술적 의문과 함께, 다른 곡선\(secp256k1 등\)에 미칠 영향에 대한 논의가 이어졌습니다.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>

</ul>
</details>

**태그**: `#Cybersecurity`, `#Cryptography`, `#Chrome`, `#TLS`, `#Post-Quantum Cryptography`

---

<a id="item-tech-news-3"></a>
### [Qwen 4-35B-A3B 모델 공개: 1M 컨텍스트와 멀티모달 MoE 아키텍처 도입](https://news.hada.io/topic?id=38356&amp;utm_source=geeknews&amp;utm_medium=rss&amp;utm_campaign=news) ⭐️ 9.0/10

Qwen 팀은 35B 파라미터 규모의 멀티모달 전문가 혼합\(MoE\) 모델인 &\#x27;Qwen4-35B-A3B&\#x27;를 Apache-2.0 라이선스로 공개했습니다. 이 모델은 텍스트, 이미지, 영상을 처리하며 100만 토큰의 컨텍스트 윈도우를 지원하고, 추론 시 토큰당 약 3.8B 파라미터를 활성화합니다. 출시와 동시에 transformers, llama.cpp, vLLM 등 주요 추론 프레임워크에서 즉각적인 지원을 제공합니다.

rss · GeekNews · Dec 4, 05:28

**「배경」** Qwen 시리즈는 오픈 소스 AI 생태계에서 고성능 모델을 지속적으로 배포해 온 모델군으로, 이번 4세대 모델은 선형 및 희소 어텐션을 결합하여 긴 시퀀스 처리 효율을 극대화하는 데 중점을 두었습니다.

**「영향」** 35B 규모의 모델이 1M 토큰의 긴 문맥을 지원하면서도 효율적인 MoE 설계를 채택함에 따라, 고가의 서버 인프라 없이도 로컬 환경에서 복잡한 코딩 및 시각적 결과물 생성 작업을 수행할 수 있는 가능성이 확대되었습니다.

**「커뮤니티 반응」** 사용자들은 로컬 환경에서의 뛰어난 성능과 Apache-2.0 라이선스에 긍정적인 반응을 보이고 있으나, 일부는 복잡한 작업에서의 프롬프트 준수 능력이 기존 &\#x27;Qwen3.8-Flash-Next&\#x27; 모델보다 다소 부족하다는 의견을 제시했습니다.

**태그**: `#Artificial Intelligence`, `#Large Language Models`, `#Open Source`, `#Multimodal AI`, `#On-device AI`

---

<a id="item-tech-news-4"></a>
### [llama.cpp b12950 릴리스: GGML 백엔드 내부 연산 도입](https://github.com/ggml-org/llama.cpp/releases/tag/b12950) ⭐️ 8.0/10

llama.cpp b12950 릴리스는 GGML 백엔드에 &\#x27;내부 연산\(internal ops\)&\#x27; 기능을 새롭게 도입했습니다. 이 기능은 표준 API를 거치지 않고 특정 백엔드에서 직접 구현된 연산을 실행할 수 있게 하여, 개발자가 표준 API 외부에서 성능 최적화 경로를 구현할 수 있도록 지원합니다.

github · github-actions\[bot\] · Dec 3, 13:40

**「배경」** llama.cpp는 로컬 환경에서 대규모 언어 모델\(LLM\)을 효율적으로 추론하기 위한 핵심 인프라 프로젝트입니다. 기존에는 모든 연산이 표준화된 GGML API를 통해 정의되어야 했으나, 이번 변경으로 백엔드별로 고유한 연산을 정의할 수 있는 유연성이 확보되었습니다.

**「영향」** 이번 변경으로 하드웨어 가속기 개발자들은 표준 API의 제약 없이 특정 하드웨어에 최적화된 연산을 직접 구현하여 추론 성능을 개선할 수 있게 되었습니다.

**태그**: `#llama.cpp`, `#LLM`, `#inference`, `#GGML`, `#machine learning`

---

<a id="item-tech-news-5"></a>
### [OpenAI Codex CLI v0.174.0 업데이트: 클라우드 채팅 및 TUI 작업 관리 개선](https://github.com/openai/codex/releases/tag/rust-v0.174.0) ⭐️ 8.0/10

OpenAI의 Codex CLI v0.174.0은 클라우드 채팅 통합과 향상된 터미널 사용자 인터페이스\(TUI\) 작업 관리 기능을 도입했습니다. 사용자는 이제 &\#x27;codex --cloud&\#x27; 명령을 통해 클라우드 채팅을 시작하거나 재개할 수 있으며, 에이전트 커맨드 센터에서 로컬 및 클라우드 작업을 통합 관리할 수 있습니다. 또한, 코드 변경 사항에 대한 사이드바 diff 시각화 기능과 함께 리플렉션 요약 설정, Google Cloud Vertex AI 연동을 위한 가이드 설정이 추가되었습니다.

github · github-actions\[bot\] · Dec 4, 02:05

**「배경」** Codex CLI는 터미널 환경에서 AI 모델과 상호작용하며 코드 생성, 수정 및 프로젝트 관리를 수행하는 개발자 도구입니다. 이번 업데이트는 기존의 로컬 중심 워크플로우를 클라우드 기반의 협업 및 관리 기능으로 확장하는 데 중점을 두었습니다.

**「영향」** 개발자는 이제 터미널을 벗어나지 않고도 클라우드 환경의 작업 상태를 확인하고, 코드 변경 사항을 사이드바에서 직접 비교 검토할 수 있어 컨텍스트 전환 비용이 감소합니다. 또한, 리눅스 및 윈도우 환경에서 심볼릭 링크를 통한 파일 시스템 접근 제한이 강화되어 보안성이 향상되었습니다.

**태그**: `#AI-Coding-Tools`, `#CLI`, `#Developer-Experience`, `#OpenAI`, `#Terminal-UI`

---

<a id="item-tech-news-6"></a>
### [eMudhra 인증서의 취약한 ECDSA 개인 키 발견 분석](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

보안 연구원 Hanno Böck은 eMudhra가 발급한 일부 ECDSA 인증서에서 개인 키 값이 &\#x27;4&\#x27;와 같이 매우 작게 설정된 구현 오류를 발견했습니다. 이러한 취약점은 ECDSA 알고리즘의 수학적 특성상 &\#x27;Baby Step Giant Step&\#x27;과 같은 알고리즘을 통해 개인 키를 쉽게 복구할 수 있게 만듭니다. 이 분석은 인증 기관의 키 생성 과정에서 발생한 심각한 무작위성 결함을 입증합니다.

hackernews · hannob · Dec 4, 09:15 · [토론](https://news.ycombinator.com/item?id=50758376)

**「배경 지식」** ECDSA\(타원 곡선 디지털 서명 알고리즘\)에서 개인 키는 매우 큰 난수여야 안전하지만, eMudhra는 P-384 곡선을 사용하면서 개인 키의 대부분을 0으로 설정하여 실제 키 값이 0에서 255 사이인 극도로 취약한 키를 생성했습니다. 이러한 구현 오류는 공격자가 &\#x27;Baby Step Giant Step&\#x27;과 같은 알고리즘을 통해 매우 짧은 시간 내에 개인 키를 복구할 수 있게 만듭니다.

**「영향」** 해당 취약점이 포함된 인증서를 사용하는 시스템은 공격자가 개인 키를 복구하여 통신을 복호화하거나 위조된 서명을 생성할 수 있는 위험에 노출됩니다. 관리자는 사용 중인 인증서의 키 생성 품질을 검토하고, 취약한 키가 발견될 경우 즉시 인증서를 폐기하고 재발급받아야 합니다.

**「커뮤니티 반응」** 사용자들은 왜 이렇게 낮은 숫자가 개인 키로 사용되었는지 의문을 제기하며, 이것이 단순한 구현 실수인지 아니면 성능 최적화를 위한 의도적인 시도였는지 논의했습니다. 또한, 인터넷상의 모든 HTTPS 연결을 대상으로 키를 무차별 대입\(brute-force\)하는 방식의 실현 가능성에 대해서도 기술적인 토론이 이어졌습니다.

<details><summary>참고 링크</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html">How I almost found the eMudhra d=4 Private Key - Hanno&#x27;s blog</a></li>
<li><a href="https://security.stackexchange.com/questions/287390/how-was-the-emudhra-private-key-vulnerability-discovered">How was the eMudhra private key vulnerability discovered</a></li>

</ul>
</details>

**태그**: `#cryptography`, `#security`, `#ECDSA`, `#vulnerability-analysis`, `#infosec`

---