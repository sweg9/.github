# NOVA: Non-connected Object Vision and Actuation for Proactive Smart Homes

> 26-2 한양대학교 소프트웨어공학 프로젝트

---

## 💁🏻‍♂️ 제안

이 프로젝트는 능동형 스마트홈 에이전트가 네트워크에 연결되지 않은 조작부, 즉 벽 스위치, 토글, 멀티탭을 조작할 수 있게 하는 시스템 NOVA를 제안합니다. 스마트홈 루틴은 거주자가 신경 쓰는 모든 조작부가 연결되어 등록되어 있어야만 동작하지만, 실제로는 그렇지 않은 조작부가 많고, 임대 주택에서는 배선을 바꿀 수 없는 경우가 많습니다.

제안하는 시스템에서는 카메라가 각 조작부를 찾고, 시스템이 그 조작부가 어떤 기기를 움직이는지를 알아냅니다. 거주자가 사용하는 모습을 지켜보거나, 직접 눌러 보고 전후를 비교하는 방식입니다. 이후 루틴은 이 조작부를 무선 채널(Wi-Fi, IR, Bluetooth)로 먼저 사용합니다. 무선 명령이 실패하고 Safety Guard가 경로에 사람이나 장애물이 없다고 판단하면 로봇이 조작부를 누르고, 카메라가 그 결과를 확인합니다. 프로토타입에서 로봇은 카트 위에 올린 리니어 액추에이터 세트입니다.

모든 동작은 가정하지 않고 확인하며, 위험도가 높은 기기는 항상 먼저 묻고, 실행할 때마다 채널 점수와 연결 신뢰도를 갱신합니다. 집 안의 hub는 기록을 보관하고 매번 누르기 전에 안전을 확인합니다. 백엔드는 AWS에서 동작하고, 인식은 그 안의 Nitro Enclave에서 실행됩니다. 따라서 hub가 보내는 사진은 봉인된 채로 전달되어 이 신뢰 실행 환경 안에서만 열리며, 영상은 집 밖으로 나가지 않습니다. 이 제안은 연결되지 않은 조작부를 교체하지 않고도 능동형 스마트홈 루틴에 참여시킬 수 있음을 보여 줍니다.

---

## ⚙️ 시스템 아키텍처

![NOVA 시스템 아키텍처](./architecture.png?v=12)

---

## 📹 영상

<a href="https://www.youtube.com/watch?v=PupATN_QnxI"><img src="hero.png?v=3" width="100%" alt="YouTube에서 NOVA 데모 영상 보기. NOVA 타이틀 슬라이드: LG Electronics x 한양대학교. 휴대폰의 대시보드 기기 화면에 종료된 귀가 상황이 표시되어 있습니다: 에어컨은 Wi-Fi로 켜졌고, 천장 조명은 로봇이 눌러서 켰습니다."></a>

---

## 📚 문서

[NOVA | 기술 블로그](https://bit.ly/4B9N9jB)

[NOVA | 소스 코드](https://github.com/sweg9/NOVA)

[NOVA | 개발 위키](https://sweg9.github.io/NOVA_document/)

[NOVA | SE 논문 - PDF](https://sweg9.github.io/NOVA_document/papers/NOVA_documentation.pdf)

[NOVA | SE 논문 - LaTeX](https://github.com/sweg9/NOVA_document/blob/main/NOVA_documentation.tex)

[NOVA | 발표 자료](https://sweg9.github.io/NOVA_document/slides/NOVA_presentation.pdf)

---

## 👨🏻‍💻 팀원

| 이름 | 소속 | 이메일 |
|------|---------------|-------|
| Geonhak Lee | 한양대학교 정보시스템학과 | [thisiscrane@hanyang.ac.kr](mailto:thisiscrane@hanyang.ac.kr) |
| Jemin An | 한양대학교 정보시스템학과 | [ajm6396@hanyang.ac.kr](mailto:ajm6396@hanyang.ac.kr) |
| Jiwon Han | 한양대학교 정보시스템학과 | [hjw9657@hanyang.ac.kr](mailto:hjw9657@hanyang.ac.kr) |
| Hyunseo Choi | 한양대학교 정보시스템학과 | [hyunseo615@hanyang.ac.kr](mailto:hyunseo615@hanyang.ac.kr) |
