# 심호길

장비를 움직이는 소프트웨어를 만듭니다. 회사에서는 C#과 WPF로 반도체 검사장비 제어 프로그램을 개발하고, 이곳에는 따로 만드는 것들을 올립니다.

## 만들고 있는 것

### [CoHost](https://github.com/simkoon/cohost)

**장비를 지금 누가 쓰고 있는지 보여 주는 도구**

현장 작업자와 원격 접속자가 서로 모른 채 같은 장비를 조작하면 사고가 납니다. 누가 장비 앞에 있고 누가 원격으로 들어와 있는지 바로 보이게 하려고 만들고 있습니다. 지금은 서버와 메시지 규약까지 공개했고, 장비에 설치하는 프로그램과 WPF 클라이언트를 이어서 만듭니다.

`C#` `.NET 10` `ASP.NET Core` `WPF` `WebSocket` `PostgreSQL` `Docker`

<table>
<tr>
<td width="50%" valign="top">

### [OPC 3D Lithography Simulation](https://github.com/simkoon/opc3d-simulation)

<a href="https://simkoon.github.io/opc3d-simulation/"><img src="assets/opc3d.jpg" alt="마스크 패턴과 웨이퍼에 맺히는 빛의 세기를 나란히 보여 주는 화면"></a>

마스크 패턴이 웨이퍼에 어떻게 맺히는지 브라우저에서 계산해 보여 줍니다. 조명과 초점을 바꾸면 결과가 왜 달라지는지 직접 볼 수 있습니다.

**[설치 없이 열어 보기](https://simkoon.github.io/opc3d-simulation/)**

`Rust` `WebAssembly` `TypeScript`

</td>
<td width="50%" valign="top">

### [OPC Studio](https://github.com/simkoon/opc-studio)

<a href="https://github.com/simkoon/opc-studio"><img src="assets/opc-studio.png" alt="레이아웃 뷰어와 SEM 윤곽 추출 패널"></a>

곡선 마스크까지 여는 반도체 레이아웃 뷰어입니다. KLayout 같은 공개 도구가 곡선 규격(SEMI P49)을 읽지 못해서 만들기 시작했습니다. SEM 이미지에서 뽑은 윤곽을 곡선 도형으로 바꿀 수도 있습니다.

`Python` `PySide6` `OpenGL` `PyTorch`

</td>
</tr>
</table>

## 주로 쓰는 것

| | |
|---|---|
| 장비, 데스크톱 | C#, WPF, WCF, Visual C++ |
| 웹, 데스크톱 앱 | TypeScript, React, Angular, Electron, Node.js |
| 분석, 개인 프로젝트 | Python, Rust |

개인 프로젝트는 AI 코딩 에이전트와 함께 만들고 있습니다.
