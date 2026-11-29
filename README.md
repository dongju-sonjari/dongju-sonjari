# Hi, I'm Dongju 👋
Drone software builder · I make AI do real work on real machines
드론 소프트웨어를 만드는 사람 · AI가 실제 기기에서 실제 일을 하게 만듭니다

I build tools I need myself, then measure whether they actually work.
My rule: if I can't measure it, I don't claim it.

필요한 도구는 직접 만들고, 정말 되는지는 재서 확인합니다.
작업 원칙은 "재지 못한 것은 말하지 않는다"입니다.

---

## Drones first / 드론에서 시작했습니다
Since mid-2024 I've been building software for agricultural spraying drones at Alture.
I wrote the ground control station and the onboard software myself — about 56,000 lines of Python — and flew it on a real aircraft 16 times.

2024년 중반부터 알튜어에서 농업 방제 드론 소프트웨어를 만들고 있습니다.
지상국과 기체 탑재 소프트웨어를 직접 짰고(파이썬 약 5.6만 줄), 실기체로 16번 비행했습니다.

- Spray paths from public farmland parcel data, with rivers and levees cut out
  공공 팜맵 · 필지 데이터로 하천 · 둑을 뺀 방제 경로 자동 생성
- Spray altitude chosen by live wind speed, pump control over MAVLink (Pixhawk)
  풍속을 보고 살포 고도 결정, MAVLink(픽스호크)로 펌프 제어
- My own 915 MHz telemetry protocol between the Jetson onboard computer and the ground station
  Jetson 기체 컴퓨터와 지상국 사이 915MHz 무선 규약 직접 설계
- OAK-D camera pre-flight safety gate, weed-vs-rice image classifier
  OAK-D 카메라 이륙 전 안전 확인, 잡초 · 벼 구분 모델

## Now: Sonjari / 지금 만드는 것: 손자리
**[Sonjari](https://github.com/sonjari/sonjari)** — a free local AI agent for Windows and Mac.
Claude thinks, Sonjari does the work on your machine: your real Chrome, your files, Excel and Word, code.
Expansion packs for 3D, video, game animation and Unity.

윈도우 · 맥용 무료 로컬 AI 에이전트입니다.
클로드가 생각하고, 손자리가 내 기기에서 일합니다 — 내 크롬, 내 파일, 엑셀 · 워드, 코드.
3D · 영상 · 게임 애니메이션 · 유니티 확장팩이 있습니다.

## What measuring taught me / 재면서 배운 것
- In five days our own measuring tools lied to us 12 times. Now every new metric is checked against samples with known answers before we trust it.
  닷새 동안 우리가 만든 측정 도구가 12번 틀렸습니다. 그 뒤로 새 눈금은 정답을 아는 표본으로 먼저 확인합니다.
- A local video job took 420 s. Not RAM, not disk — Task Scheduler had quietly passed low I/O priority to the child process. Fixed: 41 s.
  로컬 영상 생성이 420초 걸렸습니다. 램도 디스크도 아니었고, 작업 스케줄러가 자식 프로세스에 낮은 순위를 몰래 물려주고 있었습니다. 고친 뒤 41초.

## Skills / 기술
`Python` `MAVLink` `ArduPilot` `Jetson` `Computer vision` `Local LLMs` `MCP` `Playwright` `Tauri`

## Contact / 연락
Ideas, bug reports and "I'd use this for…" are welcome. / 아이디어 · 버그 · 사용 의견 환영합니다.
