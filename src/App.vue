<script setup lang="ts">
import { onLaunch, onShow, onHide } from "@dcloudio/uni-app";
onLaunch(() => {
  console.log("App Launch");
});
onShow(() => {
  console.log("App Show");
});
onHide(() => {
  console.log("App Hide");
});
</script>

<style>
/* 全局 CSS 变量，小程序必须用 page 选择器 */
page {
  --primary: #C85A2A;
  --bg-warm: #FAF7F2;
  --card-bg: #FFFFFF;
  --card-border: #EAD8C8;
  --hero-bg: #E8C4A0;
  --capacity-bg: #EDF7EE;
  --capacity-fill: #4CAF50;
  --text-primary: #3D2010;
  --text-secondary: #8B5E3C;
  --text-tertiary: #999999;
  --radius-card: 14px;
  --radius-hero: 20px;
  --radius-btn: 20px;
  background-color: #FAF7F2;
}
</style>