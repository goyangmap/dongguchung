# 일산동구청 주변 길안내

## GitHub에 올리기
1. GitHub에서 새 저장소(Public)를 만듭니다. 예: `minwon-map`
2. `Add file → Upload files`로 `index.html`, `qr.html`, `README.md`를 올리고 Commit 합니다.
3. `Settings → Pages → Branch: main / (root) → Save`
4. 잠시 뒤 `https://내아이디.github.io/minwon-map/` 에서 지도가 열립니다.
5. `https://내아이디.github.io/minwon-map/qr.html` 을 열면 QR이 나옵니다. 초록색 확인 문구가 뜨면 인쇄해서 사용하세요.
   - 내 컴퓨터에서 `qr.html`을 바로 열었다면 4번의 지도 주소를 입력칸에 넣으세요.

## 배포 전 확인
- 안드로이드, 아이폰에서 QR 촬영과 장소별 네이버·카카오 버튼을 눌러 봅니다.
- 지도의 점 위치가 실제 출입구와 맞는지 확인합니다. 다르면 `index.html`의 `lat`, `lng`를 고칩니다.
- QR을 인쇄한 뒤에는 저장소 이름과 아이디를 바꾸지 않습니다. 주소가 바뀌면 QR이 작동하지 않습니다.

## 참고
- 배경지도: OpenStreetMap (인증키 없음, 출처 표시 유지. 접속이 많은 서비스에는 적합하지 않을 수 있음)
- 네이버 길찾기 버튼은 네이버지도 앱을 엽니다. 카카오톡 등 앱 안의 브라우저에서는 열리지 않을 수 있습니다.
