# e2m-releases

무적풍화륜(E2M) 펌웨어의 온라인 업데이트 파일.

기기의 **설정 > 시스템 > 온라인 업데이트**가 이 저장소의 최신 릴리스(`releases/latest/download/`)에서 받습니다.

## 릴리스 파일
- `manifest.txt` — 버전, 바뀐 것, 기기별 파일 이름·sha256·크기
- `manifest.sig` — manifest의 서명 (기기는 서명이 맞을 때만 받음)
- `rootfs-<기기>.sqfs` — 기기별 시스템 파일 (`e2m`=E2M·ACM, `h700`, `rk3128`, `rk3326`)

## 직접 넣기
PC에서 받은 `rootfs-<기기>.sqfs`의 이름을 `rootfs`로 바꿔 카드(ACM은 스틱) 첫 파티션의 `boot` 폴더에 덮어쓰면 됩니다.
