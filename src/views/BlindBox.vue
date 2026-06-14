<template>
  <div class="blindbox-page">
    <div class="page-header">
      <h2>🎁 短信盲盒</h2>
      <p>随机抽取一条高情绪价值短信，猜猜它背后的故事</p>
    </div>

    <div v-if="!currentBox" class="empty-box card">
      <div class="box-illustration">🎁</div>
      <h3>准备好拆盲盒了吗？</h3>
      <p class="subtitle">从被识别为"情书级"的对话中，随机抽取一条短信</p>
      <button class="btn btn-primary big-btn" @click="drawNewBox">
        ✨ 抽一条短信
      </button>
    </div>

    <div v-else class="box-container">
      <div class="box-actions">
        <button class="btn btn-secondary" @click="drawNewBox">
          🎲 换一条
        </button>
        <span class="box-counter">第 {{ drawCount }} 次抽取</span>
      </div>

      <div class="message-card card">
        <div class="message-header">
          <span class="message-type" :class="currentBox.message.isSent ? 'sent' : 'received'">
            {{ currentBox.message.isSent ? '📤 发出' : '📥 收到' }}
          </span>
          <span class="message-tags">
            <span
              v-for="tag in currentBox.message.highlights"
              :key="tag.type"
              class="tag"
              :class="'tag-' + tag.type"
            >
              {{ tag.text }}
            </span>
          </span>
        </div>

        <div class="blind-message">
          <div class="quote-mark left">"</div>
          <p class="message-body">{{ currentBox.message.body }}</p>
          <div class="quote-mark right">"</div>
        </div>

        <div class="hint-row" v-if="!revealed">
          <span class="hint-icon">💭</span>
          <span class="hint-text">上下文已隐藏，发挥你的想象力猜猜看！</span>
        </div>
      </div>

      <div class="guess-section card" v-if="!revealed">
        <h3>🖊️ 写下你的猜测</h3>
        <textarea
          v-model="userGuess"
          class="guess-textarea"
          placeholder="这条短信是在什么情况下发出/收到的？对方上一条说了什么？接下来又会怎么回复？"
          rows="4"
        ></textarea>
        <div class="guess-actions">
          <span class="char-count">{{ userGuess.length }} / 200</span>
          <button
            class="btn btn-primary"
            :disabled="!userGuess.trim()"
            @click="submitGuess"
          >
            提交猜测并揭晓答案
          </button>
        </div>
      </div>

      <transition name="reveal">
        <div v-if="revealed" class="reveal-section">
          <div class="reveal-header card">
            <div class="reveal-badge">🎉 答案揭晓</div>
            <h3>完整对话</h3>
          </div>

          <div class="conversation-flow card">
            <div
              v-for="msg in currentBox.contextMessages"
              :key="msg.id"
              class="chat-bubble-row"
              :class="{ sent: msg.isSent, received: msg.isReceived, highlight: msg.id === currentBox.message.id }"
            >
              <div class="bubble-avatar">
                {{ msg.isSent ? '👤' : '💑' }}
              </div>
              <div class="bubble-content">
                <div class="bubble">{{ msg.body }}</div>
                <div class="bubble-time">{{ formatDate(msg.date) }}</div>
              </div>
            </div>
          </div>

          <div class="analysis-card card">
            <h3>🔍 识别理由</h3>
            <div class="analysis-tags">
              <span
                v-for="tag in currentBox.conversation.tags"
                :key="tag"
                class="tag"
                :class="getTagClass(tag)"
              >
                #{{ tag }}
              </span>
            </div>
            <div class="analysis-body">
              <div class="analysis-item" v-for="(score, name) in currentBox.conversation.scores" :key="name">
                <span class="score-label">{{ getDetectorName(name) }}</span>
                <div class="score-bar">
                  <div class="score-fill" :style="{ width: Math.min(100, score * 10) + '%' }"></div>
                </div>
                <span class="score-num">{{ score }}</span>
              </div>
            </div>
            <div class="analysis-summary">
              <p>💡 {{ currentBox.analysis }}</p>
            </div>
          </div>

          <div class="user-guess-card card" v-if="userGuess.trim()">
            <h3>📝 你的猜测</h3>
            <p class="user-guess-text">"{{ userGuess }}"</p>
            <div class="guess-feedback">
              <span :class="guessMatch ? 'feedback-good' : 'feedback-fun'">
                {{ guessMatch ? '🎯 猜得很接近！' : '😄 很有想象力的答案！' }}
              </span>
            </div>
          </div>

          <div class="next-action">
            <button class="btn btn-primary big-btn" @click="drawNewBox">
              🎁 再抽一条
            </button>
          </div>
        </div>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { store } from '@/store'
import { generateDemoData } from '@/parsers'
import { findLoveLetters } from '@/detectors'

const drawCount = ref(0)
const currentBox = ref(null)
const revealed = ref(false)
const userGuess = ref('')
const guessMatch = ref(false)

const allLoveLetters = computed(() => {
  if (store.loveLetters.length > 0) {
    return store.loveLetters
  }
  const demoConversations = generateDemoData()
  return findLoveLetters(demoConversations)
})

function drawNewBox() {
  revealed.value = false
  userGuess.value = ''
  guessMatch.value = false
  drawCount.value++

  const letters = allLoveLetters.value
  if (letters.length === 0) return

  const randomLetter = letters[Math.floor(Math.random() * letters.length)]
  const highlightedMsgs = randomLetter.highlightedMessages.filter(
    m => m.highlights && m.highlights.length > 0
  )
  const pool = highlightedMsgs.length > 0 ? highlightedMsgs : randomLetter.highlightedMessages
  const randomMsg = pool[Math.floor(Math.random() * pool.length)]

  const msgIndex = randomLetter.conversation.messages.findIndex(m => m.id === randomMsg.id)
  const contextStart = Math.max(0, msgIndex - 2)
  const contextEnd = Math.min(randomLetter.conversation.messages.length, msgIndex + 3)
  const contextMessages = randomLetter.conversation.messages.slice(contextStart, contextEnd)

  currentBox.value = {
    message: randomMsg,
    conversation: randomLetter,
    contextMessages,
    analysis: generateAnalysis(randomLetter, randomMsg, msgIndex)
  }
}

function generateAnalysis(letter, msg, msgIndex) {
  const reasons = []
  const tags = letter.tags.join('、')

  if (msg.highlights && msg.highlights.length > 0) {
    const hlTypes = msg.highlights.map(h => h.text).join('、')
    reasons.push(`这条消息包含${hlTypes}相关的关键词`)
  }

  if (letter.scores.frequency > 5) {
    reasons.push('两人互动频率高，回复速度快')
  }
  if (letter.scores.cute > 3) {
    reasons.push('对话中使用了撒娇、叠词等亲昵表达')
  }
  if (letter.scores.quarrel > 5) {
    reasons.push('带有强烈的情绪波动，像欢喜冤家')
  }
  if (letter.scores.loveLetter > 5) {
    reasons.push('整体语气温柔暧昧，像在写情书')
  }
  if (letter.scores.keyword > 3) {
    reasons.push('频繁出现思念、爱意等高情绪词')
  }

  if (msgIndex > 0 && msgIndex < letter.conversation.messages.length - 1) {
    reasons.push('前后对话衔接紧密，是双向奔赴的互动')
  }

  if (reasons.length === 0) {
    reasons.push('综合评分显示这段对话情感浓度较高')
  }

  return `这段对话被识别为「${tags || '高情绪价值'}」对话，主要因为：${reasons.join('；')}。`
}

function getDetectorName(name) {
  const map = {
    keyword: '关键词检测',
    frequency: '互动频率',
    loveLetter: '情书指数',
    quarrel: '情绪波动',
    cute: '撒娇可爱度'
  }
  return map[name] || name
}

function getTagClass(tag) {
  if (tag.includes('想念') || tag.includes('思念')) return 'tag-miss'
  if (tag.includes('晚安')) return 'tag-night'
  if (tag.includes('道歉') || tag.includes('对不起')) return 'tag-sorry'
  if (tag.includes('爱意') || tag.includes('双向奔赴')) return 'tag-love'
  if (tag.includes('争吵') || tag.includes('冤家') || tag.includes('情绪')) return 'tag-quarrel'
  if (tag.includes('撒娇') || tag.includes('可爱') || tag.includes('叠字')) return 'tag-cute'
  if (tag.includes('高频') || tag.includes('秒回') || tag.includes('互动')) return 'tag-freq'
  return 'tag'
}

function submitGuess() {
  if (!userGuess.value.trim()) return
  revealed.value = true

  const guess = userGuess.value.toLowerCase()
  const context = currentBox.value.contextMessages.map(m => m.body).join(' ').toLowerCase()
  const keywords = ['想', '爱', '晚安', '对不起', '抱抱', '喜欢', '开心', '难过', '吵架', '约会', '见面']
  let matchCount = 0
  keywords.forEach(kw => {
    if (guess.includes(kw) && context.includes(kw)) matchCount++
  })
  guessMatch.value = matchCount >= 1
}

function formatDate(timestamp) {
  const d = new Date(timestamp)
  const month = d.getMonth() + 1
  const day = d.getDate()
  const hour = d.getHours().toString().padStart(2, '0')
  const minute = d.getMinutes().toString().padStart(2, '0')
  return `${month}/${day} ${hour}:${minute}`
}
</script>

<style scoped>
.blindbox-page {
  max-width: 800px;
  margin: 0 auto;
}

.page-header {
  text-align: center;
  margin-bottom: 2rem;
}

.page-header h2 {
  font-size: 2rem;
  color: var(--love-red);
  margin-bottom: 0.5rem;
}

.page-header p {
  color: var(--text-light);
}

.empty-box {
  text-align: center;
  padding: 4rem 2rem;
}

.box-illustration {
  font-size: 6rem;
  margin-bottom: 1rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.empty-box h3 {
  font-size: 1.5rem;
  color: var(--text-dark);
  margin-bottom: 0.5rem;
}

.empty-box .subtitle {
  color: var(--text-light);
  margin-bottom: 2rem;
}

.big-btn {
  padding: 1rem 2.5rem;
  font-size: 1.1rem;
}

.box-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.box-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.box-counter {
  color: var(--text-light);
  font-size: 0.9rem;
}

.message-card {
  text-align: center;
}

.message-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.message-type {
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.9rem;
}

.message-type.sent {
  background: #ffe5e5;
  color: var(--love-red);
}

.message-type.received {
  background: #f3e5f5;
  color: var(--accent);
}

.message-tags {
  display: flex;
  gap: 0.25rem;
  flex-wrap: wrap;
}

.blind-message {
  position: relative;
  padding: 2rem 1rem;
  margin: 1rem 0;
}

.quote-mark {
  font-size: 4rem;
  color: var(--love-pink);
  opacity: 0.3;
  font-family: Georgia, serif;
  line-height: 1;
  position: absolute;
}

.quote-mark.left {
  top: 0;
  left: 0;
}

.quote-mark.right {
  bottom: -1rem;
  right: 0;
}

.message-body {
  font-size: 1.6rem;
  line-height: 2;
  font-style: italic;
  color: var(--text-dark);
  padding: 0 2rem;
}

.hint-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding-top: 1rem;
  border-top: 2px dashed var(--border);
  color: var(--love-red);
  font-size: 0.95rem;
}

.hint-icon {
  font-size: 1.2rem;
}

.guess-section h3 {
  color: var(--love-red);
  margin-bottom: 1rem;
}

.guess-textarea {
  width: 100%;
  padding: 1rem;
  border: 2px solid var(--border);
  border-radius: 12px;
  font-family: inherit;
  font-size: 1rem;
  resize: vertical;
  transition: border-color 0.3s;
  line-height: 1.6;
}

.guess-textarea:focus {
  outline: none;
  border-color: var(--love-pink);
}

.guess-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
}

.char-count {
  color: var(--text-light);
  font-size: 0.85rem;
}

.reveal-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.reveal-header {
  text-align: center;
  position: relative;
}

.reveal-badge {
  position: absolute;
  top: -10px;
  right: 20px;
  background: linear-gradient(135deg, var(--love-orange), var(--love-red));
  color: white;
  padding: 0.35rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: bold;
  transform: rotate(5deg);
  box-shadow: var(--shadow);
}

.reveal-header h3 {
  color: var(--love-red);
  font-size: 1.3rem;
}

.conversation-flow {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.chat-bubble-row {
  display: flex;
  gap: 0.75rem;
  align-items: flex-start;
}

.chat-bubble-row.sent {
  flex-direction: row-reverse;
}

.chat-bubble-row.highlight .bubble {
  background: linear-gradient(135deg, #fff5f5, #ffe5e5);
  border: 2px solid var(--love-pink);
  position: relative;
}

.chat-bubble-row.highlight .bubble::before {
  content: '📍 盲盒短信';
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--love-pink);
  color: white;
  padding: 0.15rem 0.6rem;
  border-radius: 10px;
  font-size: 0.7rem;
  white-space: nowrap;
}

.bubble-avatar {
  width: 36px;
  height: 36px;
  background: var(--bg-medium);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.bubble-content {
  max-width: 75%;
}

.chat-bubble-row.sent .bubble-content {
  text-align: right;
}

.bubble {
  display: inline-block;
  padding: 0.7rem 1rem;
  border-radius: 16px;
  background: var(--bg-light);
  line-height: 1.5;
}

.chat-bubble-row.sent .bubble {
  background: linear-gradient(135deg, var(--love-red), var(--love-pink));
  color: white;
  border-bottom-right-radius: 4px;
}

.chat-bubble-row.received .bubble {
  border-bottom-left-radius: 4px;
}

.bubble-time {
  font-size: 0.75rem;
  color: var(--text-light);
  margin-top: 0.25rem;
}

.analysis-card h3 {
  color: var(--text-dark);
  margin-bottom: 1rem;
}

.analysis-tags {
  margin-bottom: 1.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.analysis-tags .tag {
  margin: 0 0.5rem 0.5rem 0;
}

.analysis-body {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.analysis-item {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.score-label {
  width: 100px;
  flex-shrink: 0;
  color: var(--text-light);
  font-size: 0.9rem;
}

.score-bar {
  flex: 1;
  height: 8px;
  background: var(--bg-light);
  border-radius: 4px;
  overflow: hidden;
}

.score-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--love-pink), var(--love-red));
  border-radius: 4px;
  transition: width 0.6s ease;
}

.score-num {
  width: 36px;
  text-align: right;
  font-weight: bold;
  color: var(--love-red);
}

.analysis-summary {
  padding-top: 1rem;
  border-top: 1px solid var(--border);
  color: var(--text-dark);
  line-height: 1.8;
}

.user-guess-card h3 {
  color: var(--text-dark);
  margin-bottom: 0.75rem;
}

.user-guess-text {
  font-size: 1.1rem;
  font-style: italic;
  padding: 1rem;
  background: var(--bg-light);
  border-radius: 8px;
  border-left: 3px solid var(--accent);
  line-height: 1.7;
  margin-bottom: 1rem;
}

.guess-feedback {
  font-size: 1rem;
}

.feedback-good {
  color: #2e7d32;
  font-weight: bold;
}

.feedback-fun {
  color: var(--accent);
  font-weight: bold;
}

.next-action {
  text-align: center;
  padding: 1rem 0;
}

.reveal-enter-active {
  animation: revealIn 0.6s ease-out;
}

@keyframes revealIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 600px) {
  .message-body {
    font-size: 1.3rem;
    padding: 0 1rem;
  }

  .quote-mark {
    font-size: 3rem;
  }

  .score-label {
    width: 80px;
    font-size: 0.8rem;
  }
}
</style>
