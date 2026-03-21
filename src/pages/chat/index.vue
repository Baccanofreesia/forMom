<script setup lang="ts">
import { ref, computed, nextTick, onMounted } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

declare const wx: any

type Role = 'agent' | 'user'
type Message = {
  id: string
  role: Role
  content: string
  time: number
  loading?: boolean
}

const userId = 'mama_001'
const conversationId = ref<string | null>(null)

const messages = ref<Message[]>([])
const inputValue = ref('')
const topic = ref('')
const isRecording = ref(false)
const keyboardHeight = ref(0)
const scrollIntoView = ref('')
const bottomAnchorId = ref('bottom-0')

const quickChips = ref(['帮我写文案', '看定价建议', '记录这件作品'])
const chipsVisible = ref(true)
const chipsPendingClear = ref(false)

const canSend = computed(() => inputValue.value.trim().length > 0)

const micSvg =
  'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="2" width="6" height="12" rx="3"/><path d="M5 10v2a7 7 0 0 0 14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg>'
const sendSvg =
  'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>'

let recorderManager: any = null

const createId = () => `${Date.now()}-${Math.floor(Math.random() * 1000)}`

const formatTime = (ts: number) => {
  const date = new Date(ts)
  const hh = `${date.getHours()}`.padStart(2, '0')
  const mm = `${date.getMinutes()}`.padStart(2, '0')
  return `${hh}:${mm}`
}

const shouldShowTime = (index: number) => {
  if (index === 0) return true
  const current = messages.value[index]
  const prev = messages.value[index - 1]
  return current.time - prev.time >= 5 * 60 * 1000
}

const scrollToBottom = () => {
  nextTick(() => {
    bottomAnchorId.value = `bottom-${Date.now()}`
    scrollIntoView.value = bottomAnchorId.value
  })
}

const appendMessage = (message: Message) => {
  messages.value.push(message)
  scrollToBottom()
}

const replaceLoading = (id: string, content: string) => {
  const index = messages.value.findIndex(item => item.id === id)
  if (index === -1) return
  messages.value[index] = {
    ...messages.value[index],
    content,
    loading: false,
    time: Date.now()
  }
  scrollToBottom()
}

const mockSendMessage = (_content: string, _cid: string | null, _uid: string) => {
  return new Promise<string>(resolve => {
    setTimeout(() => {
      resolve('收到！我来帮你想想 🌸')
    }, 2000)
  })
}

const sendMessage = async (preset?: string, fromTopic = false) => {
  const text = (preset ?? inputValue.value).trim()
  if (!text) return

  if (!fromTopic) {
    inputValue.value = ''
  }

  appendMessage({
    id: createId(),
    role: 'user',
    content: text,
    time: Date.now()
  })

  const loadingId = createId()
  appendMessage({
    id: loadingId,
    role: 'agent',
    content: '',
    time: Date.now(),
    loading: true
  })

  if (chipsVisible.value) {
    chipsPendingClear.value = true
  }

  try {
    const reply = await mockSendMessage(text, conversationId.value, userId)
    if (!conversationId.value) {
      conversationId.value = 'mock-conversation'
      uni.setStorageSync('conversationId', conversationId.value)
    }
    replaceLoading(loadingId, reply)
  } catch (error) {
    replaceLoading(loadingId, '巧手暂时不在，稍后再试 🙏')
  } finally {
    if (chipsPendingClear.value) {
      chipsVisible.value = false
      chipsPendingClear.value = false
    }
  }
}

const handleSendTap = () => {
  sendMessage()
}

const handleChipTap = (chip: string) => {
  sendMessage(chip)
}

const handleKeyboardHeightChange = (event: any) => {
  keyboardHeight.value = event?.detail?.height || 0
  scrollToBottom()
}

const handleVoiceFile = (tempFilePath: string) => {
  if (!tempFilePath) return
  setTimeout(() => {
    inputValue.value = '语音识别结果'
  }, 800)
}

const startRecording = () => {
  if (!recorderManager) return
  recorderManager.start({ duration: 60000, format: 'mp3' })
}

const stopRecording = () => {
  if (!recorderManager) return
  recorderManager.stop()
}

const goBack = () => {
  uni.navigateBack({ delta: 1 })
}

const initWelcome = () => {
  messages.value = [
    {
      id: createId(),
      role: 'agent',
      content: '你好！今天想做什么手工，或者有什么想聊的？',
      time: Date.now()
    }
  ]
}

onLoad(options => {
  initWelcome()
  const storedConversation = uni.getStorageSync('conversationId')
  conversationId.value = storedConversation || null

  if (options?.topic) {
    topic.value = decodeURIComponent(options.topic)
    sendMessage(`我想了解一下：${topic.value}`, true)
  }
})

onMounted(() => {
  if (typeof wx === 'undefined' || !wx.getRecorderManager) return
  recorderManager = wx.getRecorderManager()
  recorderManager.onStart(() => {
    isRecording.value = true
  })
  recorderManager.onStop((res: any) => {
    isRecording.value = false
    handleVoiceFile(res?.tempFilePath)
  })
  recorderManager.onError(() => {
    isRecording.value = false
  })
})

const inputBarStyle = computed(() => {
  if (keyboardHeight.value <= 0) return ''
  return `transform: translateY(-${keyboardHeight.value}px);`
})
</script>

<template>
  <view class="page">

    <!-- 顶部导航 -->
    <view class="nav-wrapper">
      <view class="status-bar" />
      <view class="nav-bar">
        <view class="nav-left" @tap="goBack">
          <text class="back-arrow">‹</text>
        </view>
        <view class="nav-center">
          <view class="agent-avatar">
            <text class="agent-emoji">🪡</text>
          </view>
          <view class="agent-info">
            <text class="agent-name">巧手</text>
            <view class="agent-status">
              <view class="status-dot" />
              <text class="status-text">在线</text>
            </view>
          </view>
        </view>
        <view class="nav-right" />
      </view>
    </view>

    <!-- 消息区 -->
    <view class="content">
      <scroll-view
        class="message-list"
        scroll-y
        :scroll-into-view="scrollIntoView"
        :scroll-with-animation="true"
      >
        <view
          v-for="(message, index) in messages"
          :key="message.id"
          class="message-block"
        >
          <view v-if="shouldShowTime(index)" class="time-row">
            <text class="time-text">{{ formatTime(message.time) }}</text>
          </view>
          <view
            class="message-row"
            :class="message.role === 'user' ? 'row-user' : 'row-agent'"
          >
            <view
              class="avatar"
              :class="message.role === 'user' ? 'avatar-user' : 'avatar-agent'"
            >
              <text class="avatar-emoji">{{ message.role === 'user' ? '👩' : '🪡' }}</text>
            </view>
            <view
              class="bubble"
              :class="message.role === 'user' ? 'bubble-user' : 'bubble-agent'"
            >
              <view v-if="message.loading" class="typing">
                <view class="dot dot1" />
                <view class="dot dot2" />
                <view class="dot dot3" />
              </view>
              <text v-else class="bubble-text">{{ message.content }}</text>
            </view>
          </view>
        </view>

        <!-- 快捷回复 -->
        <view v-if="chipsVisible" class="chips-area">
          <view class="chips-row">
            <view
              v-for="chip in quickChips"
              :key="chip"
              class="chip"
              @tap="handleChipTap(chip)"
            >
              <text class="chip-text">{{ chip }}</text>
            </view>
          </view>
        </view>

        <view :id="bottomAnchorId" class="bottom-anchor" />
      </scroll-view>
    </view>

    <!-- 输入栏 -->
    <view class="input-bar" :style="inputBarStyle">
      <input
        class="text-input"
        v-model="inputValue"
        placeholder="说话或打字…"
        placeholder-class="input-placeholder"
        confirm-type="send"
        :adjust-position="false"
        @confirm="handleSendTap"
        @keyboardheightchange="handleKeyboardHeightChange"
      />
      <view v-if="canSend" class="action-btn" @tap="handleSendTap">
        <image class="icon-svg" :src="sendSvg" mode="aspectFit" />
      </view>
      <view
        v-else
        class="action-btn"
        :style="isRecording ? 'background:#E57373' : 'background:#C85A2A'"
        @longpress="startRecording"
        @touchend="stopRecording"
        @touchcancel="stopRecording"
      >
        <image class="icon-svg" :src="micSvg" mode="aspectFit" />
      </view>
    </view>

  </view>
</template>

<style>
.page {
  height: 100vh;
  background: #FAF7F2;
  display: flex;
  flex-direction: column;
}

/* ── 导航栏 ── */
.nav-wrapper {
  background: #FAF7F2;
  border-bottom: 1rpx solid #EAD8C8;
  flex-shrink: 0;
}
.status-bar {
  height: var(--status-bar-height, 44px);
}
.nav-bar {
  padding: 16rpx 24rpx;
  display: flex;
  align-items: center;
}
.nav-left {
  width: 80rpx;
  display: flex;
  align-items: center;
}
.nav-right {
  width: 80rpx;
}
.nav-center {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16rpx;
}
.back-arrow {
  font-size: 80rpx;
  color: #C85A2A;
  line-height: 1;
  margin-top: -6rpx;
}
.agent-avatar {
  width: 72rpx;
  height: 72rpx;
  border-radius: 20rpx;
  background: #C85A2A;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.agent-emoji {
  font-size: 34rpx;
}
.agent-info {
  display: flex;
  flex-direction: column;
  gap: 4rpx;
}
.agent-name {
  font-size: 30rpx;
  font-weight: 600;
  color: #3D2010;
}
.agent-status {
  display: flex;
  align-items: center;
  gap: 8rpx;
}
.status-dot {
  width: 10rpx;
  height: 10rpx;
  border-radius: 50%;
  background: #4CAF50;
}
.status-text {
  font-size: 22rpx;
  color: #4CAF50;
}

/* ── 消息区 ── */
.content {
  flex: 1;
  overflow: hidden;
}
.message-list {
  height: 100%;
  padding: 24rpx;
  box-sizing: border-box;
}
.message-block {
  margin-bottom: 24rpx;
}
.time-row {
  text-align: center;
  margin-bottom: 16rpx;
}
.time-text {
  font-size: 22rpx;
  color: #B0A89E;
}
.message-row {
  display: flex;
  align-items: flex-end;
  gap: 16rpx;
}
.row-user {
  flex-direction: row-reverse;
}
.avatar {
  width: 64rpx;
  height: 64rpx;
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.avatar-agent { background: #C85A2A; }
.avatar-user  { background: #E8C4A0; }
.avatar-emoji { font-size: 28rpx; }

.bubble {
  max-width: 65%;
  padding: 18rpx 24rpx;
  border-radius: 32rpx;
  font-size: 28rpx;
  line-height: 1.6;
}
.bubble-agent {
  background: #fff;
  border: 1rpx solid #EAD8C8;
  border-bottom-left-radius: 8rpx;
  color: #3D2010;
}
.bubble-user {
  background: #C85A2A;
  color: #fff;
  border-bottom-right-radius: 8rpx;
}
.bubble-text {
  word-break: break-word;
}

/* 打字动画 */
.typing {
  display: flex;
  gap: 8rpx;
  align-items: center;
  height: 32rpx;
}
.dot {
  width: 12rpx;
  height: 12rpx;
  background: #C8A090;
  border-radius: 50%;
}
.dot1 { animation: bounce 1s 0s   infinite ease-in-out; }
.dot2 { animation: bounce 1s 0.2s infinite ease-in-out; }
.dot3 { animation: bounce 1s 0.4s infinite ease-in-out; }

@keyframes bounce {
  0%,100% { transform: translateY(0);     opacity: 0.4; }
  50%      { transform: translateY(-8rpx); opacity: 1;   }
}

/* 快捷 chip */
.chips-area {
  margin: 8rpx 0 16rpx;
}
.chips-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}
.chip {
  background: #fff;
  border: 1rpx solid #EAD8C8;
  border-radius: 40rpx;
  padding: 12rpx 28rpx;
}
.chip-text {
  font-size: 24rpx;
  color: #7A5A3C;
}

.bottom-anchor {
  height: 1rpx;
}

/* ── 输入栏 ── */
.input-bar {
  flex-shrink: 0;
  padding: 16rpx 24rpx;
  padding-bottom: calc(16rpx + env(safe-area-inset-bottom));
  display: flex;
  align-items: center;
  gap: 16rpx;
  border-top: 1rpx solid #EAD8C8;
  background: #FAF7F2;
  transition: transform 0.2s ease;
}
.text-input {
  flex: 1;
  background: #fff;
  border: 1rpx solid #EAD8C8;
  border-radius: 40rpx;
  padding: 16rpx 28rpx;
  font-size: 28rpx;
  color: #3D2010;
  min-height: 72rpx;
}
.input-placeholder {
  color: #B0A89E;
}
.action-btn {
  width: 76rpx;
  height: 76rpx;
  border-radius: 50%;
  background: #C85A2A;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.icon-svg {
  width: 38rpx;
  height: 38rpx;
}
</style>