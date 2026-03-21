<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { onPullDownRefresh } from '@dcloudio/uni-app'

const trendList = ref([
  { id: 1, title: '毛线编织包', desc: 'ins风手提包教程，新手友好', tag: '热门', emoji: '🧶' },
  { id: 2, title: '法式钩针蕾丝', desc: '复古花片拼接技法详解', tag: '进阶', emoji: '🪡' },
  { id: 3, title: '羊毛毡小动物', desc: '萌系企鹅钥匙扣制作', tag: '简单', emoji: '🐧' }
])

const craftList = ref([
  { name: '毛线编织', status: 'main' },
  { name: '钩针', status: 'main' },
  { name: '羊毛毡', status: 'interest' }
])

const monthlyCapacity = ref(15)
const currentOrders = ref(8)
const isLoadingTrends = ref(false)
const isRecording = ref(false)

const greeting = computed(() => {
  const hour = new Date().getHours()
  if (hour < 12) return '早上好'
  if (hour < 18) return '下午好'
  return '晚上好'
})

const remainingSlots = computed(() => monthlyCapacity.value - currentOrders.value)
const capacityProgress = computed(() => Math.round((currentOrders.value / monthlyCapacity.value) * 100))
const mainCrafts = computed(() => craftList.value.filter(c => c.status === 'main'))

let recorderManager: any = null

onMounted(() => {
  recorderManager = uni.getRecorderManager()
  recorderManager.onStart(() => { isRecording.value = true })
  recorderManager.onStop(() => { isRecording.value = false })
  recorderManager.onError(() => { isRecording.value = false })
})

const toggleRecording = () => {
  if (isRecording.value) {
    recorderManager?.stop()
  } else {
    recorderManager?.start({ duration: 60000, format: 'mp3' })
  }
}

const goToChat = (topic?: string) => {
  const url = topic
    ? `/pages/chat/index?topic=${encodeURIComponent(topic)}`
    : '/pages/chat/index'
  uni.navigateTo({ url })
}

const refreshTrends = () => {
  isLoadingTrends.value = true
  setTimeout(() => { isLoadingTrends.value = false }, 1000)
}

onPullDownRefresh(() => {
  refreshTrends()
  setTimeout(() => { uni.stopPullDownRefresh() }, 1000)
})
</script>

<template>
  <view class="page">

    <!-- Hero -->
    <view class="hero">
      <text class="hero-greeting">{{ greeting }}，妈妈 🌸</text>
      <text class="hero-title">今天有 {{ trendList.length }} 条新灵感等你看</text>
      <view class="hero-chips">
        <view v-for="(c, i) in mainCrafts" :key="i" class="chip">
          <text class="chip-text">{{ c.name }}</text>
        </view>
      </view>
    </view>

    <!-- 语音输入条 -->
    <view class="voice-bar">
      <view
        class="voice-btn"
        :style="isRecording ? 'background:#E57373' : 'background:#C85A2A'"
        @tap="toggleRecording"
      >
        <view class="mic-body" />
        <view class="mic-foot" />
      </view>
      <text class="voice-hint" @tap="goToChat()">跟巧手说说今天想做什么…</text>
    </view>

    <!-- 趋势 -->
    <view class="section">
      <view class="section-hd">
        <text class="section-title">今日趋势</text>
        <text class="section-more" @tap="refreshTrends">刷新 →</text>
      </view>

      <view v-if="isLoadingTrends">
        <view v-for="n in 3" :key="n" class="skeleton-card" />
      </view>

      <view v-else>
        <view
          v-for="trend in trendList"
          :key="trend.id"
          class="trend-card"
          @tap="goToChat(trend.title)"
        >
          <view class="trend-icon">
            <text class="trend-emoji">{{ trend.emoji }}</text>
          </view>
          <view class="trend-body">
            <text class="trend-title">{{ trend.title }}</text>
            <text class="trend-desc">{{ trend.desc }}</text>
            <view class="trend-tag">
              <text class="trend-tag-text">{{ trend.tag }}</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 产能条 -->
    <view class="capacity">
      <view class="capacity-top">
        <text class="capacity-label">本月接单 {{ currentOrders }} / {{ monthlyCapacity }} 件</text>
        <text class="capacity-remain">还剩 {{ remainingSlots }} 个名额</text>
      </view>
      <view class="progress-bg">
        <view class="progress-fill" :style="'width:' + capacityProgress + '%'" />
      </view>
    </view>

  </view>
</template>

<style>
.page {
  min-height: 100vh;
  background: #FAF7F2;
  padding-bottom: 40rpx;
}

/* Hero */
.hero {
  margin: 24rpx 28rpx 0;
  padding: 40rpx 32rpx;
  background: #E8C4A0;
  border-radius: 32rpx;
}
.hero-greeting {
  display: block;
  font-size: 24rpx;
  color: #8B5E3C;
  margin-bottom: 12rpx;
}
.hero-title {
  display: block;
  font-size: 40rpx;
  font-weight: 600;
  color: #3D2010;
  line-height: 1.4;
  margin-bottom: 28rpx;
}
.hero-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
}
.chip {
  background: rgba(255,255,255,0.7);
  border-radius: 40rpx;
  padding: 8rpx 24rpx;
}
.chip-text {
  font-size: 24rpx;
  color: #5C3318;
}

/* 语音条 */
.voice-bar {
  margin: 24rpx 28rpx;
  padding: 20rpx 28rpx;
  background: #fff;
  border-radius: 40rpx;
  border: 1rpx solid #EAD8C8;
  display: flex;
  align-items: center;
  gap: 20rpx;
}
.voice-btn {
  width: 72rpx;
  height: 72rpx;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4rpx;
  flex-shrink: 0;
}
.mic-body {
  width: 22rpx;
  height: 28rpx;
  background: #fff;
  border-radius: 11rpx;
}
.mic-foot {
  width: 18rpx;
  height: 4rpx;
  background: #fff;
  border-radius: 2rpx;
}
.voice-hint {
  font-size: 28rpx;
  color: #B0A89E;
  flex: 1;
}

/* 趋势区块 */
.section {
  margin: 0 28rpx 24rpx;
}
.section-hd {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}
.section-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #3D2010;
}
.section-more {
  font-size: 26rpx;
  color: #C85A2A;
}

/* 趋势卡片 */
.trend-card {
  background: #fff;
  border-radius: 24rpx;
  border: 1rpx solid #EAD8C8;
  padding: 24rpx;
  display: flex;
  gap: 20rpx;
  margin-bottom: 16rpx;
}
.trend-icon {
  width: 72rpx;
  height: 72rpx;
  background: #FDE8D8;
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.trend-emoji {
  font-size: 36rpx;
}
.trend-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}
.trend-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #2A1A0E;
}
.trend-desc {
  font-size: 24rpx;
  color: #999;
  line-height: 1.5;
}
.trend-tag {
  display: flex;
}
.trend-tag-text {
  font-size: 22rpx;
  color: #8B3A1A;
  background: #FDE8D8;
  border-radius: 8rpx;
  padding: 4rpx 16rpx;
}

/* 骨架屏 */
.skeleton-card {
  height: 120rpx;
  background: #F1EFE8;
  border-radius: 24rpx;
  margin-bottom: 16rpx;
}

/* 产能条 */
.capacity {
  margin: 0 28rpx;
  padding: 28rpx;
  background: #EDF7EE;
  border-radius: 24rpx;
}
.capacity-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 16rpx;
}
.capacity-label {
  font-size: 26rpx;
  color: #2D5A30;
  font-weight: 500;
}
.capacity-remain {
  font-size: 24rpx;
  color: #4CAF50;
}
.progress-bg {
  width: 100%;
  height: 10rpx;
  background: rgba(76,175,80,0.2);
  border-radius: 5rpx;
  overflow: hidden;
}
.progress-fill {
  height: 10rpx;
  background: #4CAF50;
  border-radius: 5rpx;
}
</style>