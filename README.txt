보급창고 내기전 — 웹 버전 (Claude 로그인 불필요)

이 폴더 전체(index.html, three.min.js, snd 폴더)를 아무 정적 웹호스팅에 올리면 됩니다.
예) GitHub Pages: 새 공개 저장소에 이 파일들을 올림 → Settings → Pages → Branch: main / (root) → Save
   몇 분 뒤 https://<아이디>.github.io/<저장소이름>/ 주소로 접속

멀티플레이: 같은 주소로 접속 → 연결 방식 '바로 대전 — 서버 연결' → 같은 방 코드 입력 후 입장.
Supabase 실시간 서버(웹소켓 443)로 서로를 찾고, 직접 연결이 되는 사람끼리는 자동으로 P2P로 붙어 지연이 줄어듭니다.
직접 연결이 막히면 서버가 중계합니다(무료 한도: 초당 100메시지·월 200만 메시지).
주의: index.html을 더블클릭해서 파일로 열면 사운드 등이 막히므로 꼭 웹 주소로 여세요.

모델: "Low Poly Modern Soldier" by erik90mx (CC0, OpenGameArt) / 3D 엔진 three.js (MIT) / P2P: Trystero (MIT) / 서버: supabase-js (MIT)

캐릭터 인체: MakeHuman 기본 메시·타깃 (CC0) — 옷·장비·총기는 자체 제작(Blender)
총성: The Free Firearm Sound Library (CC0) 가공
