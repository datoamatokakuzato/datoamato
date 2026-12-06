<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>創作クラスタ キャラクタークイズ</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  padding: 24px 14px;
  min-height: 100vh;
  display: grid;
  place-items: center;
  background: #f3f4f8;
  color: #292d3a;
  font-family: system-ui, sans-serif;
}

main {
  width: min(100%, 620px);
  background: white;
  padding: 28px 22px;
  border-radius: 16px;
  box-shadow: 0 5px 24px #20243a12;
}

h1 { font-size: 1.45rem; }

p { line-height: 1.7; }

.muted {
  color: #737887;
  font-size: .92rem;
}

button, input {
  width: 100%;
  font: inherit;
  border-radius: 9px;
  padding: 12px;
}

button {
  border: 0;
  background: #5968a8;
  color: white;
  cursor: pointer;
  margin-top: 12px;
}

button:disabled {
  opacity: .45;
  cursor: default;
}

input {
  border: 1px solid #cfd3df;
  margin-top: 8px;
}

.choice {
  text-align: left;
  background: #f1f2f7;
  color: #292d3a;
  border: 1px solid #e0e2eb;
  margin-top: 8px;
}

.choice.selected {
  border: 2px solid #5968a8;
  background: #f0f2ff;
}

.question {
  margin: 18px 0;
  padding: 18px;
  border-radius: 10px;
  background: #f3f4f8;
  font-size: 1.12rem;
  font-weight: 650;
  white-space: pre-wrap;
}

.result {
  margin-top: 16px;
  padding: 14px;
  background: #eef4ee;
  border-radius: 9px;
}

.result.wrong {
  background: #fdf0f0;
}

.hidden { display: none; }

.topline {
  display: flex;
  justify-content: space-between;
  color: #737887;
  font-size: .9rem;
}

.candidate { margin-top: 7px; }

.candidate small {
  display: block;
  color: #737887;
  font-weight: 400;
}
</style>
</head>

<body>
<main>

<section id="start">
  <h1>創作クラスタ キャラクタークイズ</h1>
  <p class="muted">全10問。何問正解できるかな？</p>
  <button id="startButton">クイズに挑戦！</button>
</section>

<section id="play" class="hidden">
  <div class="topline">
    <span id="progress"></span>
    <span id="liveScore"></span>
  </div>

  <div id="question" class="question"></div>

  <p class="muted">
    キャラクター名・読み・愛称で検索して、答えを選んでください。
  </p>

  <input id="search" type="text" placeholder="例：なぎ">

  <div id="candidates"></div>

  <button id="answerButton" disabled>回答する</button>

  <div id="feedback" aria-live="polite"></div>

  <button id="nextButton" class="hidden">次の問題へ</button>
</section>

<section id="finish" class="hidden">
  <h1>クイズ終了！</h1>
  <p id="finalScore" style="font-size:1.35rem;font-weight:700"></p>
  <p id="comment" class="muted"></p>
  <button id="retryButton">もう一度挑戦する</button>
</section>

</main>

<script>

// ======================================
// キャラクター登録
// ======================================

const characters = [
  {
    id: "c001",
    name: "日限 凪",
    author: "打倒甘党角砂糖",
    profile: "ツンデレな弱い少年",
    aliases: ["なぎ", "凪", "ひぎり"]
  },
  {
    id: "c002",
    name: "姶良 空雨",
    author: "打倒甘党角砂糖",
    profile: "元気で明るい可愛い少年",
    aliases: ["あいら", "空雨", "くう"]
  },
  {
    id: "c003",
    name: "松寿丸",
    author: "猫派の平成歴女",
    profile: "元人間の狐のおじいちゃん",
    aliases: ["しょうじゅまる", "松寿丸", "まつじゅまる"]
  },   
  {
    id: "c004",
    name: "篠目",
    author: "猫派の平成歴女",
    profile: "松寿丸の従者のお兄さん",
    aliases: ["ささめ", "篠目"]
  },
  {
    id: "c005",
    name: "宵宮 亜霊",
    author: "Array",
    profile: "幽霊の亜種な敬語ピアス",
    aliases: ["あれい", "亜霊", "よいみや"]
  }, 
  {
    id: "c006",
    name: "鬼灯",
    author: "Array",
    profile: "胡散臭い貧乏隠れ不憫お兄さん",
    aliases: ["ほおずき", "鬼灯", "きとう"]
  },    
  {
    id: "c007",
    name: "桜野 梨々香",
    author: "桜野",
    profile: "大人しめで暗い虐められ高校生",
    aliases: ["梨々香", "りりか", "さくらの"]
  },
  {
    id: "c008",
    name: "森野 木葉",
    author: "sky",
    profile: "普通じゃないくらいに普通な女の子",
    aliases: ["木葉", "このは", "きのは", "もりの"]
  },
  {
    id: "c009",
    name: "雪 紺白",
    author: "sky",
    profile: "普通じゃないくらいに普通な女の子",
    aliases: ["紺白", "こんしろ", "こはく", "すすぎ"]
  },
  {
    id: "c010",
    name: "依乃日　曙",
    author: "yuino",
    profile: "人懐っこい双子の片割れ",
    aliases: ["曙", "あけぼの", "いのひ"]
  },
  {
    id: "c011",
    name: "依乃日 宵",
    author: "yuino",
    profile: "人見知りな双子の片割れ",
    aliases: ["宵", "よい", "いのひ"]
  },
  {
    id: "c012",
    name: "恋狐",
    author: "そらのねこ",
    profile: "人間嫌いな正義感がつよいツンデレ",
    aliases: ["恋狐", "ここ", "こいきつね"]
  },
  {
    id: "c013",
    name: "糸巻 蚕",
    author: "桜野",
    profile: "ミステリアスに見せかけたストーカー",
    aliases: ["糸巻", "蚕", "かいこ", "いとまき"]
  },
  {
    id: "c014",
    name: "昂揚 椛",
    author: "桜野",
    profile: "明るくて口の悪い別人格",
    aliases: ["こうよう", "もみじ", "昂揚", "もみじ"]
  },
  {
    id: "c015",
    name: "青海 ハク",
    author: "yuino",
    profile: "医師の少年",
    aliases: ["あおうみ", "青海", "はく", "ハク"]
  },
  {
    id: "c016",
    name: "白霊",
    author: "そらのねこ",
    profile: "愛情不足上級幽霊",
    aliases: ["はれ", "白霊", "しろれい"]
  },
  {
    id: "c017",
    name: "如月 葉月",
    author: "桜野",
    profile: "二郎系ラーメン愛好家系ギャル残念美人",
    aliases: ["きさらぎ", "如月", "はずき", "はづき", "葉月"]
  },
  {
    id: "c018",
    name: "レスト・カイング",
    author: "打倒甘党角砂糖",
    profile: "次期魔王候補の生意気なガキ",
    aliases: ["れすと", "レスト", "かいんぐ", "カイング"]
  }
];

// ======================================
// 問題登録
// 10問以上登録してください。
// ======================================

const questions = [
  { text: "「…別に。お前のためじゃないし。勘違いしないでよ」", characterId: "c001" },
  { text: "「えへへ～っ！ボクもねっ！大好きだよ～～っ！！」", characterId: "c002" },
  { text: "「なんじゃなんじゃ皆して楽しそうじゃのぉ」", characterId: "c003" },
  { text: "「ひどいですね！ 泣きますよ？ 十六歳が泣いてる姿見たくないでしょう？」", characterId: "c005" },
  { text: "「死なないといいね〜。生きるに賭けてあげようか？ 損させないでね」", characterId: "c006" },
  { text: "「大人、ですか 僕は精神が子供で止まったままの人間ですよ」", characterId: "c007" },
  { text: "「わっ、えっと、その、また、お話ししましょう！です…………………」", characterId: "c0011" },
  { text: "「平和が1番、でしょ？」", characterId: "c008" },
  { text: "「ふふ、もうすぐ冬だよねぇ、嬉しいな」", characterId: "c009" },
  { text: "「出来損ないは外をまともに歩くことすらできないんですね。せめて手でも繋ぎますか」", characterId: "c010" },
  { text: "「⋯貴方たち人間のせいで、全部、全部、壊れたの。」", characterId: "c012" },
  { text: "「あいつより俺の方があの人のそばにいるべきです」", characterId: "c013" },
  { text: "「なんやこのクソガキ」", characterId: "c014" },
  { text: "「怒る、した。許す、しない」", characterId: "c015" },
  { text: "「今日はありがとー！じゃぁねーっ！⋯ﾁｯ」", characterId: "c016" },
  { text: "「次回！【OCの名前】死す、デュエルスタンバイッ！」", characterId: "c017" },
  { text: "「お前落ち込みすぎじゃね？悩んでる暇あったら改善しろよー」", characterId: "c018" },
  { text: "「…お前さ。僕のためにわざわざこんな危ないことしないでよ」", characterId: "c001" }
];

// ======================================
// 基本設定
// ======================================

const $ = id => document.getElementById(id);

let quizQuestions = [];
let questionIndex = 0;
let score = 0;
let selectedId = "";
let answered = false;

const QUIZ_COUNT = 10;

// ======================================
// データ確認
// ======================================

function validateData() {
  const ids = characters.map(c => c.id);

  if (ids.some(id => !id) || new Set(ids).size !== ids.length) {
    alert("キャラクターIDに空欄または重複があります。");
    return false;
  }

  const validIds = new Set(ids);

  const validQuestions = questions.filter(q =>
    q &&
    typeof q.text === "string" &&
    q.text.trim() &&
    validIds.has(q.characterId)
  );

  if (validQuestions.length < QUIZ_COUNT) {
    alert("有効な問題が10問以上必要です。\n問題文とcharacterIdを確認してください。");
    return false;
  }

  return validQuestions;
}

// ======================================
// 共通処理
// ======================================

function shuffle(items) {
  const copy = [...items];

  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [copy[i], copy[j]] = [copy[j], copy[i]];
  }

  return copy;
}

function normalize(value) {
  return String(value ?? "")
    .toLowerCase()
    .replace(/[\u30a1-\u30f6]/g, m => String.fromCharCode(m.charCodeAt(0) - 0x60))
    .replace(/[  \t・ー\-＿_]/g, "");
}

// ======================================
// キャラクター検索
// ======================================

function findMatches(query) {
  const q = normalize(query);

  if (!q) return [];

  return characters.filter(c => {
    const terms = [c.name, ...(c.aliases || [])]
      .map(normalize)
      .filter(Boolean);

    return terms.some(term =>
      term.includes(q) || q.includes(term)
    );
  }).slice(0, 10);
}

// ======================================
// 候補表示
// ======================================

function showCandidates() {
  selectedId = "";
  $("answerButton").disabled = true;

  const area = $("candidates");
  area.replaceChildren();

  const query = $("search").value.trim();

  if (!query) return;

  const matches = findMatches(query);

  if (!matches.length) {
    const message = document.createElement("p");
    message.className = "muted";
    message.textContent = "見つかりませんでした。";
    area.appendChild(message);
    return;
  }

  matches.forEach(c => {
    const button = document.createElement("button");
    button.className = "choice candidate";
    button.type = "button";

    const name = document.createElement("strong");
    name.textContent = c.name;

    const info = document.createElement("small");
    info.textContent = `作者：${c.author} ${c.profile}`;

    button.append(name, info);

    button.addEventListener("click", () => {
      selectedId = c.id;

      area.querySelectorAll("button").forEach(b => {
        b.classList.remove("selected");
      });

      button.classList.add("selected");
      $("answerButton").disabled = false;
    });

    area.appendChild(button);
  });
}

// ======================================
// 問題表示
// ======================================

function showQuestion() {
  selectedId = "";
  answered = false;

  $("search").value = "";
  $("search").disabled = false;

  $("candidates").replaceChildren();
  $("feedback").replaceChildren();

  $("answerButton").disabled = true;
  $("answerButton").classList.remove("hidden");

  $("nextButton").classList.add("hidden");

  $("progress").textContent =
    `第${questionIndex + 1}問 / ${quizQuestions.length}問`;

  $("liveScore").textContent = `正解 ${score}問`;

  $("question").textContent =
    quizQuestions[questionIndex].text;
}

// ======================================
// クイズ開始
// ======================================

function startQuiz() {
  const validQuestions = validateData();

  if (!validQuestions) return;

  quizQuestions = shuffle(validQuestions).slice(0, QUIZ_COUNT);

  questionIndex = 0;
  score = 0;

  $("start").classList.add("hidden");
  $("finish").classList.add("hidden");
  $("play").classList.remove("hidden");

  showQuestion();
}

// ======================================
// 回答処理
// ======================================

function submitAnswer() {
  if (answered || !selectedId) return;

  answered = true;

  const q = quizQuestions[questionIndex];
  const correct = selectedId === q.characterId;

  const answerCharacter =
    characters.find(c => c.id === q.characterId);

  if (correct) score++;

  $("liveScore").textContent = `正解 ${score}問`;

  const result = document.createElement("div");
  result.className = correct ? "result" : "result wrong";

  const status = document.createElement("strong");
  status.textContent = correct ? "正解！" : "不正解…";

  const answer = document.createElement("p");
  answer.textContent = `正解は「${answerCharacter.name}」でした。`;

  result.append(status, answer);
  $("feedback").replaceChildren(result);

  $("answerButton").classList.add("hidden");
  $("nextButton").classList.remove("hidden");

  $("search").disabled = true;

  $("candidates").querySelectorAll("button").forEach(b => {
    b.disabled = true;
  });
}

// ======================================
// 次の問題・結果表示
// ======================================

function nextQuestion() {
  if (!answered) return;

  questionIndex++;

  if (questionIndex >= quizQuestions.length) {
    $("play").classList.add("hidden");
    $("finish").classList.remove("hidden");

    $("finalScore").textContent =
      `${quizQuestions.length}問中 ${score}問正解！`;

    $("comment").textContent =
      score === 10 ? "全問正解！お見事！" :
      score >= 7 ? "かなり詳しい！" :
      score >= 4 ? "なかなかの成績！" :
      "これからもっと覚えていこう！";

    return;
  }

  showQuestion();
}

// ======================================
// ボタン・入力イベント
// ======================================

$("startButton").addEventListener("click", startQuiz);
$("retryButton").addEventListener("click", startQuiz);

$("search").addEventListener("input", showCandidates);

$("answerButton").addEventListener("click", submitAnswer);

$("nextButton").addEventListener("click", nextQuestion);

</script>
</body>
</html>
