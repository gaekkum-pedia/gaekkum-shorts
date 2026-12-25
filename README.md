# 개꿈백과 쇼츠 사이트 (GitHub Pages)

- 라이브 URL: https://gaekkum-pedia.github.io/gaekkum-shorts/
- 저장소: https://github.com/gaekkum-pedia/gaekkum-shorts (Public · GitHub Pages `main` / `(root)` · Enforce HTTPS)
- 구성
  - `index.html` — 회차별 MP4 다운로드 버튼 + 인스타 릴스 캡션 복사 버튼 (최신 회차가 맨 위: 3호 → 1호)
  - `videos.json` — 뮤즈 AI 용 기계 판독 JSON (`episode`, `title`, `date`, `mp4_url`, `poster_url`, `youtube_url`, `status`, `caption`)
  - `videos/*.mp4` — 영상 원본 (1080×1920, 30fps, H.264/AAC)
  - `thumbs/*.png` — 썸네일

## 갱신 방법
1. 영상·썸네일을 `work/gaekkum-shorts-site/videos/`, `thumbs/` 에 넣고 `work/build_gaekkum_shorts_site.py` 의 `EPISODES` 를 수정
2. `python3 work/build_gaekkum_shorts_site.py` (BASE_URL 은 `https://gaekkum-pedia.github.io/gaekkum-shorts/` 고정)
3. `GITHUB_PAGES_TOKEN="$GITHUB_PAGES_TOKEN" python3 work/gh-pages/push_site.py gaekkum-shorts work/gaekkum-shorts-site "N호 추가"`
   - 토큰: vault named secret `GITHUB_PAGES_TOKEN` (2027-03-25 만료)
   - `*.zip` 은 저장소에 올리지 않는다.
4. 확인: `curl -s -o /dev/null -w "%{http_code}" https://gaekkum-pedia.github.io/gaekkum-shorts/videos.json`
