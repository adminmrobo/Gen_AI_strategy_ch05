**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 생성형 AI 활용 전략 — AI 연구실 해설

강의 **「생성형 AI 활용 전략」** 교안을 장마다 하나의 인터랙티브 해설 페이지로 옮긴 시리즈입니다.
박사 · 조수(하루) · 초파리 연구원 · 주판봇 네 캐릭터가 진행하고, 계산기와 대결, 확인 퀴즈로 내용을 직접 확인합니다.

글 · 안상선 ((주)M-Robo 대표) · Ahn Sangsun

![표지](og_05.webp)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 페이지 목록

| 장 | 페이지 | 다루는 내용 |
|---|---|---|
| 제5장 | [프롬프트로 창업 장부 미리 써 보기 — 카페·패션몰 업종분석](05_startup_prompt.html) | 5단계 흐름(검증→시장→KPI→손익→브랜딩), 패션몰 전환 퍼널과 민감도, 카페 7단계 손익, RTP-ASK-FC 8요소, 문제 분해 7단계 |

전체 목차는 [`index.html`](index.html)에서 볼 수 있습니다.

### 제5장 페이지 구성

- **사다리 다섯 칸:** ① 병렬 검증 → ② 전환 퍼널·민감도 → ③ 카페 7단계 → ④ RTP-ASK-FC 프롬프트 조립기 → ⑤ 문제 분해·브랜딩
- **대결:** 같은 월 500만원을 결제 마찰 줄이기(초파리 연구원)와 광고 증액(주판봇) 중 어디에 쓸 것인가. 판정 기준은 월 이익 증가분
- **확인 퀴즈:** 12문항 (계산 문항 3개)
- **지식 색인·꾸러미:** 개념 77개 · 관계 98개. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS를 ZIP 하나로 내려받기

> 계산기의 기본값은 모두 **예시값**입니다. 일부는 교안 표 5-5의 예시이고, 나머지는 설명용으로 정한 값입니다. 실제 상권·쇼핑몰 데이터가 아니며 창업 판단의 근거로 쓰지 마세요.

## 폴더 구조

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

해설 페이지는 **파일 하나로 완결**됩니다. 그림과 캐릭터, 지식 그래프 데이터가 모두 HTML 안에 들어 있어 내려받아 더블클릭만 해도 열립니다. 인터넷이 없으면 웹 글꼴만 시스템 글꼴로 바뀝니다.

## GitHub Pages로 공개하기

1. 이 폴더의 내용을 저장소 맨 위(root)에 올립니다.
2. 저장소 **Settings → Pages**에서 *Source*를 `Deploy from a branch`, 브랜치를 `main`, 폴더를 `/ (root)`로 정합니다.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### 공개 뒤 한 번 바꿀 것

SNS 공유 미리보기가 그림을 가져가려면 `og:image`가 전체 주소여야 합니다. 공개 주소가 정해지면 아래 두 파일에서 바꿔 주세요.

| 파일 | 지금 | 바꿀 값 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 같은 줄 | 같은 주소 |

꾸러미의 개념 ID는 지금 `urn:lab:` 접두어를 씁니다. 공개 주소가 정해지면 바꿀 수 있습니다(`docs/KG_00_registry.json` 참조).

## 새 장 추가하기

1. `NN_slug.html` 이름으로 해설 페이지를 올립니다 (예: `06_xxx.html`).
2. `thumb_NN.webp`(600×400)와 `og_NN.webp`(1200×630)를 함께 올립니다.
3. `index.html`의 목차에 카드 하나를 복사해 넣고 링크·제목·썸네일을 바꿉니다. 장 번호는 목차 카드에만 적습니다.
4. 이 README의 **페이지 목록** 표에 한 줄 추가합니다.
5. `docs/`에 그 장의 명세서·지시문을 넣고, `KG_00_registry.json`에 새 개념 ID를 합칩니다.

## 출처와 인용

- 원자료: 「제5장 프롬프트 엔지니어링 활용 — 창업 업종분석: 카페·패션몰」 강의용 교안
- 인용 예: 안상선 (2026). 프롬프트로 창업 장부 미리 써 보기 — 카페·패션몰 업종분석. AI 연구실 해설 대시보드 05, v1.0.
- BibTeX·RIS는 각 페이지 맨 아래 **온톨로지·서지 꾸러미**에서 복사할 수 있습니다.

## 크레딧

- 캐릭터: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (캐릭터 팩 @ `ea5da3f`)
- 제작 도구: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 스킬
- 표지·배경·장면 그림: Genspark로 생성
- 글꼴: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## 라이선스

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
아직 정하지 않았습니다. 정해지기 전까지 모든 권리는 저자에게 있습니다. 네 캐릭터의 권리는 캐릭터 저장소의 안내를 따릅니다.

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://<계정>.github.io/<저장소 이름>/`.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://<계정>.github.io/<저장소 이름>/`.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. Через некоторое время оглавление откроется по адресу `https://<계정>.github.io/<저장소 이름>/`.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://<계정>.github.io/<저장소 이름>/`.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://<계정>.github.io/<저장소 이름>/`.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="en"></a>

# Generative AI Strategy — AI Lab Explainer

A series that turns the lecture **"Generative AI Strategy"** handout into one interactive explainer page per chapter.
Four characters — the Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot — guide you through it, and you check the content yourself with calculators, showdowns, and check quizzes.

By Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_05.webp)

## Language

This series is available in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, it switches to that language edition. If you arrive via a translated URL, it opens as is.
- Append `?lang=en` (and so on) to the URL to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 5 | [Writing a startup ledger in advance with prompts — cafe and fashion-mall industry analysis](05_startup_prompt.en.html) | Five-step flow (validation → market → KPI → profit-and-loss → branding), fashion-mall conversion funnel and sensitivity, 7-step cafe profit-and-loss, RTP-ASK-FC eight elements, 7-step problem decomposition |

See the full table of contents at [`index.html`](index.en.html).

### Chapter 5 page structure

- **Five-rung ladder:** ① parallel validation → ② conversion funnel and sensitivity → ③ 7-step cafe → ④ RTP-ASK-FC prompt builder → ⑤ problem decomposition and branding
- **Showdown:** Where to spend the same 5 million won a month — reducing payment friction (Fruit Fly Researcher) or increasing ad spend (AbaBot)? The criterion is the increase in monthly profit.
- **Check quiz:** 12 items (3 calculation items)
- **Knowledge index & package:** 77 concepts · 98 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All calculator defaults are **example values**. Some come from the example in lecture table 5-5, and the rest were chosen for illustration. They are not real commercial-area or mall data and should not be used as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Each explainer page is **complete in a single file**. Graphics, characters, and knowledge graph data are all embedded in the HTML, so you can download it and open it by double-clicking. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository's **Settings → Pages**, set *Source* to `Deploy from a branch`, branch to `main`, and folder to `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### One thing to change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, replace it in the two files below.

| Files | Now | Value to replace |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same URL |

The package's concept IDs currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g. `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html`, then change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **Page list** table in this README.
5. Place that chapter's spec and prompt in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for "Chapter 5 Applying Prompt Engineering — Startup Industry Analysis: Cafés and Fashion Malls"
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene art: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The characters' rights follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 —— AI 实验室解说

这是将讲座 **「生成式 AI 应用策略」** 讲义逐章改编成交互式解说页面的系列。
博士 · 助手（Haru）· 果蝇研究员 · 算盘宝四个角色主持，你可以通过计算器、对决和确认测验直接检验内容。

撰稿 · 安尚善（M-Robo 株式会社代表）· Ahn Sangsun

![封面](og_05.webp)

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，将自动切换到对应语言版本。通过译文地址进入时则保持不变。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接打开 |
|---|---|---|
| 한국어 | `index.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接打开](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 5 章 | [用提示词预先写出创业账本 —— 咖啡馆·服装电商行业分析](05_startup_prompt.zh.html) | 五步流程（验证→市场→KPI→损益→品牌化），服装电商转化漏斗与敏感度，咖啡馆七步损益，RTP-ASK-FC 八要素，问题分解七步 |

完整目录请见 [`index.html`](index.zh.html)。

### 第 5 章页面结构

- **阶梯五格：** ① 并行验证 → ② 转化漏斗·敏感度 → ③ 咖啡馆七步 → ④ RTP-ASK-FC 提示词组装器 → ⑤ 问题分解·品牌化
- **对决：** 同样的月度 500 万元，用于减少支付摩擦（果蝇研究员）还是增加广告（算盘宝）。判定标准为月利润增加值
- **确认测验：** 12 题（其中 3 题为计算题）
- **知识索引·数据包：** 77 个概念 · 98 条关系。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载

> 计算器的默认值全部为 **示例值**。部分取自讲义表 5-5，其余为便于说明而设定的数值。它们并非实际商圈或商城数据，请勿作为创业判断的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解说页面是 **单个文件即可完整运行**。图片、角色和知识图谱数据全部嵌入 HTML，下载后双击即可打开。离线时仅网页字体会切换为系统字体。

## 通过 GitHub Pages 发布

1. 将此文件夹的内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后，目录会在 `https://<계정>.github.io/<저장소 이름>/` 打开。

### 发布后需要改一次的内容

要让 SNS 分享预览抓取图片，`og:image` 必须是完整网址。公开网址确定后，请在下面两个文件中修改。

| 文件 | 当前 | 需替换的值 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同一行 | 同一网址 |

资料包的概念 ID 目前使用 `urn:lab:` 前缀。公开网址确定后可以修改（参见 `docs/KG_00_registry.json`）。

## 添加新章节

1. 以 `NN_slug.html` 文件名上传解说页面（例如 `06_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）和 `og_NN.webp`（1200×630）。
3. 在 `index.html` 的目录中复制一张卡片并修改链接、标题和缩略图。章节编号只写在目录卡片中。
4. 在本 README 的 **页面列表** 表格中添加一行。
5. 将该章的规格书和指令文件放入 `docs/`，并把新的概念 ID 合并到 `KG_00_registry.json`。

## 来源与引用

- 原始资料：《第5章 提示工程应用 — 创业行业分析：咖啡店·时尚电商》授课讲义
- 引用示例：安相善 (2026). 用提示词预先撰写创业账本 — 咖啡店·时尚电商行业分析. AI 实验室解说仪表板 05, v1.0.
- BibTeX·RIS 可从每个页面底部的 **本体·文献包** 复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 @ `ea5da3f`）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面、背景和场景插图：使用 Genspark 生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可证

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定之前，所有权利归作者所有。四个角色的权利遵循角色仓库中的说明。

---

<a id="ja"></a>

# 生成系AIの活用戦略 — AI研究室 解説

講義**「生成系AIの活用戦略」**の教案を、章ごとに一つのインタラクティブ解説ページにまとめたシリーズです。
博士・助手（ハル）・ショウジョウバエ研究員・アバボットの四人のキャラクターが進行し、計算機と対決、確認クイズで内容を直接確かめます。

文 · 安相善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_05.webp)

## 言語

このシリーズは韓国語の原本と外国語版6言語で読めます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動します。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析](05_startup_prompt.ja.html) | 5段階の流れ（検証→市場→KPI→損益→ブランディング）、ファッションモールの転換ファネルと感度、カフェの7段階損益、RTP-ASK-FCの8要素、課題分解の7段階 |

全体の目次は [`index.html`](index.ja.html) で見られます。

### 第5章のページ構成

- **はしご五段:** ① 並列検証 → ② 転換ファネル・感度 → ③ カフェ7段階 → ④ RTP-ASK-FC プロンプト組立機 → ⑤ 課題分解・ブランディング
- **対決:** 同じ月500万円を、決済の摩擦を減らすこと（ショウジョウバエ研究員）と広告の増額（アバボット）のどちらに使うか。判定基準は月利益の増加分
- **確認クイズ:** 12問（計算問題3問）
- **知識索引・パッケージ:** 概念77件・関係98件。JSON・JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS を ZIP 一つでダウンロード

> 計算機の既定値はすべて**例示値**です。一部は教案の表5-5の例で、残りは説明用に定めた値です。実際の商圏やショッピングモールのデータではないため、起業判断の根拠にはしないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

解説ページは**ファイル一つで完結**します。絵とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがない場合、Web フォントだけがシステムフォントに変わります。

## GitHub Pages で公開する

1. このフォルダの中身をリポジトリの一番上（root）に置きます。
2. リポジトリの **Settings → Pages** で、*Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に設定します。
3. しばらくすると、`https://<계정>.github.io/<저장소 이름>/`で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューで画像を表示させるには、`og:image`が完全なURLである必要があります。公開先のURLが決まったら、下の2つのファイルで書き換えてください。

| ファイル | 現在 | 置き換える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | 同じ行 | 同じURL |

パッケージの概念IDは現在`urn:lab:`の接頭辞を使っています。公開URLが決まったら変更できます（`docs/KG_00_registry.json`を参照）。

## 新しい章を追加する

1. `NN_slug.html`の名前で解説ページをアップロードします（例：`06_xxx.html`）。
2. `thumb_NN.webp`（600×400）と`og_NN.webp`（1200×630）を一緒にアップロードします。
3. `index.html`の目次にカードを1つコピーして貼り付け、リンク・タイトル・サムネイルを書き換えます。章番号は目次カードにだけ書きます。
4. このREADMEの**ページ一覧**表に1行追加します。
5. `docs/`にその章の仕様書・指示文を入れ、`KG_00_registry.json`に新しい概念IDをマージします。

## 出典と引用

- 原資料：「第5章 プロンプトエンジニアリングの活用 — 起業業種分析：カフェ・ファッションモール」講義用テキスト
- 引用例：安相先 (2026). プロンプトで起業の帳簿を先に書いてみる — カフェ・ファッションモールの業種分析. AI研究室 解説ダッシュボード 05, v1.0.
- BibTeX・RISは各ページ最下部の**オントロジー・書誌パッケージ**からコピーできます。

## クレジット

- キャラクター：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック @ `ea5da3f`）
- 制作ツール：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙・背景・場面の絵：Gensparkで生成
- フォント：IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまでのすべての権利は著者にあります。4人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI qoʻllash strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya darsning **«Generativ AI qoʻllash strategiyasi»** qoʻllanmasini har bobi uchun bitta interaktiv tushuntirish sahifasiga koʻchirgan.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot toʻrt qahramon olib boradi; kalkulyator, bellashuv va nazorat savollari orqali mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_05.webp)

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi varianti bilan koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 5-bob | [Prompt bilan biznes daftarini oldindan yuritib koʻrish — kafe va moda sotuvchi sayt tahlili](05_startup_prompt.uz.html) | 5 bosqichli oqim (tekshirish→bozor→KPI→foyda-zarar→brendlash), moda sayti konversiya voronkasi va sezgirligi, kafe 7 bosqichli foyda-zarari, RTP-ASK-FC 8 element, muammoni boʻlish 7 bosqichi |

Toʻliq mundarija: [`index.html`](index.uz.html).

### 5-bob sahifa tuzilmasi

- **Narvonning besh katagi:** ① parallel tekshirish → ② konversiya voronkasi va sezgirlik → ③ kafe 7 bosqich → ④ RTP-ASK-FC prompt yigʻish moslamasi → ⑤ muammoni boʻlish va brendlash
- **Bellashuv:** bir xil oylik 5 mln won — toʻlov ishqalanishini kamaytirishga (Meva pashshasi tadqiqotchisi) yoki reklamani oshirishga (AbaBot) qaysi biriga sarflansin. Hakamlik mezoni — oylik foyda oshishi
- **Nazorat savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 77 ta tushuncha · 98 ta bogʻliqlik. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS bitta ZIP da yuklab olinadi

> Kalkulyatorlarning standart qiymatlari **namunaviy**. Baʼzilari darsning 5-5 jadvalidagi misol, qolganlari tushuntirish uchun belgilangan. Haqiqiy tijorat yoki saytning maʼlumoti emas — biznes qarori uchun asos qilmang.

## Papka tuzilmasi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Tushuntirish sahifasi **bitta fayl bilan toʻliq**: rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida. Yuklab olib ikki marta bossangiz ham ochiladi. Internet boʻlmasa, faqat veb-shrift tizim shrifti bilan almashadi.

## GitHub Pages orqali eʼlon qilish

1. Bu papka mazmunini repozitoriyning ildiziga (root) yuklang.
2. Repozitoriy **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, branch `main`, papka `/ (root)` qilib belgilang.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Eʼlon qilgandan keyin bir marta oʻzgartirish kerak

SNS ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak. Ochiq manzil belgilangach, quyidagi ikki fayldan oʻzgartiring.

| Fayllar | hozir | almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | shu qator | shu manzil |

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasi bilan. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang).

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan joylang (masalan: `06_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga joylang.
3. `index.html` mundarijasiga bitta kartochkani nusxalab qoʻying va havola, sarlavha hamda kichik rasmni almashtiring. Bob raqami faqat mundarija kartochkasiga yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini joylang hamda `KG_00_registry.json` ga yangi tushuncha ID larini birlashtiring.

## Manba va iqtibos

- Asl material: «5-bob. Prompt muhandisligini amalda qoʻllash — startap soha tahlili: kafe va moda doʻkoni» kursining oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan startap buxgalteriyasini oldindan yozib koʻrish — kafe va moda doʻkoni soha tahlili. AI laboratoriyasi tushuntirish paneli 05, v1.0.
- BibTeX va RIS ni har bir sahifaning pastki qismidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami @ `ea5da3f`)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova, fon va sahna rasmlari: Genspark yordamida yaratilgan
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Qahramonlar huquqlari qahramonlar omborining koʻrsatmalariga muvofiq.

---

<a id="ru"></a>

# Стратегия использования генеративного ИИ — Пояснения AI-лаборатории

Серия, в которой материал лекции **«Стратегия использования генеративного ИИ»** перенесён в интерактивную страницу-пояснение на каждую главу.
Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот ведут по содержанию, которое вы проверяете сами с помощью калькуляторов, дуэлей и контрольных квизов.

Автор — Ан Сансун (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_05.webp)

## Язык

Серия доступна на корейском оригинале и на шести иностранных языках.

- Выбор: в меню вверху страницы или в нижнем правом углу через кнопку 🌐 выберите язык. Выбор запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется языковая версия. Если вы зашли по адресу перевода, он откроется сразу.
- Добавьте к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 5 | [Заранее расписываем бизнес-книгу с помощью промпта — анализ бизнеса кафе и модной витрины](05_startup_prompt.ru.html) | Пятишаговая последовательность (проверка→рынок→KPI→прибыль→брендинг), чувствительность воронки модной витрины, 7-шаговая прибыль кафе, 8 элементов RTP-ASK-FC, 7 шагов декомпозиции задачи |

Полное оглавление — на странице [`index.html`](index.ru.html).

### Состав страниц главы 5

- **Пять ступеней лестницы:** ① параллельная проверка → ② воронка и чувствительность → ③ 7 шагов кафе → ④ сборщик промптов RTP-ASK-FC → ⑤ декомпозиция и брендинг
- **Дуэль:** куда потратить 5 млн вон в месяц — на снижение трения при оплате (исследователь-дрозофила) или на рост рекламы (АбаБот). Критерий победы — прирост прибыли в месяц.
- **Контрольный квиз:** 12 вопросов (3 расчётных)
- **Индекс знаний и пакет:** 77 понятий · 98 связей. Скачивание в одном ZIP: JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Все значения калькуляторов по умолчанию — **примерные**. Часть взята из таблицы 5-5 материала, остальные заданы для иллюстрации. Это не реальные данные районов или магазинов, не используйте их как основание для решения о запуске бизнеса.

## Структура папки

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Страница-пояснение **полностью автономна**: рисунки, персонажи и данные графа знаний встроены в HTML. Достаточно скачать и открыть двойным щелчком. Без интернета шрифты заменяются системными.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Что изменить после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом. Когда публичный адрес будет известен, замените его в двух файлах ниже.

| Файлы | Сейчас | Значение для замены |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Та же строка | Тот же адрес |

Идентификаторы понятий пакета сейчас используют префикс `urn:lab:`. Когда публичный адрес будет известен, его можно поменять (см. `docs/KG_00_registry.json`).

## Добавление новой главы

1. Загрузите страницу пояснения под именем `NN_slug.html` (например, `06_xxx.html`).
2. Загрузите вместе `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и замените ссылку, заголовок и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте одну строку в таблицу **Список страниц** этого README.
5. Положите в `docs/` спецификацию и инструкции главы и добавьте новые идентификаторы понятий в `KG_00_registry.json`.

## Источник и цитирование

- Исходный материал: учебный конспект «Глава 5. Применение инженерии промптов — Анализ отраслей для открытия бизнеса: кафе и интернет-магазин одежды»
- Пример цитирования: Ан Сансон (2026). Заранее составить бухгалтерию стартапа с помощью промптов — анализ отраслей: кафе и интернет-магазин одежды. Пояснения AI-лаборатории, панель 05, v1.0.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу каждой страницы.

## Благодарности

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей @ `ea5da3f`)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка, фоны и иллюстрации сцен: созданы в Genspark
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её выбора все права принадлежат автору. Права на персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược sử dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Loạt bài này chuyển giáo án **"Chiến lược sử dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua máy tính, đối đầu và quiz kiểm tra.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_05.webp)

## Ngôn ngữ

Loạt bài này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch05/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 5 | [Thử lập sổ khởi nghiệp bằng prompt — phân tích ngành cà phê·thời trang](05_startup_prompt.vi.html) | Luồng 5 bước (kiểm chứng→thị trường→KPI→lãi lỗ→thương hiệu), phễu chuyển đổi cửa hàng thời trang và độ nhạy, lãi lỗ 7 bước quán cà phê, 8 yếu tố RTP-ASK-FC, phân tích vấn đề 7 bước |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 5

- **Năm bậc thang:** ① Kiểm chứng song song → ② Phễu chuyển đổi·độ nhạy → ③ Quán cà phê 7 bước → ④ Bộ lắp ráp prompt RTP-ASK-FC → ⑤ Phân tích vấn đề·thương hiệu
- **Đối đầu:** Cùng 5 triệu won mỗi tháng, nên dùng vào giảm ma sát thanh toán (Nhà nghiên cứu Ruồi giấm) hay tăng ngân sách quảng cáo (AbaBot)? Tiêu chí phán quyết là mức tăng lợi nhuận hằng tháng.
- **Quiz kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức·gói:** 77 khái niệm · 98 quan hệ. Tải về một ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Mọi giá trị mặc định của máy tính đều là **giá trị ví dụ**. Một phần lấy từ bảng 5-5 của giáo án, phần còn lại đặt để minh họa. Không phải dữ liệu thương quyền hay cửa hàng thực tế, đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 05_startup_prompt.html     # 제5장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_05_960.webp          # 목차 표지 그림
├── thumb_05.webp              # 목차 카드 썸네일 (600×400)
├── og_05.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_05_startup_prompt.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_05_startup_prompt.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML nên chỉ cần tải về và nhấp đúp là mở. Không có mạng thì chỉ phông web đổi sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên thư mục gốc (root) của kho lưu trữ.
2. Trong **Settings → Pages** của kho, đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. 잠시 뒤 `https://<계정>.github.io/<저장소 이름>/`에서 목차가 열립니다.

### Một việc cần đổi sau khi công khai

For the SNS share preview to pick up the image, `og:image` must be a full URL. Once the public address is set, change it in the two files below.

| Tệp | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_05.webp">` | `https://<계정>.github.io/<저장소 이름>/og_05.webp` |
| `05_startup_prompt.html` | Same line | Same address |

The concept IDs in the bundle currently use the `urn:lab:` prefix. Once the public address is set, you can change it (see `docs/KG_00_registry.json`).

## Adding a new chapter

1. Upload the explainer page as `NN_slug.html` (e.g., `06_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the TOC card.
4. Add one row to the **page list** table in this README.
5. Put that chapter's spec and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Source and citation

- Source material: lecture handout for 「Chapter 5 Prompt Engineering Applications — Startup Industry Analysis: Cafés and Fashion Malls」
- Citation example: Ahn Sangsun (2026). Sketching a startup ledger with prompts — industry analysis of cafés and fashion malls. AI Lab Explainer Dashboard 05, v1.0.
- BibTeX and RIS can be copied from **Ontology & bibliography bundle** at the bottom of each page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack @ `ea5da3f`)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover, background, and scene images: generated with Genspark
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.
