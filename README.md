# bmwcai-allowlist

BMW Custom App Installer 가 읽는 **서명된 SSH 엔진 허용 목록**입니다.
앱은 `allowlist.json`(내용 + Ed25519 서명)을 받아, 앱에 박힌 공개키로 서명이 맞을 때만 사용합니다.

## 갱신 방법 (owner PC)
1. 앱 소스의 `tools/allowlist_seed/verified.json` 을 고칩니다. **serial 은 반드시 1 이상 올립니다.**
2. `py -3 tools\sign_allowlist.py <USB의 allowlist_signing_key.pem> tools\allowlist_seed\verified.json`
3. 생긴 `allowlist.json` 만 이 저장소에 올립니다.

## 주의
- 개인키는 owner USB 에만 둡니다. 이 저장소·Secrets·Actions 에 넣지 않습니다.
- `allowlist.json` 을 손으로 고치지 마세요(서명이 깨짐).
- serial 은 내리지 마세요. 앱은 한 번 받은 serial 보다 작은 목록을 거부합니다.
