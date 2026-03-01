# ESMERALDA SPOSA 웹사이트 관리 가이드

## 폴더 구조

```
esmeralda/
├── index.html          ← 메인 페이지 (화보 + 갤러리)
├── dress.html          ← 드레스 상세 페이지 (템플릿)
├── data/
│   └── dresses.json    ← 드레스 데이터 (이 파일만 수정!)
└── images/
    ├── ES-001/         ← 드레스별 이미지 폴더
    │   ├── main.jpg    ← 대표 이미지 (세로, 3:4 비율 권장)
    │   └── sub.jpg     ← 보조 이미지 (가로, 16:9 비율 권장)
    ├── ES-002/
    │   ├── main.jpg
    │   └── sub.jpg
    └── ...
```

---

## 새 드레스 추가 방법

### Step 1: 이미지 준비

1. `images/` 폴더에 `ES-XXX` 폴더 생성 (예: `images/ES-002/`)
2. 대표 이미지를 `main.jpg`로 저장 (세로 비율 3:4 권장)
3. 보조 이미지를 `sub.jpg`로 저장 (가로 비율 16:9 권장)
4. 화보(lookbook) 이미지가 있다면 같은 폴더나 별도 경로에 저장

### Step 2: dresses.json 수정

`data/dresses.json` 파일을 열고 배열에 새 항목 추가:

```json
[
  {
    "id": "ES-001",
    "name": "Serenity",
    ...기존 데이터...
  },
  {
    "id": "ES-002",
    "name": "드레스 이름",
    "designer": "디자이너명 (예: Tony Ward)",
    "silhouette": "실루엣 (예: Mermaid, A-Line, Slim)",
    "detail": "디테일 (예: Full Lace, Beaded, Silk)",
    "sleeve": "소매 (예: Long Sleeve, Off-Shoulder, Strapless)",
    "back": "뒷면 (예: V-Back with Buttons, Open Back)",
    "veil": "베일 (예: Cathedral Length, Fingertip)",
    "mood": ["Classic", "Romantic"],
    "venue": ["Cathedral", "Hotel"],
    "description": "드레스에 대한 한국어 설명",
    "images": {
      "main": "images/ES-002/main.jpg",
      "sub": "images/ES-002/sub.jpg"
    },
    "featured": false,
    "lookbook": {
      "indoor": [],
      "outdoor": []
    }
  }
]
```

### Step 3: 확인

브라우저에서 `index.html`을 열면 갤러리에 새 드레스가 자동으로 표시됩니다.
갤러리 카드를 클릭하면 `dress.html?id=ES-002` 상세 페이지로 이동합니다.

---

## 필드 설명

| 필드 | 필수 | 설명 |
|------|------|------|
| `id` | ✅ | 고유 ID (ES-001 ~ ES-100) |
| `name` | ✅ | 드레스 이름 (영문 권장) |
| `designer` | ✅ | 디자이너 또는 "Imported Collection" |
| `silhouette` | ✅ | A-Line, Mermaid, Slim, Ball Gown 등 |
| `detail` | ✅ | Full Lace, Beaded, Silk, Tulle 등 |
| `sleeve` | ❌ | 소매 타입 (없으면 생략 가능) |
| `back` | ❌ | 뒷면 디자인 |
| `veil` | ❌ | 베일 타입 |
| `mood` | ❌ | 분위기 태그 배열 (Classic, Romantic, Sexy 등) |
| `venue` | ❌ | 어울리는 장소 배열 (Cathedral, Hotel, Outdoor 등) |
| `description` | ✅ | 한국어 설명 |
| `images.main` | ✅ | 대표 이미지 경로 |
| `images.sub` | ❌ | 보조 이미지 경로 |
| `featured` | ❌ | true면 갤러리에 "Featured" 태그 표시 |
| `lookbook` | ❌ | 화보 이미지 배열 (indoor/outdoor) |

---

## 화보(Lookbook) 추가 방법

드레스에 화보 이미지가 있다면 `lookbook` 필드에 이미지 경로를 추가:

```json
"lookbook": {
  "indoor": [
    "images/ES-002/indoor-01.jpg",
    "images/ES-002/indoor-02.jpg",
    "images/ES-002/indoor-03.jpg"
  ],
  "outdoor": [
    "images/ES-002/outdoor-01.jpg",
    "images/ES-002/outdoor-02.jpg",
    "images/ES-002/outdoor-03.jpg"
  ]
}
```

화보 이미지는 3의 배수로 넣으면 그리드가 가장 깔끔합니다 (3장, 6장, 9장).

---

## Featured 드레스 변경

메인 페이지 상단 화보 영역은 `index.html`에서 직접 수정해야 합니다.
갤러리의 "Featured" 태그는 `dresses.json`에서 `"featured": true`로 설정합니다.

---

## 이미지 권장 사양

- **main.jpg**: 세로 비율 (3:4), 최소 800×1067px, 최대 2MB
- **sub.jpg**: 가로 비율 (16:9), 최소 1200×675px, 최대 2MB
- **lookbook**: 가로 비율 (4:3), 최소 600×450px, 최대 1.5MB
- 포맷: JPG (JPEG) 권장
- 파일명에 한글/특수문자 사용하지 마세요
