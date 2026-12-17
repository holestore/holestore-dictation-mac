# HOLESTORE 받아쓰기

Mac 메뉴바에서 단축키를 누르고 말하면, 지금 커서가 있는 입력칸에 받아쓴 글이 바로 들어가는 받아쓰기 앱이에요.
음성은 인터넷으로 보내지 않고 이 Mac 안에서만 처리해요.

[**최신 버전 내려받기 (dmg)**](https://github.com/seokhyun-mcyk/holestore-dictation-mac/releases/latest)

## 이런 앱이에요

- **단축키 한 번으로 받아쓰기**: 기본은 fn 두 번. 보조키 두 번(Control·Option·Command·Shift) 또는 키 조합(예: ⌃⌥ Space)으로 바꿀 수 있고, "누르고 있는 동안만 듣기"도 돼요.
- **이 Mac 안에서 처리**: OpenAI Whisper large-v3-turbo 모델을 Apple MLX로 돌려요. 음성 파일을 어디에도 보내지 않아요.
- **한국어와 영어를 같이**: 한국어 문장 속 영어 단어도 그대로 받아써요.
- **고유명사 힌트**: 자주 말하는 이름·회사·제품명을 적어 두면 받아쓸 때 참고해요.
- **자동 고침**: 계속 틀리게 나오는 말을 원하는 말로 바꿔 넣어요.
- **자동 업데이트**: 새 버전이 나오면 GitHub에서 받아 알아서 바꿔요.

## 필요한 것

| 항목 | 최소 | 권장 |
|---|---|---|
| 칩 | Apple Silicon (M1 이상) | M2 이상 |
| macOS | 14 Sonoma 이상 | 최신 |
| 메모리 | 8GB | 16GB 이상 |
| 저장 공간 | 2GB 여유 (앱 약 290MB + 모델 1.6GB) | |

Intel Mac은 지원하지 않아요(MLX가 Apple Silicon 전용).

## 설치

1. [릴리스](https://github.com/seokhyun-mcyk/holestore-dictation-mac/releases/latest)에서 `HOLESTORE-Dictation-<버전>.dmg`를 받아 열어요.
2. `HOLESTORE 받아쓰기`를 `Applications` 폴더로 끌어다 놓아요.
3. 처음 켜면 안내 창이 떠요. 순서대로 따라 하면 돼요.
   - 손쉬운 사용 권한: 단축키를 알아듣고, 받아쓴 글을 입력칸에 넣어요.
   - 마이크 권한: 단축키를 누른 동안만 녹음해요.
   - 모델 내려받기: 처음 한 번만 약 1.6GB를 받아요. 그다음부터는 인터넷 없이도 돼요.

fn을 눌렀을 때 이모지 창이 뜨면 시스템 설정 > 키보드에서 "🌐 키를 눌러"를 "동작 안 함"으로 바꾸세요.

## 개인정보

- 녹음은 단축키를 누른 동안만 하고, 받아쓴 뒤 바로 지워요. 받아쓴 글도 따로 저장하지 않아요.
- 인터넷은 모델을 처음 받을 때와 새 버전을 확인할 때(GitHub)만 써요.

## 문제 알리기

[Issues](https://github.com/seokhyun-mcyk/holestore-dictation-mac/issues)에 남겨 주세요. 메뉴바 아이콘 > 정보에서 버전을 확인할 수 있어요.

## 만든 곳

- [HOLESTORE](https://hole-store.com) · 영상 제작 스튜디오
- 만든 사람 Threads [@of.real](https://www.threads.com/@of.real)

## 사용한 오픈소스

- [OpenAI Whisper](https://github.com/openai/whisper) large-v3-turbo 모델 (MIT)
- [Apple MLX](https://github.com/ml-explore/mlx), [mlx-whisper](https://github.com/ml-explore/mlx-examples) (MIT)
- [python-build-standalone](https://github.com/astral-sh/python-build-standalone) Python 3.12 (PSF)
