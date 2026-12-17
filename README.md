# 부천시지속가능발전협의회 공개 자료

https://bucheon-sdgs-data.github.io/ 의 원본입니다. 협의회 활동에서 나온 웹 보고서와 기록을 분야별(생태·교육·모니터링)로 모은 한 쪽짜리 목록입니다.

## 새 사이트 더하기

1. `index.html`에서 해당 분야(`<section class="field">`)의 `<ol class="cards">` 안에 카드 하나를 더합니다. 틀은 `<main>` 바로 아래 주석에 있습니다. 카드에는 사이트 첫 화면 미리보기와 제목만 둡니다.
2. 분야 머리의 개수(`사이트 1개` → `사이트 2개`)를 고칩니다.
3. 카드 위 미리보기는 그 사이트의 첫 화면입니다. 브라우저 창을 1280×800으로 두고 첫 화면을 찍어 720×450 JPG로 줄인 뒤 `img/thumbs/`에 넣고, 카드의 `<img class="thumb">` 주소를 맞춥니다. 사이트 첫 화면이 크게 바뀌면 다시 찍습니다.
4. 새 글자가 들어가면 `fonts/pretendard-hub.woff`(쓰는 글자만 담은 글꼴)를 다시 만들어야 화면 글꼴이 맞습니다. 다시 만들지 않으면 그 글자만 기기 기본 글꼴로 보입니다.

글꼴: Pretendard (SIL Open Font License 1.1, `fonts/Pretendard-LICENSE.txt`).
